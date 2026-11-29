# Các thuật toán trong LabSafe và các hàm quan trọng

Tài liệu chia theo **3 người** giống tài liệu ôn tập ([TAI_LIEU_ON_TAP_LabSafe.docx](TAI_LIEU_ON_TAP_LabSafe.docx)). Phần của Người 3 vốn nhẹ hơn, nên **Người 3 nhận thêm một số mục** để đỡ cho Người 1 và Người 2.

Mỗi mục gồm: thuật toán làm gì, bản chất chạy thế nào, ví dụ tính tay, và hàm nào trong code làm việc đó.

---

## Cách chia

| Người | Phần | Số mục |
|---|---|---|
| **Người 1** | Nhận diện và huấn luyện: YOLO, mô hình bình, LabSafe-6 | 3 |
| **Người 2** | Bộ luật và đánh giá: lọc chai, 3 loại luật, κ, bootstrap, F1 | 3 |
| **Người 3** | Hệ thống: vùng, tự đề xuất vùng, điểm, Gemini, Kết hợp, video, làm mờ, nhật ký, dữ liệu | 9 (đa số dễ) |

**Người 3 nhận thêm so với tài liệu ôn tập:**

| Mục chuyển sang Người 3 | Trước đây của | Vì sao hợp với Người 3 |
|---|---|---|
| 3.1 Vùng chức năng (vẽ vùng, toạ độ 0..1) | Người 2 | Người 3 vốn lo trang «Vùng camera» (mục D5) |
| 3.2 Tự đề xuất vùng bằng phân đoạn ngữ nghĩa | (chưa ai nhận) | Đi liền với vùng camera |
| 3.3 Điểm an toàn 0–100 | Người 2 | Công thức đơn giản, Người 3 dùng khi demo ("điểm 50/100") |
| 3.9 Chuẩn bị dữ liệu Fire-ART, loại ảnh trùng | Người 1 | Người 3 vốn lo dữ liệu (mục D7) |

**Kết quả:** Người 1 chỉ còn **mô hình** (không lo dữ liệu). Người 2 chỉ còn **luật và đánh giá** (không lo vùng và điểm).

**Lưu ý khi trình bày theo thứ tự Người 1 → 2 → 3:** Người 2 nói luật thì cần nhắc tới vùng. Chỉ cần một câu: *"Mỗi camera có vùng lối đi, mặt bàn, chỗ bình vẽ sẵn, bạn [Người 3] sẽ nói kỹ cách vẽ."*

---

# PHẦN CHUNG (cả 3 người)

## Bức tranh tổng

```
Ảnh camera
   │
   ▼
[N1] Phát hiện đồ vật (3 mô hình YOLO)         → "ghế 85% ở (x1,y1,x2,y2)"…
   │
   ▼
[N2] Hậu xử lý: bỏ khung "chai" nằm trên bình
   │
   ▼
[N3] Nạp vùng đã vẽ (lối đi, mặt bàn, chỗ bình) → đổi toạ độ 0..1 sang pixel
   │
   ▼
[N2] Bộ luật hình học C1, C2, C3, C4            → Đạt / Vi phạm + lý do
   │
   ├──(chế độ Gemini / Kết hợp)──► [N3] Gemini chấm, ghép kết quả
   ▼
[N3] Điểm an toàn 0–100
   │
   ▼
(video) [N3] Bộ lọc thời gian → làm mờ người → nhật ký sự kiện, cảnh báo

Ngoài luồng chạy:  [N1] Huấn luyện mô hình   [N2] Đánh giá bằng κ   [N3] Dữ liệu, tự đề xuất vùng
```

Hàm điều phối cả luồng: `analyze()` trong [app/core/pipeline.py:45](app/core/pipeline.py#L45).

## Câu tóm tắt cả hệ thống

> *"YOLO tìm đồ vật và vị trí của chúng. Bộ luật dùng phép giao, hợp hình học giữa khung đồ vật và vùng đã vẽ để kết luận vi phạm: C1 đo tỉ lệ lối đi bị chiếm, C2 và C4 đếm vật, C3 đo phần bình nhìn thấy và phần bị che. Gemini là hướng thứ hai, chỉ cần prompt, không huấn luyện. Chế độ Kết hợp lấy luật cho tiêu chí vị trí và Gemini cho tiêu chí đồ vật. Với video, nhóm thêm bộ lọc thời gian để chống báo động giả. Nhóm đánh giá bằng Cohen's κ so với nhãn đa số của 3 người chấm, kèm khoảng tin cậy bootstrap."*

---

# NGƯỜI 1: Nhận diện và huấn luyện

## 1.1 Phát hiện đồ vật: YOLO

### Làm gì
Nhận vào một ảnh. Trả ra danh sách khung, mỗi khung có 3 thông tin: **tên vật, độ tự tin, toạ độ khung (x1, y1, x2, y2)**.

### Bản chất YOLO chạy thế nào
1. Ảnh được thu về cỡ 640 px rồi đưa qua một **mạng nơ-ron tích chập (CNN)**. Mạng này học được cách nhận ra cạnh, góc, hình dạng, rồi tới cả đồ vật.
2. YOLO **chia ảnh thành lưới ô ở 3 cỡ**: 80×80 ô (bắt vật nhỏ), 40×40 ô (vật vừa), 20×20 ô (vật to). Tổng cộng 6.400 + 1.600 + 400 = **8.400 ô**.
3. **Mỗi ô đoán một khung**: vị trí khung, và xác suất khung đó là từng loại vật (ghế, chai…).
4. **Lọc theo độ tự tin**: bỏ mọi khung có độ tự tin dưới **0,30** (cấu hình `conf: 0.30`).
5. **NMS (loại khung trùng)**: một cái ghế thường được nhiều ô cùng đoán, nên ra nhiều khung chồng lên nhau. NMS giữ khung tự tin nhất, rồi bỏ các khung cùng loại trùng nhiều với nó.

"YOLO" = *You Only Look Once*: chỉ cần **một lượt** chạy mạng là ra hết các khung, nên rất nhanh.

### Ba mô hình chạy trên cùng một ảnh

| Mô hình | Tìm gì | Vì sao cần |
|---|---|---|
| **YOLO11s** học trên COCO (80 loại vật) | ghế, balo, túi, chai, cốc, điện thoại, laptop, sách, người… | Có sẵn, dùng luôn |
| **YOLO11n nhóm tự huấn luyện** | bình chữa cháy | COCO **không có** loại "bình chữa cháy" |
| **YOLO-World** | thùng carton (gõ chữ "cardboard box") | COCO cũng không có thùng carton |

**YOLO-World khác ở chỗ nào?** Nó có thêm một bộ hiểu chữ (CLIP). Chữ "cardboard box" được biến thành một dãy số (vector). Mô hình so dãy số này với đặc trưng của từng vùng ảnh, vùng nào giống thì báo là thùng carton. Nhờ vậy **gõ tên là tìm được, không cần huấn luyện lại**.

### Hàm trong code
- `Detector.__init__` ([detector.py:33](app/core/detector.py#L33)): nạp 3 mô hình, tự chọn GPU nếu có.
- `Detector._run` ([detector.py:67](app/core/detector.py#L67)): chạy 1 mô hình, đổi kết quả thành dạng `{"cls", "conf", "xyxy"}`.
- `Detector.detect` ([detector.py:76](app/core/detector.py#L76)): chạy cả 3 mô hình rồi **gộp chung một danh sách**, mỗi khung đánh dấu nguồn (`src`: coco / ext / world). Trả về kèm thời gian chạy.

---

## 1.2 Huấn luyện mô hình bình chữa cháy

### Thuật toán: học chuyển giao (transfer learning)
Không học từ đầu. Lấy YOLO11n **đã học trên COCO** (đã biết nhận cạnh, hình khối, đồ vật) rồi **học tiếp** trên ảnh bình chữa cháy. Vì vậy chỉ cần vài trăm ảnh.

*(Dữ liệu lấy từ đâu, xử lý thế nào: Người 3 trình bày ở mục 3.9.)*

### Huấn luyện ([src/train_extinguisher.py](src/train_extinguisher.py))
- Ảnh 640 px, batch 8 (vì GPU chỉ 2 GB).
- Tối đa 60 lượt học (epoch). Một epoch là một lượt học hết toàn bộ ảnh huấn luyện.
- **Dừng sớm**: nếu 10 epoch liền không tiến bộ thì dừng, rồi giữ bản tốt nhất. Thực tế dừng ở epoch 46, bản tốt nhất là epoch 36.

### Kết quả trên 71 ảnh kiểm tra
mAP@0,5 = **0,80**, precision 0,88, recall 0,67.

- **Precision 0,88**: mô hình báo "có bình" thì đúng 88%, ít báo nhầm.
- **Recall 0,67**: trong số bình thật, mô hình tìm ra 67%, còn sót khoảng 1/3.
- **mAP@0,5**: điểm 0–1 cho khâu tìm vật. Khung được tính là trúng nếu trùng khung thật ≥ 50% (IoU ≥ 0,5). Điểm cao khi vừa **tìm đủ**, vừa **ít báo nhầm**, vừa **tự tin đúng chỗ**.

### Cách tính mAP: ví dụ 3 ảnh, 4 bình thật
Mô hình vẽ 4 khung. So với đáp án rồi xếp theo độ tự tin:

| Thứ tự | Khung | Tự tin | Kết quả | Đã đọc | Đúng tới giờ | Ghi lại |
|---|---|---|---|---|---|---|
| 1 | A | 95% | Đúng | 1 | 1 | 1/1 = **100%** |
| 2 | C | 90% | Đúng | 2 | 2 | 2/2 = **100%** |
| 3 | B | 60% | Sai | 3 | 2 | không ghi |
| 4 | D | 40% | Đúng | 4 | 3 | 3/4 = **75%** |
| — | bình bị sót | — | — | — | — | **0%** |

AP = (100% + 100% + 75% + 0%) ÷ 4 ≈ **0,69**.

Khung sai làm điểm của các bình phía sau bị kéo xuống. Bình bị sót thì được 0. Vì vậy AP chỉ cao khi vừa tìm đủ, vừa ít báo nhầm. Nhóm làm y hệt nhưng trên 71 ảnh, ra **0,80**.

---

## 1.3 LabSafe-6 (thử nghiệm 6 loại vật)

### Mục tiêu
Dạy mô hình nhận các loại vật COCO không có, để cải thiện C2 (tiêu chí yếu nhất): **áo khoác, mũ, ví, đồ uống, đồ ăn, bình chữa cháy**.

### Huấn luyện
Giống mục 1.2 (học chuyển giao từ YOLO11n COCO, 640 px, 40 epoch, dừng sớm), nhưng trên khoảng 4.700 ảnh công khai. *(Nguồn dữ liệu: Người 3, mục 3.9.)*

### Kết quả
mAP@0,5 = **0,45**, là trung bình của 6 loại vật:

| Loại | Bình | Mũ | Đồ ăn | Áo khoác | Đồ uống | Ví |
|---|---|---|---|---|---|---|
| AP | 0,70 | 0,55 | 0,49 | 0,48 | 0,43 | **0,07** |

Trên 62 ảnh phòng lab, **κ không tăng**. Lý do: ảnh trên mạng toàn áo đang mặc, đồ vật chụp cận, khác hẳn đồ đặt trên bàn nhìn từ xa. Kết luận: cần tự chụp ảnh đúng bối cảnh.

Số liệu: [outputs/train_labsafe6_v2.json](outputs/train_labsafe6_v2.json).

---

# NGƯỜI 2: Bộ luật và đánh giá

## 2.1 Hậu xử lý: lọc "chai" nằm trên bình chữa cháy

### Làm gì
YOLO COCO không biết bình chữa cháy, nên hay **nhận nhầm bình thành "chai"**. Máy thấy "có chai" nên báo C4 vi phạm (có đồ uống), dù trong ảnh chẳng có đồ uống nào. Bước này bỏ các khung "chai" hoặc "cốc" nằm đè lên bình.

### Thuật toán
Với mỗi khung "chai" hoặc "cốc":

```
tỉ lệ đè = diện tích (khung chai ∩ khung bình) / diện tích khung chai
nếu tỉ lệ đè ≥ 50%  → bỏ khung chai (đó chính là cái bình bị nhận nhầm)
```

(∩ là phần giao, tức phần hai khung chồng lên nhau.)

### Ví dụ
- Khung "chai" rộng 40×100 = **4.000 px²**.
- Phần chồng lên khung bình là 40×90 = **3.600 px²**.
- Tỉ lệ đè = 3.600 / 4.000 = **90%**. Vì 90% ≥ 50% nên **bỏ khung chai**.

Một chai nước để trên bàn, cách xa bình, có tỉ lệ đè 0%, nên **giữ lại**.

**Hiệu quả:** κ của C4 tăng từ 0,78 lên **0,90**, báo nhầm giảm từ 7 xuống 1.

### Hàm trong code
- `postprocess` ([detector.py:100](app/core/detector.py#L100)): trả về 2 danh sách, **khung giữ lại** và **khung bị bỏ kèm lý do**. Giao diện hiện cả hai cho minh bạch.
- `_area`, `_inter` ([detector.py:90-97](app/core/detector.py#L90-L97)): tính diện tích khung và diện tích phần giao.
- Cấu hình: `suppress_on_extinguisher` trong [checklist.default.yaml:107](app/checklist.default.yaml#L107).

---

## 2.2 Bộ luật hình học (trái tim của hệ thống)

### Ý tưởng chung
**YOLO chỉ trả lời "có gì, ở đâu". Bộ luật trả lời "có vi phạm không"**, bằng cách so khung đồ vật với vùng đã vẽ (lối đi, mặt bàn, chỗ bình; Người 3 nói cách vẽ ở mục 3.1) qua các phép **giao (∩)** và **hợp (∪)** hình học (thư viện Shapely).

Có **3 loại luật**, mỗi tiêu chí dùng một loại:

| Loại luật | Dùng cho | Câu hỏi |
|---|---|---|
| `zone_occupancy` (chiếm dụng vùng) | C1 Lối đi | Vật cản chiếm bao nhiêu % lối đi? |
| `count_in_zone` (đếm trong vùng) | C2 Đồ cá nhân, C4 Ăn uống | Có bao nhiêu vật? |
| `zone_visibility` (nhìn thấy trong vùng) | C3 Bình chữa cháy | Bình còn thấy rõ không, bị che bao nhiêu? |

Hàm `evaluate` ([rules_engine.py:47](app/core/rules_engine.py#L47)) đọc từng tiêu chí trong bảng kiểm, xem nó thuộc loại nào, rồi gọi hàm tương ứng. **Vì vậy thêm tiêu chí mới chỉ cần khai báo trong file YAML, không phải sửa code.**

Mỗi tiêu chí trả về một `CriterionResult` ([rules_engine.py:16](app/core/rules_engine.py#L16)) gồm: kết luận (1 = vi phạm, 0 = đạt, None = không chấm được vì chưa vẽ vùng), các con số đo được, lời giải thích, và **chỉ số các khung làm bằng chứng** để giao diện khoanh đúng vật gây lỗi.

### C1 Lối đi: luật chiếm dụng vùng

**Thuật toán:**
1. Lấy các vật cản: ghế, balo, vali, túi, ghế băng, thùng carton.
2. Với mỗi vật, chỉ lấy **25% phía dưới của khung**, gọi là "chân" vật.
   *Vì sao?* Camera chụp chéo từ trên xuống. Phần trên của cái ghế có thể **đè lên hình lối đi trong ảnh** dù chân ghế đứng ngoài lối đi. Chỉ phần chân mới thật sự nằm trên sàn.
3. **Hợp** tất cả phần chân lại (∪), để chỗ hai vật chồng nhau không bị tính 2 lần.
4. Tính tỉ lệ chiếm dụng:
   ```
   R = diện tích (hợp các chân ∩ lối đi) / diện tích lối đi
   ```
5. **R ≥ 5% thì vi phạm.**

**Ví dụ tính tay:**
- Lối đi rộng **20.000 px²**.
- Ghế có khung 100×200 px. Chân = 25% dưới = 100×50 = **5.000 px²**, trong đó **3.000 px²** nằm trong lối đi.
- Balo có khung 80×80 px. Chân = 80×20 = **1.600 px²**, nằm hết trong lối đi, nhưng có **400 px²** chồng lên chân ghế.
- Hợp trong lối đi = 3.000 + 1.600 − 400 = **4.200 px²** (trừ 400 vì phần chồng chỉ tính một lần).
- R = 4.200 / 20.000 = **21%**. Vì 21% ≥ 5% nên **C1 vi phạm**.

**Hàm:** `_occupancy` ([rules_engine.py:65](app/core/rules_engine.py#L65)). Dòng 76 cắt lấy phần chân, dòng 80 tính R.

**Lưu ý:** "người" không nằm trong danh sách vật cản, nên người đi qua lối đi không bị tính là vi phạm.

### C2 Đồ cá nhân và C4 Ăn uống: luật đếm

**Thuật toán:**
1. Lấy các vật thuộc danh sách:
   - C2: điện thoại, laptop, balo, túi, sách.
   - C4: cốc, chai, ly, bát, trái cây, bánh…
2. Nếu tiêu chí có vùng (C2 có vùng mặt bàn): chỉ đếm vật có **tâm khung** nằm trong vùng.
   Tâm khung = ((x1 + x2)/2; (y1 + y2)/2). Kiểm tra "điểm có nằm trong đa giác không".
   Nếu tiêu chí không có vùng (C4): đếm trên toàn ảnh.
3. So với ngưỡng:
   - C2: **≥ 3 vật thì vi phạm.**
   - C4: **≥ 1 vật thì vi phạm.**

**Ví dụ C2:** máy thấy điện thoại (tâm nằm trên bàn), laptop (tâm trên bàn), sách (tâm trên bàn), balo (tâm dưới sàn). Đếm được **3 vật trên bàn**. Vì 3 ≥ 3 nên **C2 vi phạm**.

**Vì sao dùng tâm khung?** Đơn giản và chắc: vật có tâm nằm trên bàn thì gần như chắc chắn đang đặt trên bàn, kể cả khi khung chờm ra ngoài mép bàn.

**Hàm:** `_count` ([rules_engine.py:88](app/core/rules_engine.py#L88)).

### C3 Bình chữa cháy: luật nhìn thấy

**Thuật toán:** trong vùng Z (chỗ đặt bình), tính 2 con số:

```
V (phần thấy) = diện tích (khung bình ∩ Z) / diện tích Z
O (phần che)  = diện tích (hợp các khung vật che ∩ Z) / diện tích Z
```

**Vi phạm nếu một trong 3 điều sau đúng:**
- Không thấy bình nào trong vùng (bị che hết, hoặc bình bị lấy đi), **hoặc**
- V < 50% (thấy quá ít), **hoặc**
- O ≥ 1/3 (bị che từ 1/3 trở lên).

Vật che gồm: ghế, balo, vali, túi, thùng carton, điện thoại, laptop, sách, ô, cà vạt.

**Ví dụ tính tay:**
- Vùng Z rộng **10.000 px²**.
- Khung bình chiếm **6.000 px²** trong Z, nên V = 60%. Vì 60% ≥ 50% nên phần thấy là đủ.
- Một cái balo đặt trước bình, khung balo chiếm **4.000 px²** trong Z, nên O = 40%. Vì 40% ≥ 33% nên **C3 vi phạm**.

**Lưu ý:** V được tính so với diện tích vùng Z, nên vùng Z phải được **vẽ ôm sát** chỗ để bình. Vẽ vùng quá to thì V sẽ nhỏ đi, dễ báo nhầm.

**Hàm:** `_visibility` ([rules_engine.py:110](app/core/rules_engine.py#L110)). Dòng 125 là điều kiện vi phạm.

---

## 2.3 Đánh giá: so máy với người

File chính: [src/evaluate.py](src/evaluate.py).

### Đáp án chuẩn: bỏ phiếu đa số
3 người chấm độc lập. Với mỗi ảnh và mỗi tiêu chí, lấy trung bình 3 phiếu:
- Trung bình > 0,5 (tức ít nhất 2/3 người nói vi phạm) thì đáp án là **vi phạm**.
- Trung bình < 0,5 thì đáp án là **đạt**.
- Đúng bằng 0,5 (chỉ xảy ra khi số người chẵn) thì **bỏ ảnh đó**.

Code: [evaluate.py:100-104](src/evaluate.py#L100-L104).

### Cohen's κ: máy khớp với đáp án đến đâu
**Ý tưởng:** đo mức khớp **sau khi trừ phần khớp do may rủi**.

```
κ = (p_o − p_e) / (1 − p_e)
p_o = tỉ lệ máy khớp đáp án thật sự
p_e = tỉ lệ khớp nếu máy chỉ đoán bừa (giữ nguyên tỉ lệ nói "vi phạm" của nó)
```

**Ví dụ thật, C1 của luật trên 62 ảnh:**
- Đáp án: **32** ảnh vi phạm, **30** ảnh đạt.
- Máy nói: **36** ảnh vi phạm, **26** ảnh đạt. Máy khớp **54/62** ảnh, nên p_o = **0,871**.
- Đoán bừa thì khớp được bao nhiêu?
  - Hai bên cùng nói vi phạm: (32/62) × (36/62) = 0,516 × 0,581 = 0,300
  - Hai bên cùng nói đạt: (30/62) × (26/62) = 0,484 × 0,419 = 0,203
  - p_e = 0,300 + 0,203 = **0,503**
- κ = (0,871 − 0,503) / (1 − 0,503) = 0,368 / 0,497 = **0,74**

**Đọc κ:** dưới 0,20 kém · 0,21–0,40 khá · 0,41–0,60 trung bình · 0,61–0,80 đáng kể · trên 0,80 gần như hoàn hảo.

**Vì sao không dùng tỉ lệ khớp (accuracy)?** C2 chỉ có 11/62 ảnh vi phạm. Một máy lúc nào cũng nói "đạt" vẫn khớp 82%, nhưng κ của nó bằng 0.

Code: hàm `kappa` ([evaluate.py:52](src/evaluate.py#L52)), gọi `cohen_kappa_score` của thư viện scikit-learn.

### Fleiss' κ: 3 người chấm khớp nhau đến đâu
Cùng ý tưởng với Cohen's κ nhưng cho **nhiều hơn 2 người**. Với mỗi ảnh, đếm xem trong các cặp người chấm có bao nhiêu cặp đồng ý với nhau, lấy trung bình trên các ảnh, rồi trừ phần đồng ý do may rủi. Kết quả là "mức trần" trong bảng kết quả.

Code: `fleiss_kappa` ([evaluate.py:41](src/evaluate.py#L41)).

### Khoảng tin cậy 95% bằng bootstrap
**Vấn đề:** chỉ có 62 ảnh. Nếu đổi sang 62 ảnh khác, κ có thể lệch. Vậy κ thật có thể nằm trong khoảng nào?

**Thuật toán:**
1. Bốc ngẫu nhiên **có hoàn lại** 62 ảnh từ chính 62 ảnh đã có. Có ảnh bị bốc 2–3 lần, có ảnh không được bốc.
2. Tính κ trên bộ vừa bốc.
3. Lặp lại **2.000 lần**, được 2.000 giá trị κ.
4. Xếp 2.000 giá trị từ nhỏ đến lớn, bỏ 2,5% thấp nhất và 2,5% cao nhất. Hai đầu còn lại chính là khoảng tin cậy 95%.

**Ví dụ:** C1 của luật được **0,74 [0,56; 0,90]**, tức κ thật nhiều khả năng nằm trong khoảng 0,56 đến 0,90.

Code: `boot_ci` ([evaluate.py:59](src/evaluate.py#L59)).

### F1 và các loại lỗi
- **TP**: máy nói vi phạm, đúng là vi phạm.
- **FP** (báo động giả): máy nói vi phạm, thật ra đạt.
- **FN** (bỏ sót): máy nói đạt, thật ra vi phạm.
- **Precision** = TP / (TP + FP): báo vi phạm thì đúng bao nhiêu %.
- **Recall** = TP / (TP + FN): vi phạm thật thì bắt được bao nhiêu %.
- **F1** = 2 × P × R / (P + R): trung bình điều hoà của hai con số trên.

**Ví dụ C1 của luật:** TP = 30, FP = 6, FN = 2.
P = 30/36 = 0,83, R = 30/32 = 0,94, nên F1 = 2 × 0,83 × 0,94 / (0,83 + 0,94) = **0,88**.

Mọi ca máy chấm khác người được ghi vào `outputs/errors.csv` để phân tích lỗi ([evaluate.py:155-158](src/evaluate.py#L155-L158)).

---

# NGƯỜI 3: Hệ thống, vùng và dữ liệu

## 3.1 Vùng chức năng 🔁 *(nhận từ Người 2)*

### Làm gì
Mỗi góc camera được **vẽ sẵn 3 loại vùng** (đa giác) một lần duy nhất: **lối đi**, **mặt bàn thí nghiệm**, **chỗ đặt bình chữa cháy**. Đây là thứ giúp máy biết "vật nằm **ở đâu**". Có cái ghế chưa phải vi phạm, ghế nằm **trong lối đi** mới là vi phạm.

Giống cách camera giám sát thật cài "vùng cấm": lắp camera xong thì cấu hình một lần.

### Vì sao lưu toạ độ dạng 0..1
Vùng được lưu theo **tỉ lệ** so với chiều rộng, chiều cao ảnh. Ví dụ điểm (0,5; 0,8) nghĩa là giữa ảnh theo chiều ngang, 80% theo chiều dọc. Nhờ vậy ảnh to hay nhỏ đều dùng được cùng một vùng. Khi chạy, chỉ cần nhân với kích thước ảnh:

```
ảnh 4000×3000 px, điểm (0,5; 0,8)  →  (0,5×4000; 0,8×3000) = (2000; 2400) px
```

### Hàm trong code
- `zones_to_px` ([rules_engine.py:43](app/core/rules_engine.py#L43)): đổi vùng 0..1 sang pixel.
- `_union` ([rules_engine.py:33](app/core/rules_engine.py#L33)): nếu một loại vùng có nhiều mảnh (ví dụ 2 đoạn lối đi), gộp thành một hình.
- Vùng lưu trong `data/zones.json`, vẽ và sửa trên trang «Vùng camera» (nhấp chuột đặt đỉnh đa giác, xoá phải xác nhận, mỗi lần lưu tự sao lưu).

---

## 3.2 Tự đề xuất vùng bằng phân đoạn ngữ nghĩa 🔁 *(mục mới)*

### Vấn đề
Vẽ vùng bằng tay cho từng camera tốn công. Máy có tự tìm được sàn và mặt bàn không?

### Bản chất phân đoạn ngữ nghĩa
YOLO vẽ **khung chữ nhật** quanh vật. Phân đoạn ngữ nghĩa thì **gán nhãn cho từng điểm ảnh**: điểm này là sàn, điểm kia là bàn, điểm kia là tường… Mô hình dùng là **SegFormer-B5**, đã học trên bộ ADE20K (150 loại cảnh vật trong nhà và ngoài trời).

### Thuật toán, theo thứ tự ([app/core/segment.py](app/core/segment.py))
Đầu vào là **ảnh phòng sạch** của camera. Phải sạch vì nếu có balo giữa lối đi thì chỗ đó bị gán là "balo" chứ không phải "sàn", và vùng lối đi sẽ bị thủng đúng chỗ cần kiểm tra.

1. **Gán nhãn từng điểm ảnh** (`Segmenter.labels`).
2. **Lấy mặt nạ:** điểm "floor, rug" thành mặt nạ sàn, điểm "table, desk, counter" thành mặt nạ bàn (`Segmenter.mask`).
3. **Bỏ sàn dưới gầm bàn** (`_under`): với từng cột ảnh, tìm mép dưới của bàn, rồi bỏ một dải sàn ngay dưới đó, vì gầm bàn không phải lối đi.
4. **Làm sạch mặt nạ** (`_clean`):
   - **Đóng (close):** lấp các lỗ nhỏ bên trong vùng.
   - **Mở (open):** xoá các chấm nhiễu lẻ tẻ.
   - **Bỏ mảng nhỏ:** mảng nào nhỏ hơn 1% diện tích ảnh thì bỏ.
5. **Đổi mặt nạ thành đa giác** (`mask_to_polys`): tìm đường viền, rồi rút gọn đường viền thành đa giác ít đỉnh. Giữ tối đa 4 mảng lớn nhất, toạ độ đổi về 0..1.
6. **Vùng bình chữa cháy:** lấy khung bình tự tin nhất do mô hình bình tìm ra, nới rộng 15% mỗi phía.

Hàm gộp cả quy trình: `propose_zones` ([segment.py:93](app/core/segment.py#L93)).

### Kết quả (chỉ dùng vùng tự động, không sửa tay)
C3 = 0,87 và C2 = 0,55, gần bằng vùng vẽ tay. Nhưng C1 chỉ 0,34 (vẽ tay được 0,71), vì **sàn chưa chắc là lối đi**. Vì vậy tính năng này dùng làm **trợ lý**: máy đề xuất, người sửa lại.

Đo độ giống giữa vùng tự động và vùng vẽ tay bằng IoU: tô cả hai lên một lưới điểm ảnh, rồi lấy phần giao chia phần hợp (`zones_iou`, [segment.py:121](app/core/segment.py#L121)).

---

## 3.3 Điểm an toàn 0–100 🔁 *(nhận từ Người 2)*

### Thuật toán
Mỗi tiêu chí có **trọng số theo mức độ nghiêm trọng**: Cao = 3 (C1, C3), Trung bình = 2 (C2, C4).

```
Điểm = 100 × (tổng trọng số các tiêu chí Đạt) / (tổng trọng số các tiêu chí chấm được)
```

Tiêu chí không chấm được (chưa vẽ vùng) thì bỏ ra, không tính vào mẫu số.

### Ví dụ
- Tổng trọng số = 3 + 2 + 3 + 2 = 10.
- Chỉ vi phạm C1: các tiêu chí đạt là C2, C3, C4, cộng được 2 + 3 + 2 = 7. Điểm = 100 × 7/10 = **70**.
- Chỉ vi phạm C4: điểm = 100 × 8/10 = **80**.
- Ảnh demo v2c_05: vi phạm C1 và C2, đạt C3 (3) và C4 (2). Điểm = 100 × 5/10 = **50**.

Chắn lối đi bị trừ nặng hơn để đồ ăn trên bàn. Điểm theo từng nhóm (bố trí, vệ sinh, an toàn) cũng tính y hệt, chỉ gom riêng tiêu chí trong nhóm.

### Hàm
`scores` ([rules_engine.py:140](app/core/rules_engine.py#L140)). Trọng số cấu hình ở [checklist.default.yaml:15](app/checklist.default.yaml#L15).

---

## 3.4 Gemini: hướng chấm thứ hai

### Làm gì
Gửi ảnh cùng mô tả 4 tiêu chí cho Gemini (một mô hình vừa nhìn ảnh vừa hiểu chữ). Gemini trả lời luôn từng tiêu chí 0 hay 1, kèm lý do và khung khoanh vật gây lỗi. **Nhóm không huấn luyện gì**, chỉ viết câu hỏi (prompt).

### Thuật toán, theo thứ tự
1. **Làm mờ người** trong ảnh trước khi gửi ra ngoài (mục 3.7), và thu ảnh về cạnh dài 1.568 px.
2. **Tự sinh prompt từ bảng kiểm** (`build_prompt`): ghép mô tả tiếng Anh của từng tiêu chí, yêu cầu trả về **JSON** có dạng:
   ```
   {"C1": 0 hoặc 1, ..., "reasons": {...}, "evidence": [{"criterion", "label", "box_2d"}]}
   ```
   Vì prompt sinh từ bảng kiểm, thêm tiêu chí mới thì Gemini chấm được luôn.
3. **Tra bộ nhớ đệm (cache)**: tính "dấu vân tay" SHA-1 của (ảnh + tên mô hình + prompt). Nếu dấu vân tay này đã có, tức đúng ảnh này, đúng câu hỏi này đã hỏi rồi, thì lấy lại câu trả lời cũ, **không tốn lượt gọi API**.
4. **Gọi Gemini** với `temperature = 0`, nghĩa là bảo mô hình trả lời ổn định nhất có thể, hạn chế ngẫu nhiên.
5. **Xoay vòng API key**: gói miễn phí giới hạn khoảng 20 ảnh/ngày/key. Key nào báo hết hạn mức (lỗi 429) hoặc máy chủ bận (503) thì tự chuyển sang key tiếp theo.
6. **Đọc JSON** (`_parse`): lấy kết luận từng tiêu chí, lý do, và khung. Gemini trả khung theo thang 0–1000 dạng [ymin, xmin, ymax, xmax], nên chia cho 1000 để đổi về 0..1.
7. Lưu kết quả vào cache.

### Hàm
- `build_prompt` ([vlm.py:24](app/core/vlm.py#L24))
- `_call_gemini` ([vlm.py:58](app/core/vlm.py#L58)): gọi API, xoay key.
- `_parse` ([vlm.py:87](app/core/vlm.py#L87))
- `analyze` ([vlm.py:117](app/core/vlm.py#L117)): cache, gọi, đọc kết quả.

---

## 3.5 Chế độ Kết hợp

### Thuật toán
1. **Luôn chạy bộ luật trước** cho cả 4 tiêu chí (nhanh, offline).
2. Gọi Gemini cho cả 4 tiêu chí.
3. Với từng tiêu chí, xem cấu hình `hybrid_engine`:
   - C1, C3 = `rules`: **giữ kết quả luật** (luật giỏi tiêu chí vị trí).
   - C2, C4 = `vlm`: **lấy kết quả Gemini** (Gemini giỏi nhận loại đồ vật).
4. Nếu Gemini lỗi (mất mạng, hết hạn mức), **tự quay về kết quả luật**, không làm hỏng cả lượt chấm.

Kết quả trên 62 ảnh: κ = 0,74 / 0,88 / 0,90 / 0,97 (C1 → C4).

### Hàm
`analyze` trong [pipeline.py:45](app/core/pipeline.py#L45), đoạn dòng 59–76. Dòng 73 là chỗ quyết định dùng Gemini hay luật.

---

## 3.6 Video: lấy mẫu và bộ lọc thời gian

### Vấn đề
Video có 25 khung/giây. Chấm hết thì quá chậm. Hơn nữa, một người **đi ngang qua** với cái balo trong 1 giây cũng làm máy báo "chắn lối đi", tức báo động giả.

### Thuật toán
**Bước 1, lấy mẫu:** chỉ chấm **1 khung mỗi giây**.
```
bước nhảy = fps × số giây = 25 × 1 = 25  → chấm khung 0, 25, 50, 75…
```

**Bước 2, bộ lọc thời gian (lọc trễ, hysteresis):** mỗi tiêu chí có 2 bộ đếm:
- `pos`: số khung **vi phạm liên tiếp**.
- `neg`: số khung **đạt liên tiếp**.

Quy tắc:
- `pos` ≥ 3 thì **mở sự kiện** (vi phạm kéo dài đủ 3 giây mới tin).
- Đang có sự kiện mà `neg` ≥ 3 thì **đóng sự kiện** (hết vi phạm đủ 3 giây mới tin).

### Ví dụ: chuỗi kết quả C1 qua 10 giây
| Giây | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Kết quả luật | VP | VP | Đạt | VP | VP | VP | VP | Đạt | Đạt | Đạt |
| pos | 1 | 2 | 0 | 1 | 2 | **3** | 4 | 0 | 0 | 0 |
| neg | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 2 | **3** |
| Sự kiện | | | | | | **MỞ** | | | | **ĐÓNG** |

Giây 1–2 vi phạm nhưng giây 3 hết ngay, nên bị bỏ qua (ví dụ người đi ngang). Từ giây 4 vi phạm kéo dài, đến giây 6 đủ 3 lần thì mở sự kiện.

### Hàm
- `TemporalFilter.update` ([events.py:124](app/core/events.py#L124))
- Bước nhảy lấy mẫu ở [video.py:98](app/pages/video.py#L98)

---

## 3.7 Ẩn danh: làm mờ người

### Thuật toán
YOLO COCO đã tìm được "người" ở bước nhận diện. Với mỗi khung người:
1. Nới khung rộng thêm 15% mỗi phía, để chắc chắn che hết.
2. **Thu nhỏ vùng đó 16 lần rồi phóng to lại** bằng cách giữ nguyên ô màu (nearest), nên ảnh vỡ thành các ô vuông to (pixelate).
3. Phủ thêm một lớp **làm mờ Gaussian** cho mịn.

Thu nhỏ 16 lần làm mất hẳn chi tiết khuôn mặt, nên **không thể khôi phục**.

Được dùng ở 2 chỗ: trước khi gửi ảnh cho Gemini, và trước khi lưu ảnh bằng chứng vào nhật ký.

### Hàm
`blur_people` ([render.py:76](app/core/render.py#L76))

---

## 3.8 Nhật ký sự kiện

Mỗi sự kiện vi phạm được ghi thành một dòng trong cơ sở dữ liệu **SQLite**: camera, tiêu chí, mức độ, vùng, bộ chấm (luật hay Gemini), lời giải thích, thời điểm bắt đầu và kết thúc, ảnh bằng chứng đã làm mờ. Người quản lý có thể đánh dấu "đã xử lý". Cảnh báo có thể gửi qua Telegram.

**Hàm:** lớp `EventStore` ([events.py:50](app/core/events.py#L50)) với các hàm `open` (mở sự kiện), `close` (đóng), `ack` (đánh dấu đã xử lý). Gửi Telegram: `send_telegram` ([events.py:155](app/core/events.py#L155)).

---

## 3.9 Dữ liệu huấn luyện 🔁 *(phần dữ liệu Fire-ART nhận từ Người 1)*

Người 1 lo **mô hình học thế nào**. Mục này lo **dữ liệu lấy từ đâu, xử lý ra sao**.

### Chuẩn bị dữ liệu bình chữa cháy ([src/prep_fireart.py](src/prep_fireart.py))
1. Bộ Fire-ART (giấy phép CC BY 4.0) có 15 loại thiết bị phòng cháy. Nhóm **chỉ giữ lớp bình chữa cháy**.
2. Nhãn gốc là **đa giác**, đổi thành **khung chữ nhật bao quanh**: lấy x nhỏ nhất, x lớn nhất, y nhỏ nhất, y lớn nhất của các đỉnh. Phải đổi vì YOLO cần khung chữ nhật.
3. Thêm **ảnh âm** (ảnh không có bình), để mô hình học cả cách "không báo bừa".
4. Kết quả: **358 ảnh** (179 có bình với 207 cái bình, 179 ảnh âm), chia ngẫu nhiên **287 ảnh học / 71 ảnh kiểm tra**.

### Dữ liệu LabSafe-6
| Nguồn | Số ảnh | Đóng góp |
|---|---|---|
| Open Images V7 | 2.322 | áo khoác, mũ, đồ uống, đồ ăn |
| LVIS v1 | 2.053 | ví, bình |
| Fire-ART | 358 | bình + ảnh âm |
| **Tổng** | **4.733** | 4.064 học / 669 kiểm tra |

### Thuật toán đáng nhớ: loại ảnh gần trùng bằng aHash ([build_dataset.py:46-54](app/train/build_dataset.py#L46-L54))
Mục đích: **62 ảnh kiểm tra tuyệt đối không được lọt vào tập học**, nếu không kết quả sẽ đẹp giả (học tủ).

1. Thu ảnh về **16×16 ô, đen trắng**.
2. Tính độ sáng trung bình. Ô sáng hơn trung bình ghi 1, tối hơn ghi 0. Ra một "dấu vân tay" **256 bit**.
3. So dấu vân tay của ảnh học với từng ảnh kiểm tra: đếm số bit khác nhau (khoảng cách Hamming).
4. Khác nhau **≤ 12 bit** thì coi là gần trùng và **loại ảnh đó khỏi tập học**.

Cách này bắt được cả ảnh đã bị thu nhỏ, nén lại, hay chỉnh sáng nhẹ.

---

# Bảng tra nhanh các hàm quan trọng

| Người | Mục | Hàm | File | Làm gì |
|---|---|---|---|---|
| Chung | — | `analyze` | [pipeline.py:45](app/core/pipeline.py#L45) | Chạy cả luồng cho 1 ảnh |
| N1 | 1.1 | `Detector.detect` | [detector.py:76](app/core/detector.py#L76) | Chạy 3 mô hình YOLO, gộp khung |
| N1 | 1.2 | `train_extinguisher.py` | [src/train_extinguisher.py](src/train_extinguisher.py) | Huấn luyện mô hình bình |
| N2 | 2.1 | `postprocess` | [detector.py:100](app/core/detector.py#L100) | Bỏ "chai" nằm trên bình |
| N2 | 2.2 | `evaluate` | [rules_engine.py:47](app/core/rules_engine.py#L47) | Chạy bộ luật cho mọi tiêu chí |
| N2 | 2.2 | `_occupancy` | [rules_engine.py:65](app/core/rules_engine.py#L65) | C1: tỉ lệ chiếm lối đi |
| N2 | 2.2 | `_count` | [rules_engine.py:88](app/core/rules_engine.py#L88) | C2, C4: đếm vật |
| N2 | 2.2 | `_visibility` | [rules_engine.py:110](app/core/rules_engine.py#L110) | C3: bình thấy / bị che |
| N2 | 2.3 | `kappa`, `fleiss_kappa`, `boot_ci` | [evaluate.py:41-67](src/evaluate.py#L41-L67) | Cohen κ, Fleiss κ, khoảng tin cậy |
| N3 | 3.1 | `zones_to_px` | [rules_engine.py:43](app/core/rules_engine.py#L43) | Đổi vùng 0..1 sang pixel |
| N3 | 3.2 | `propose_zones` | [segment.py:93](app/core/segment.py#L93) | Tự đề xuất vùng |
| N3 | 3.3 | `scores` | [rules_engine.py:140](app/core/rules_engine.py#L140) | Điểm an toàn có trọng số |
| N3 | 3.4 | `vlm.analyze`, `build_prompt` | [vlm.py:117](app/core/vlm.py#L117), [vlm.py:24](app/core/vlm.py#L24) | Gọi Gemini có cache, sinh prompt |
| N3 | 3.6 | `TemporalFilter.update` | [events.py:124](app/core/events.py#L124) | Chống báo động giả trên video |
| N3 | 3.7 | `blur_people` | [render.py:76](app/core/render.py#L76) | Làm mờ người |
| N3 | 3.8 | `EventStore` | [events.py:50](app/core/events.py#L50) | Ghi nhật ký sự kiện SQLite |
| N3 | 3.9 | `ahash`, `near_dup` | [build_dataset.py:46](app/train/build_dataset.py#L46) | Loại ảnh gần trùng |
