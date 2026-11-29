# Kết quả đạt được của sản phẩm LabSafe

_File để đọc khi thầy hỏi "kết quả của cả sản phẩm đạt được như thế nào". Đọc hết khoảng 3 phút. Phần in nghiêng là lời nói; bảng để chỉ vào màn hình hoặc đọc số._

---

## 1. Tóm lại trong một câu

> _"Sản phẩm chấm đúng như người chấm khoảng **92% số lần**, đã chạy được trên **video quay thật ở phòng 602** và bắt đúng cả 4 loại vi phạm, có đủ các chức năng mở rộng đề yêu cầu, và chạy được trên laptop GPU 2 GB."_

---

## 2. Sản phẩm làm được những gì

> _"Về chức năng, sản phẩm có đủ các phần đề tài yêu cầu, cả phần cơ bản lẫn phần mở rộng:"_

| Yêu cầu của đề | Sản phẩm đã làm |
|---|---|
| Đánh giá gọn gàng, vệ sinh, an toàn | 4 tiêu chí: C1 lối đi bị chắn, C2 đồ cá nhân trên bàn, C3 bình chữa cháy bị che, C4 đồ ăn uống |
| Chỉ ra vi phạm ở đâu, vì sao | Mỗi vi phạm có khung đỏ khoanh vật gây vi phạm, con số đo được và lời giải thích |
| Bảng kiểm cấu hình được | Trang Bảng kiểm: thêm, sửa, tắt tiêu chí, đổi ngưỡng, đổi lớp đồ vật, **không cần sửa code** |
| Cảnh báo theo vùng nguy cơ | Vùng lối đi, mặt bàn, chỗ đặt bình vẽ cho từng camera; mỗi vùng có mức nguy cơ |
| Nhật ký sự kiện | Lưu camera, tiêu chí, thời gian bắt đầu, kết thúc, ảnh bằng chứng; lọc và đánh dấu đã xử lý |
| Ẩn danh | Người trong ảnh bằng chứng và ảnh gửi Gemini đều bị làm mờ |
| Chấm điểm theo nhóm tiêu chí | Điểm an toàn 0–100, tính riêng cho từng nhóm: bố trí, vệ sinh, an toàn phòng cháy |
| Xử lý video | Tệp video, webcam, camera IP; bộ lọc thời gian chống báo động giả |
| Phân đoạn ngữ nghĩa (gợi ý của đề) | Tự đề xuất vùng lối đi, mặt bàn, chỗ bình bằng SegFormer |

---

## 3. Độ chính xác: so với người chấm

> _"Để đo, nhóm em chụp **62 ảnh ở 6 góc camera**, **3 người chấm độc lập**, lấy ý kiến đa số làm đáp án. Rồi so kết quả của máy với đáp án đó."_

### 3.1 Bản chính của sản phẩm (YOLO + bộ luật, chạy hoàn toàn offline)

| Tiêu chí | Máy khớp người | Cohen's κ | Mức (Landis–Koch) | Người với người (mức trần) |
|---|---|---|---|---|
| C1 Lối đi bị chắn | 54/62 = **87%** | **0,74** | Đáng kể | 0,89 |
| C2 Đồ cá nhân trên bàn | 56/62 = **90%** | **0,58** | Trung bình | 0,69 |
| C3 Bình chữa cháy bị che | 59/62 = **95%** | **0,90** | Gần như hoàn hảo | 0,98 |
| C4 Đồ ăn, đồ uống | 59/62 = **95%** | **0,90** | Gần như hoàn hảo | 0,96 |
| **Tổng 248 lần chấm** | **228/248 = 92%** | | | |

> _"Tính chung 4 tiêu chí trên 62 ảnh là 248 lần chấm, máy khớp với người 228 lần, tức **92%**. Nhưng nhóm em không lấy con số 92% làm thước đo chính, vì có tiêu chí rất ít ảnh vi phạm: C2 chỉ 11 trên 62 ảnh, một máy lúc nào cũng nói 'đạt' vẫn khớp 82%. Nên nhóm em dùng **hệ số kappa**, đã trừ phần khớp do may rủi."_

> _"Đọc bảng: **bình chữa cháy và ăn uống đạt 0,90**, gần bằng mức 3 người chấm khớp nhau. **Lối đi 0,74** ở mức đáng kể. **Đồ cá nhân 0,58** là yếu nhất. Nhưng chính 3 người chấm với nhau cũng chỉ khớp 0,69 ở tiêu chí này, vì 'đồ cá nhân' là khái niệm mơ hồ hơn."_

### 3.2 Máy sai theo kiểu nào

| Tiêu chí | Báo đúng vi phạm | Báo nhầm | Bỏ sót | Nhận xét |
|---|---|---|---|---|
| C1 | 30 | 6 | 2 | Hay báo thừa hơn bỏ sót: thà nhắc nhầm còn hơn bỏ sót lối thoát hiểm bị chắn |
| C2 | 5 | **0** | 6 | Không báo nhầm lần nào, nhưng sót vì COCO không có lớp ví, mũ, áo khoác |
| C3 | 31 | 2 | 1 | Rất ít sai |
| C4 | 24 | 1 | 2 | Rất ít sai |

### 3.3 Chế độ Kết hợp với Gemini (tuỳ chọn, cần mạng)

| Cohen's κ | C1 | C2 | C3 | C4 |
|---|---|---|---|---|
| Chỉ bộ luật (bản chính) | 0,74 | 0,58 | 0,90 | 0,90 |
| Chỉ Gemini | 0,44 | 0,88 | 0,78 | 0,97 |
| **Kết hợp** (luật cho C1, C3; Gemini cho C2, C4) | **0,74** | **0,88** | **0,90** | **0,97** |

> _"Nếu có mạng, chế độ Kết hợp nâng đồ cá nhân từ 0,58 lên 0,88. Bộ luật giỏi tiêu chí vị trí vì có vùng vẽ sẵn. Gemini giỏi nhận loại đồ vật. Mỗi bên dùng đúng thế mạnh."_

---

## 4. Chạy thử trên video thật ở phòng 602

> _"Ngoài ảnh tĩnh, nhóm em quay một video gần 7 phút ở phòng 602, camera để cố định, lần lượt dựng từng cảnh vi phạm. Máy chấm mỗi giây một khung hình."_

| Cảnh dựng trong video | Thời điểm | Máy báo |
|---|---|---|
| Phòng gọn | 0–58 s | Không vi phạm |
| Kéo ghế ra lối đi | 59 s → 119 s | **C1** đúng lúc, đóng khi dọn |
| Bày balo, laptop, túi, sách, điện thoại lên bàn | 185 s → 266 s | **C2** đúng |
| Để chai nước lên bàn | 272 s → 329 s | **C4** đúng |
| Ghế và balo che bình chữa cháy | 343 s → 386 s | **C3** đúng (bình bị che khoảng 40%) |
| Dọn sạch | sau 389 s | Đóng hết sự kiện |

> _"Cả **4 cảnh vi phạm đều được bắt đúng**, mở và đóng sự kiện khớp với lúc dựng cảnh. Ngoài ra có vài sự kiện C3 ngắn khi có người đứng ngay trước bình để bày đồ. Lúc đó bình bị che thật, nên đây không hẳn là lỗi. Còn người chỉ đi ngang một hai giây thì bộ lọc 3 giây đã bỏ qua."_

---

## 5. Tốc độ và phần cứng

- Laptop của nhóm: GPU **NVIDIA MX350, 2 GB**.
- Một ảnh chạy cả 3 mô hình YOLO mất trung bình **0,34 giây** (đo trên 62 ảnh).
- Video chấm 1 khung mỗi giây là đủ, vì phòng thí nghiệm thay đổi chậm.
- Bản chính chạy **hoàn toàn offline**, không cần mạng, không gửi ảnh ra ngoài.

---

## 6. Cải tiến rút ra từ việc xem từng ảnh máy chấm sai

| Vấn đề phát hiện | Cách sửa | Kết quả |
|---|---|---|
| YOLO nhận bình chữa cháy đỏ thành "chai", nên báo nhầm C4 | Bỏ khung "chai" nằm đè lên bình từ 50% trở lên | C4: κ **0,78 → 0,90**, báo nhầm **7 → 1** |
| Video nén 480p, bình và chai quá nhỏ, máy không thấy | Đọc khung video ở 1280 thay vì 640 | Bình thấy **7/30 → 30/30** khung, chai **0/10 → 10/10** |
| Camera nhìn chéo, lưng ghế đè lên hình lối đi dù ghế đứng ngoài | Chỉ tính 25% phần chân của vật | C1 không báo nhầm vì lưng ghế |
| Người đi ngang làm máy báo động giả trên video | Vi phạm phải kéo dài 3 giây mới thành sự kiện | Bỏ qua các lần đi ngang |

---

## 7. Phần chưa đạt (nói thẳng)

1. **Đồ cá nhân (C2) còn yếu khi không có Gemini** (κ 0,58), vì COCO không có ví, mũ, áo khoác. Nhóm thử huấn luyện mô hình 6 lớp bằng ảnh trên mạng nhưng κ không tăng, do ảnh mạng khác bối cảnh phòng lab. Nhóm đã chụp **129 ảnh trong phòng lab thật** để gán nhãn và huấn luyện lại.
2. **Tự đề xuất vùng chưa thay được người vẽ cho lối đi:** dùng vùng tự động thì C1 chỉ được 0,34, so với 0,71 khi vẽ tay. Vì sàn chưa chắc là lối đi. Với bình chữa cháy thì dùng được ngay (0,87, bằng vẽ tay).
3. **62 ảnh còn ít:** khoảng tin cậy của kappa khá rộng, ví dụ C1 là [0,56; 0,90].

---

## 8. Câu kết

> _"Tóm lại, sản phẩm có đủ chức năng đề yêu cầu. Bản chạy offline khớp với người chấm 92% số lần, kappa 0,74 đến 0,90 ở ba tiêu chí lối đi, bình chữa cháy, ăn uống. Trên video thật ở phòng 602, máy bắt đúng cả 4 loại vi phạm. Điểm còn yếu là đồ cá nhân, nhóm em đã có hướng xử lý bằng dữ liệu chụp tại phòng lab. Em xin hết ạ."_

---

### Nếu thầy hỏi nhanh một con số

| Câu hỏi | Trả lời |
|---|---|
| "Chính xác bao nhiêu?" | Khớp người 92% (228/248); κ 0,74 / 0,58 / 0,90 / 0,90 |
| "Tốt nhất tiêu chí nào?" | Bình chữa cháy và ăn uống, κ 0,90 |
| "Kém nhất?" | Đồ cá nhân, κ 0,58 (có Gemini thì 0,88) |
| "Chạy nhanh không?" | 0,34 giây một ảnh trên GPU 2 GB |
| "Video thật thì sao?" | 7 phút ở phòng 602, bắt đúng cả 4 cảnh vi phạm |
