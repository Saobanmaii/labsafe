# Kịch bản trình bày LabSafe: demo + kiến thức (3 người luân phiền)

Đề tài **CVFP26BCPPRJC025**: Đánh giá điều kiện gọn gàng, vệ sinh và an toàn trong phòng thí nghiệm.

**Người 1** = nhận diện và huấn luyện (YOLO). **Người 2** = bộ luật và đánh giá. **Người 3** = vùng, phân đoạn, video, hệ thống.
Phân chia giống [THUAT_TOAN_VA_HAM.md](THUAT_TOAN_VA_HAM.md). File đó là **tài liệu tra cứu**; file này là **lời nói lên lớp**.

**Cách dùng file này:**

- Đoạn in nghiêng trong khung `>` là **lời thoại**: đọc trước vài lần, khi nói thì dùng lời của mình, không đọc nguyên văn.
- **"Vẽ lên bảng"** là ví dụ tính tay: thầy hay hỏi "em tính thử xem", nên phải tự tính lại được.
- **"Vì sao nhóm chọn vậy"** là phần cho thầy thấy nhóm **hiểu** chứ không chỉ chạy code: lựa chọn nào cũng có lý do và có cái giá phải trả.
- **"Nếu thầy hỏi sâu"** chỉ nói khi thầy hỏi.

---

## Lịch trình (khoảng 45 phút)

| Phần | Nội dung                                            | Ai nói                   | Thời gian |
| ---- | --------------------------------------------------- | ------------------------ | --------- |
| A    | Mở đầu: bài toán, cách tiếp cận, kết quả một câu    | Người 1                  | 3'        |
| B    | Demo trên web (8 bước, luân phiền)                  | 1 → 2 → 3 → 2            | 15'       |
| C1   | Kiến thức: nhận diện đồ vật, huấn luyện             | Người 1                  | 7'        |
| C2   | Kiến thức: bộ luật hình học, đánh giá               | Người 2                  | 7'        |
| C3   | Kiến thức: vùng, phân đoạn ngữ nghĩa, video, Gemini | Người 3                  | 8'        |
| D    | Kết quả, hạn chế, hướng phát triển, kết luận        | 2 → 1 → 3                | 5'        |
| E    | Hỏi đáp (bộ câu hỏi ở cuối file)                    | Ai phụ trách thì trả lời | còn lại   |

**Nếu thầy chỉ cho 20 phút:** A (2') → B bước 2, 5, 6 (8') → mỗi người nói đúng các mục có dấu ⭐ (3' mỗi người) → D (1').

---

# PHẦN A. MỞ ĐẦU (Người 1, 3 phút)

> _"Em chào thầy. Nhóm em gồm Trần Tuấn Kiệt, Lành Diệu Hương, Lê Quốc Dũng, làm đề tài đánh giá điều kiện gọn gàng, vệ sinh và an toàn trong phòng thí nghiệm."_

> _"Bài toán là: cho một ảnh hoặc video từ camera phòng thí nghiệm, máy phải tự trả lời phòng có vi phạm hay không, vi phạm ở đâu và vì sao. Nhóm em chọn 4 tiêu chí thường gặp nhất:_
>
> - _C1: lối đi bị vật cản chắn,_
> - _C2: đồ cá nhân để trên bàn thí nghiệm,_
> - _C3: bình chữa cháy bị che,_
> - _C4: có đồ ăn, đồ uống trong phòng."_

> _"Khó khăn chính là: **vi phạm không phải là một đồ vật**. Một cái ghế không sai; ghế nằm giữa lối đi mới sai. Một cái balo không sai; balo đặt trước bình chữa cháy mới sai. Nên nếu chỉ huấn luyện một mô hình nhận diện thì không đủ, mà phải biết đồ vật **nằm ở đâu so với các khu vực của phòng**."_

> _"Vì vậy nhóm em chia bài toán làm hai tầng:_
>
> 1. _Tầng **nhìn**: mô hình YOLO tìm đồ vật và vị trí (khung chữ nhật)._
> 2. _Tầng **suy luận**: bộ luật hình học so khung đồ vật với các vùng đã vẽ cho camera (lối đi, mặt bàn, chỗ đặt bình) để kết luận đạt hay vi phạm, kèm lời giải thích._
>
> _Trên nền đó nhóm làm thêm phần mở rộng của đề: bảng kiểm cấu hình được, cảnh báo theo vùng, nhật ký sự kiện có ảnh đã làm mờ người, chấm điểm theo nhóm tiêu chí, xử lý video, và tự đề xuất vùng bằng phân đoạn ngữ nghĩa."_

> _"Để biết máy chấm có đúng không, nhóm chụp 62 ảnh ở 6 góc camera, 3 người chấm độc lập, rồi so máy với người bằng hệ số Cohen's kappa. Kết quả: lối đi 0,74, đồ cá nhân 0,58, bình chữa cháy 0,90, ăn uống 0,90."_

> _"Buổi hôm nay nhóm em sẽ demo trước, sau đó mỗi bạn trình bày phần kiến thức mình phụ trách, cuối cùng là kết quả và hạn chế."_

**Sơ đồ nên vẽ lên bảng ngay từ đầu (để cả buổi chỉ vào):**

```
Ảnh / khung video
   │
   ▼
① YOLO (3 mô hình) ─► danh sách khung: (tên vật, độ tự tin, x1,y1,x2,y2)        [Người 1]
   │
   ▼
② Hậu xử lý: bỏ "chai" nằm đè lên bình chữa cháy                                [Người 2]
   │
   ▼
③ Vùng của camera (lối đi, mặt bàn, chỗ bình) — vẽ tay hoặc tự đề xuất           [Người 3]
   │
   ▼
④ Bộ luật hình học C1–C4 ─► Đạt / Vi phạm + lý do + khung bằng chứng             [Người 2]
   │
   ▼
⑤ Điểm an toàn 0–100 ─► (video) bộ lọc thời gian ─► làm mờ người ─► nhật ký     [Người 3]
```

---

# PHẦN B. DEMO (15 phút)

### Chuẩn bị trước buổi (làm ở nhà, kiểm tra lại trước giờ trình bày 15 phút)

- [ ] Nháy đúp `run_demo.bat`, trình duyệt mở `http://localhost:8501`.
- [ ] Mở thử trang **Phân tích ảnh** một lần để mô hình nạp xong (lần đầu chậm khoảng 30 giây).
- [ ] Trang **Vùng camera**: bấm thử "Đề xuất vùng" một lần để nạp SegFormer, rồi **không bấm Áp dụng**.
- [ ] Có sẵn video `demo_p602b.mp4` trong danh sách video mẫu.
- [ ] Mở sẵn file [THUAT_TOAN_VA_HAM.md](THUAT_TOAN_VA_HAM.md) ở cửa sổ khác phòng khi thầy hỏi tới code.
- [ ] Không bật chương trình nào khác dùng GPU (huấn luyện, game).

**Quy ước:** người đang nói là người cầm chuột. Đổi người thì nói câu chuyển (in đậm cuối mỗi bước).

---

### Bước 1. Trang Tổng quan (Người 1, 1 phút)

**Bấm:** mở trang **Tổng quan**.

> _"Đây là trang tổng quan. Bên trái là thanh điều hướng: phần giám sát gồm phân tích ảnh, video và nhật ký; phần cấu hình gồm bảng kiểm và vùng camera; cuối cùng là trang đánh giá mô hình. Cuối thanh bên trái là trạng thái hệ thống: Gemini đã có key chưa, đang bật mấy tiêu chí, bao nhiêu camera đã vẽ vùng. Cái chuông góc trên hiện số sự kiện vi phạm chưa được xác nhận."_

**→ Chuyển:** _"Em sẽ cho thầy xem máy chấm một ảnh."_

---

### Bước 2. Phân tích một ảnh vi phạm ⭐ (Người 1 rồi Người 2, 4 phút)

**Bấm:** trang **Phân tích ảnh** → Nguồn ảnh: **Ảnh mẫu (bộ dữ liệu)** → chọn **v2c_05** → Chế độ chấm: **Bộ luật (YOLO + luật)**.

**Người 1 nói (phần nhận diện):**

> _"Ảnh này chụp từ góc camera v2c. Máy chạy 3 mô hình YOLO trên ảnh. Thầy mở mục 'Chi tiết các đối tượng phát hiện' thì thấy từng khung: tên lớp, độ tự tin, mô hình nào tìm ra, và khung đó là bằng chứng cho tiêu chí nào. Ví dụ ghế do YOLO11s học trên COCO tìm ra, còn bình chữa cháy do mô hình nhóm em tự huấn luyện tìm ra, vì COCO không có lớp bình chữa cháy."_

**Bấm:** mở mục **Chi tiết … đối tượng phát hiện**, chỉ vào cột "Mô hình" và "Bằng chứng cho".

**→ Chuyển:** _"Còn từ các khung này máy kết luận vi phạm thế nào thì bạn [Người 2] trình bày."_

**Người 2 nói (phần luật):**

> _"Ảnh này điểm 50/100, vi phạm C1 và C2. Mỗi thẻ bên phải ghi rõ con số đo được. Ví dụ C1: vật cản chiếm bao nhiêu phần trăm diện tích lối đi, so với ngưỡng 5%. C2: đếm được bao nhiêu đồ cá nhân trên mặt bàn, so với ngưỡng 3 vật. Trên ảnh, khung đỏ là vật gây vi phạm, vùng tô màu là lối đi, mặt bàn, chỗ đặt bình."_

> _"Điểm quan trọng là **máy không chỉ nói 'vi phạm' mà nói được vì sao**, và người quản lý kiểm tra lại được bằng mắt. Ảnh này có nhãn của 3 người chấm, nên trang còn hiện máy khớp với người mấy trên 4 tiêu chí."_

> _"Điểm 50 tính thế này: C1, C3 mức độ cao, trọng số 3; C2, C4 mức trung bình, trọng số 2. Ảnh này đạt C3 và C4, được 3 + 2 = 5 trên tổng 10, nên 50 điểm."_

---

### Bước 3. Lọc "chai" nằm trên bình chữa cháy (Người 2, 1,5 phút)

**Bấm:** chọn ảnh **v1_01** → mở **Chi tiết … đối tượng phát hiện** → chỉ dòng chữ nhỏ **"Đã loại bỏ (hậu xử lý)"** ở cuối.

> _"Đây là một lỗi nhóm em phát hiện khi phân tích kết quả: YOLO học trên COCO không biết bình chữa cháy, nên hay nhận nhầm bình đỏ thành 'bottle' (chai). Máy tưởng có đồ uống nên báo nhầm C4. Nhóm em thêm bước hậu xử lý: khung 'chai' nào đè lên khung bình từ 50% diện tích trở lên thì bỏ đi. Ở ảnh này máy đã bỏ một khung 'bottle' độ tự tin 0,60 nằm đúng chỗ cái bình. Sau khi thêm bước này, kappa của C4 tăng từ 0,78 lên 0,90, số lần báo nhầm giảm từ 7 xuống 1."_

---

### Bước 4. Bảng kiểm cấu hình được (Người 2, 1,5 phút)

**Bấm:** trang **Bảng kiểm**. Mở tiêu chí C2.

> _"Đề yêu cầu bảng kiểm cấu hình được. Mỗi tiêu chí khai báo: loại luật, vùng áp dụng, danh sách lớp đồ vật, ngưỡng và mức độ nghiêm trọng. Ví dụ C2 là luật 'đếm trong vùng', vùng mặt bàn, các lớp điện thoại, laptop, balo, túi xách, sách, ngưỡng 3. Muốn thêm một tiêu chí mới, ví dụ 'không để thùng carton trước cửa', chỉ cần khai báo ở đây, **không phải sửa code**, vì bộ luật đọc cấu hình rồi gọi đúng hàm theo loại luật."_

_(Nếu muốn minh hoạ: đổi ngưỡng C2 từ 3 xuống 2, quay lại phân tích ảnh để thấy kết quả đổi, rồi bấm **Khôi phục mặc định**. Chỉ làm nếu còn thời gian.)_

**→ Chuyển:** _"Các vùng lối đi, mặt bàn, chỗ bình mà bộ luật dùng thì bạn [Người 3] sẽ trình bày."_

---

### Bước 5. Vùng camera và tự đề xuất vùng ⭐ (Người 3, 2,5 phút)

**Bấm:** trang **Vùng camera** → chọn camera **p602b**.

> _"Mỗi góc camera được vẽ vùng một lần, giống cấu hình vùng cấm của camera giám sát thật: nhấp chuột đặt từng đỉnh đa giác rồi bấm hoàn tất. Toạ độ lưu theo tỉ lệ 0 đến 1 so với chiều rộng và chiều cao ảnh, nên ảnh 4K hay video 1080p đều dùng chung được một bộ vùng."_

**Bấm:** mở **🪄 Tự đề xuất vùng bằng phân đoạn ngữ nghĩa** → **Đề xuất vùng cho camera này**. Chờ ảnh so sánh hiện ra. **Không bấm Áp dụng.**

> _"Đề có gợi ý dùng semantic segmentation, nên nhóm em làm thêm chức năng tự đề xuất vùng. Mô hình SegFormer-B5 gán nhãn cho **từng điểm ảnh**: điểm nào là sàn, điểm nào là bàn. Phần sàn thành đề xuất lối đi, phần bàn thành đề xuất mặt bàn, còn vị trí bình lấy từ mô hình bình nhóm tự huấn luyện. Bên trái là vùng hiện tại, bên phải là vùng máy đề xuất."_

> _"Nhóm em đã đo trên 6 góc camera: chỉ dùng vùng tự động thì C3 được 0,87, bằng vẽ tay; C2 được 0,55, gần bằng 0,58 khi vẽ tay; nhưng C1 chỉ 0,34 so với 0,71. Lý do là **sàn chưa chắc là lối đi**: máy thấy cả mặt sàn, còn lối đi là quy định của phòng. Nên trong sản phẩm, chức năng này là trợ lý: máy đề xuất, người sửa lại."_

---

### Bước 6. Video thật quay ở phòng 602 ⭐ (Người 3, 3 phút)

**Bấm:** trang **Video & camera** → Tệp video → video mẫu **demo_p602b.mp4** (camera tự chọn p602b) → Tốc độ **4x** → **▶ Bắt đầu giám sát**.

> _"Đây là video nhóm em quay ở phòng 602, camera đặt cố định, gần 7 phút, có lần lượt các cảnh vi phạm. Máy lấy mẫu mỗi giây một khung để chấm. Một vi phạm phải kéo dài **3 giây liên tục** mới thành sự kiện, và phải hết vi phạm 3 giây liên tục mới đóng sự kiện. Làm vậy để người đi ngang qua che bình một giây thì không bị báo động."_

**Nói theo mốc thời gian trên video** (ở 4x mỗi mốc tới nhanh, cứ chỉ vào khi tới):

| Thời điểm video     | Cảnh                                            | Hệ thống báo                                        |
| ------------------- | ----------------------------------------------- | --------------------------------------------------- |
| 0–58 s              | Phòng gọn                                       | Không vi phạm, điểm 100                             |
| khoảng 59 s         | Kéo ghế, để túi ra lối đi                       | **Mở sự kiện C1** (vật cản chiếm khoảng 16% lối đi) |
| khoảng 120 s        | Dọn lối đi                                      | Đóng C1                                             |
| khoảng 185 s        | Bày balo, laptop, túi, sách, điện thoại lên bàn | **Mở C2** (4 đồ cá nhân trên bàn)                   |
| khoảng 270 s        | Chai nước lên bàn                               | **Mở C4**                                           |
| khoảng 343 s        | Ghế + balo che bình chữa cháy                   | **Mở C3** (bị che khoảng 40%, ngưỡng 33%)           |
| khoảng 389 s trở đi | Dọn sạch                                        | Đóng hết sự kiện                                    |

> _"Bên phải là trạng thái từng tiêu chí và danh sách sự kiện mở, đóng. Chạy xong, bên dưới có biểu đồ diễn biến: mỗi hàng là một tiêu chí, đỏ là vi phạm theo thời gian."_

**Nếu thầy hỏi "sao có lúc báo C3 vài giây?":**

> _"Đó là lúc có người đứng ngay trước bình chữa cháy để bày đồ, nên bình bị che thật. Bộ lọc 3 giây đã bỏ qua phần lớn các lần đi ngang. Nếu muốn chặt hơn thì tăng số khung xác nhận lên 5, đổi lại báo chậm hơn 2 giây."_

---

### Bước 7. Nhật ký sự kiện (Người 3, 1 phút)

**Bấm:** trang **Nhật ký sự kiện**.

> _"Mỗi sự kiện vừa rồi được ghi vào cơ sở dữ liệu SQLite: camera, tiêu chí, mức độ, lời giải thích, thời điểm bắt đầu, kết thúc, và ảnh bằng chứng. Thầy thấy **người trong ảnh bằng chứng đã bị làm mờ**, vì đề yêu cầu ẩn danh. Người quản lý có thể lọc theo camera, theo tiêu chí, và đánh dấu đã xử lý."_

**→ Chuyển:** _"Còn máy chấm đúng đến đâu so với người thì bạn [Người 2] trình bày."_

---

### Bước 8. Đánh giá mô hình (Người 2, 1,5 phút)

**Bấm:** trang **Đánh giá mô hình** → tab **Đánh giá trực tiếp (bảng kiểm hiện tại)** → **▶ Chạy đánh giá trên 62 ảnh** (vài giây, vì kết quả nhận diện đã lưu đệm).

> _"Nhóm em có 62 ảnh ở 6 góc camera, 3 người chấm độc lập. Đáp án chuẩn là ý kiến đa số. Nút này chạy lại toàn bộ hệ thống với bảng kiểm đang lưu và so với đáp án ngay tại chỗ: kappa bộ luật là 0,74 / 0,58 / 0,90 / 0,90. Dòng chú thích bên dưới là mức khớp giữa 3 người với nhau (0,89 / 0,69 / 0,98 / 0,96), coi như mức trần. Bình chữa cháy và ăn uống đã gần mức của người. Đồ cá nhân yếu nhất, vì các lớp COCO không có ví, mũ, áo khoác."_

**Bấm:** kéo xuống mục **Các ảnh hệ thống chấm khác người chấm** → chọn một dòng (ưu tiên một ảnh sai C2) để hiện ảnh bằng chứng.

> _"Đây là phần phân tích lỗi: mọi ảnh máy chấm khác người đều liệt kê ở đây, bấm vào là thấy máy đã nhìn thấy gì. Các cải tiến như lấy chân vật cho C1 hay lọc chai trên bình cho C4 đều xuất phát từ việc xem từng ảnh sai như thế này."_

> _"Nhóm em cũng thử Gemini, một mô hình ngôn ngữ thị giác, làm hướng chấm thứ hai: Gemini giỏi C2 và C4 (0,88 và 0,97) nhưng kém C1 (0,44), vì nó không biết lối đi của phòng nằm ở đâu. Nên chế độ Kết hợp lấy bộ luật cho tiêu chí vị trí và Gemini cho tiêu chí đồ vật, được 0,74 / 0,88 / 0,90 / 0,97."_

_(Tab "Kết quả trong báo cáo" là bảng cũ, C4 luật ghi 0,78 vì lúc đó chưa có bước lọc chai. Nếu thầy mở tab đó thì giải thích đúng như vậy.)_

**→ Chuyển sang phần kiến thức:** _"Phần demo đến đây là hết. Giờ nhóm em trình bày kiến thức đằng sau từng khâu, bắt đầu từ khâu nhận diện."_

---

# PHẦN C1. KIẾN THỨC: NHẬN DIỆN VÀ HUẤN LUYỆN (Người 1, 7 phút)

## C1.1 ⭐ YOLO chạy như thế nào

**Nói:**

> _"Bài toán phát hiện đối tượng (object detection) là: cho một ảnh, tìm tất cả đồ vật, mỗi vật một khung chữ nhật, kèm tên lớp và độ tự tin. Nhóm em dùng YOLO, viết tắt của You Only Look Once, nghĩa là mạng chỉ chạy một lượt là ra hết các khung, nên đủ nhanh để chạy video."_

> _"Mạng gồm 3 phần:_
>
> 1. _Phần **xương sống** (backbone) là mạng tích chập: các bộ lọc trượt trên ảnh để rút đặc trưng, từ cạnh, góc ở lớp đầu đến hình dạng, bộ phận đồ vật ở lớp sâu. Mỗi lần giảm kích thước thì bản đồ đặc trưng nhỏ đi một nửa._
> 2. _Phần **cổ** (neck) trộn đặc trưng ở nhiều độ sâu khác nhau, để lớp nông (giữ chi tiết, hợp vật nhỏ) và lớp sâu (hiểu ngữ nghĩa, hợp vật to) bổ sung cho nhau._
> 3. _Phần **đầu** (head) dự đoán khung và lớp trên 3 lưới."_

**Vẽ lên bảng: vì sao có 8.400 dự đoán.** Ảnh vào 640×640, ba lưới ứng với bước nhảy (stride) 8, 16, 32 điểm ảnh:

```
640 / 8  = 80  → lưới 80×80 = 6.400 ô   (mỗi ô phụ trách vùng 8×8 px:  vật nhỏ)
640 / 16 = 40  → lưới 40×40 = 1.600 ô   (vật vừa)
640 / 32 = 20  → lưới 20×20 =   400 ô   (vật to)
                              ───────
                              8.400 dự đoán
```

> _"Mỗi ô đoán: khung (khoảng cách từ tâm ô tới 4 cạnh khung) và xác suất cho từng lớp. YOLO11 là loại không dùng khung mẫu (anchor-free): không cần định nghĩa trước các khung mẫu, ô tự đoán khoảng cách tới 4 cạnh."_

> _"Sau đó có 2 bước lọc: bỏ khung có độ tự tin dưới 0,30, rồi loại khung trùng bằng NMS."_

## C1.2 ⭐ IoU và NMS

**Vẽ lên bảng: IoU (Intersection over Union)**, độ trùng của 2 khung:

```
IoU = diện tích phần giao / diện tích phần hợp

Khung A: (0,0)–(100,100)   diện tích 10.000
Khung B: (50,0)–(150,100)  diện tích 10.000
Giao:    (50,0)–(100,100)  diện tích  5.000
Hợp = 10.000 + 10.000 − 5.000 = 15.000
IoU = 5.000 / 15.000 = 0,33
```

**NMS (Non-Maximum Suppression)**, loại khung trùng:

1. Xếp các khung cùng lớp theo độ tự tin giảm dần.
2. Lấy khung tự tin nhất, giữ lại.
3. Bỏ mọi khung cùng lớp có IoU với nó vượt ngưỡng (Ultralytics mặc định 0,7).
4. Lặp lại với các khung còn lại.

> _"Một cái ghế thường được nhiều ô cạnh nhau cùng đoán, nên ra 5–6 khung gần trùng. NMS giữ khung tốt nhất, bỏ các khung còn lại."_

## C1.3 ⭐ Ba mô hình chạy cùng lúc, và vì sao

| Mô hình                             | Tìm gì                                                          | Vì sao                                            |
| ----------------------------------- | --------------------------------------------------------------- | ------------------------------------------------- |
| YOLO11s, học sẵn trên COCO (80 lớp) | ghế, balo, túi xách, chai, cốc, điện thoại, laptop, sách, người | Có sẵn, đủ tốt cho đa số đồ vật                   |
| YOLO11n nhóm em tự huấn luyện       | bình chữa cháy                                                  | COCO **không có** lớp bình chữa cháy              |
| YOLO-World (từ vựng mở)             | thùng carton                                                    | COCO cũng không có; YOLO-World chỉ cần gõ tên lớp |

> _"YOLO-World khác ở chỗ có thêm bộ mã hoá chữ CLIP. Chữ 'cardboard box' được biến thành một vector. Mô hình so vector đó với đặc trưng của từng vùng ảnh, vùng nào giống thì báo là thùng carton. Nhờ vậy gõ tên là tìm được, không cần huấn luyện lại. Đổi lại, nó kém chính xác hơn mô hình huấn luyện riêng, nên nhóm em chỉ dùng cho lớp không có ở đâu khác."_

**Vì sao nhóm chọn vậy:** bản `s` (small) cho COCO vì nó chạy chính, cần chính xác; bản `n` (nano) cho mô hình bình vì máy nhóm chỉ có GPU 2 GB (MX350), bản nhỏ mới huấn luyện được.

## C1.4 ⭐ Huấn luyện mô hình bình: học chuyển giao

> _"Nhóm em không huấn luyện từ đầu mà dùng học chuyển giao (transfer learning): lấy YOLO11n đã học trên COCO, tức đã biết nhận cạnh, khối, đồ vật, rồi học tiếp trên ảnh bình chữa cháy. Phần rút đặc trưng gần như dùng lại được, mạng chỉ cần chỉnh để nhận thêm hình dạng bình, nên vài trăm ảnh là đủ. Nếu học từ đầu thì cần hàng chục nghìn ảnh."_

**Thông số:**

- Dữ liệu: bộ Fire-ART, chỉ giữ lớp bình chữa cháy. Có **358 ảnh**, trong đó 179 ảnh có bình (207 cái bình) và 179 ảnh âm (không có bình) để mô hình học cả cách "không báo bừa". Chia **287 ảnh học / 71 ảnh kiểm tra**.
- Ảnh 640 px, batch 8 (vì GPU 2 GB).
- **Dừng sớm** (early stopping), patience = 10: 10 epoch liền không tiến bộ thì dừng. Thực tế dừng ở epoch 46, giữ bản tốt nhất ở epoch 36.
- Tăng cường dữ liệu dùng mặc định của Ultralytics: ghép 4 ảnh (mosaic), lật ngang, đổi sáng/màu, phóng to thu nhỏ. Mục đích là mô hình thấy bình ở nhiều cỡ và điều kiện sáng khác nhau, đỡ học thuộc.

**Hàm mất mát (nói nếu thầy hỏi):** khung dùng CIoU (phạt khi khung lệch về độ trùng, khoảng cách tâm và tỉ lệ khung) cộng DFL; lớp dùng BCE (binary cross-entropy).

## C1.5 Precision, Recall, mAP

Kết quả trên 71 ảnh kiểm tra: **mAP@0,5 = 0,80**, precision 0,88, recall 0,67.

> _"Precision 0,88: mô hình nói 'có bình' thì đúng 88%. Recall 0,67: trong các bình thật, mô hình tìm ra 67%. Tức mô hình **ít báo nhầm nhưng còn sót khoảng 1/3**, thường là bình nhỏ hoặc bị che một phần."_

**Vẽ lên bảng: AP từ một ví dụ nhỏ** (3 ảnh, 4 bình thật, mô hình đưa ra 4 khung):

| Thứ tự theo độ tự tin | Khung       | Tự tin | Đúng hay sai (IoU ≥ 0,5) | Precision tại đó |
| --------------------- | ----------- | ------ | ------------------------ | ---------------- |
| 1                     | A           | 0,95   | Đúng                     | 1/1 = 100%       |
| 2                     | C           | 0,90   | Đúng                     | 2/2 = 100%       |
| 3                     | B           | 0,60   | Sai                      | (không ghi)      |
| 4                     | D           | 0,40   | Đúng                     | 3/4 = 75%        |
| —                     | bình bị sót | —      | —                        | 0%               |

AP = (100% + 100% + 75% + 0%) / 4 ≈ **0,69**. mAP là trung bình AP của các lớp (mô hình bình chỉ có 1 lớp nên mAP = AP).

> _"Ý nghĩa: khung sai đứng trước kéo precision của các khung đúng phía sau xuống, còn vật bị sót thì được 0. Nên AP chỉ cao khi vừa tìm đủ vừa ít báo nhầm."_

## C1.6 ⭐ Ví dụ nhóm em gặp: vì sao phải phóng ảnh video lên 1280

Câu chuyện này cho thầy thấy nhóm hiểu chuyện lưới ô ở mục C1.1.

> _"Video đầu tiên nhóm em quay bị nén còn 854×480 khi gửi qua Zalo. Ở góc quay đó, bình chữa cháy trong khung hình chỉ rộng khoảng 17 điểm ảnh. YOLO thu ảnh về 640, bình còn khoảng 13 điểm ảnh, chưa bằng 2 ô của lưới nhỏ nhất (mỗi ô 8 px), nên mô hình lúc thấy lúc không. Nhóm em cho mô hình đọc khung video ở kích thước 1280 thay vì 640: bình to gấp đôi, khoảng 26 điểm ảnh."_

**Số đo thật:**

| Kích thước đọc ảnh | Bình (30 khung phòng sạch) | Chai nước (10 khung) |
| ------------------ | -------------------------- | -------------------- |
| 640                | thấy 7/30                  | thấy 0/10            |
| 1280               | thấy **30/30**             | thấy **10/10**       |

> _"Đổi lại ảnh 1280 có số điểm ảnh gấp 4 lần ảnh 640 nên mỗi khung chạy chậm hơn, nhưng video chỉ chấm 1 khung mỗi giây nên vẫn kịp. Bộ 62 ảnh chụp bằng điện thoại rộng 4.000 px thì vẫn đọc ở 640 như cũ, nên số liệu đánh giá không đổi."_

## C1.7 Thử nghiệm LabSafe-6

> _"Để cải thiện C2, nhóm em thử huấn luyện một mô hình 6 lớp mà COCO thiếu: bình, áo khoác, mũ, ví, đồ uống, đồ ăn, trên khoảng 4.700 ảnh công khai từ Open Images, LVIS và Fire-ART. mAP@0,5 được 0,45; riêng ví chỉ 0,07. Đem chạy trên 62 ảnh phòng lab thì **kappa không tăng**. Lý do là dữ liệu trên mạng khác bối cảnh: áo khoác là áo đang mặc trên người, đồ vật chụp cận cảnh, còn camera phòng lab nhìn từ xa, đồ đặt trên bàn. Đây là hiện tượng lệch miền dữ liệu (domain shift). Kết luận của nhóm em: phải tự chụp ảnh đúng bối cảnh phòng lab để huấn luyện, đó là bước tiếp theo."_

**→ Chuyển sang Người 2:** _"Đến đây máy đã biết trong ảnh có gì và ở đâu. Từ đó kết luận vi phạm thế nào thì bạn [Người 2] trình bày."_

---

# PHẦN C2. KIẾN THỨC: BỘ LUẬT HÌNH HỌC VÀ ĐÁNH GIÁ (Người 2, 7 phút)

## C2.1 ⭐ Ý tưởng: tách "nhìn" và "suy luận"

> _"YOLO chỉ trả lời 'có gì, ở đâu'. Bộ luật trả lời 'có vi phạm không'. Nhóm em biểu diễn mọi thứ thành **hình học**: khung đồ vật là hình chữ nhật, vùng lối đi, mặt bàn, chỗ bình là đa giác. Rồi dùng phép giao (∩), hợp (∪) và kiểm tra điểm trong đa giác bằng thư viện Shapely."_

> _"Vì sao không huấn luyện thẳng một mạng nhận 'ảnh vi phạm' hay 'ảnh không vi phạm'? Có 3 lý do:_
>
> 1. _Nhóm em chỉ có 62 ảnh có nhãn, quá ít để học một khái niệm phức tạp như 'lối đi bị chắn'._
> 2. _Mạng như vậy không giải thích được vì sao vi phạm, còn luật thì nói được 'ghế chiếm 16% lối đi'._
> 3. _Mỗi phòng có quy định khác nhau. Với luật, đổi ngưỡng hay đổi vùng là xong, không phải huấn luyện lại."_

Có 3 loại luật:

| Loại luật                                | Tiêu chí                  | Câu hỏi luật trả lời                      |
| ---------------------------------------- | ------------------------- | ----------------------------------------- |
| Chiếm dụng vùng (`zone_occupancy`)       | C1 lối đi                 | Vật cản chiếm bao nhiêu % lối đi?         |
| Đếm trong vùng (`count_in_zone`)         | C2 đồ cá nhân, C4 ăn uống | Có bao nhiêu vật thuộc nhóm này?          |
| Nhìn thấy trong vùng (`zone_visibility`) | C3 bình chữa cháy         | Bình còn thấy rõ không, bị che bao nhiêu? |

## C2.2 ⭐ C1 Lối đi: luật chiếm dụng, và vì sao chỉ lấy "chân" vật

**Thuật toán:**

1. Lấy khung các vật cản: ghế, balo, vali, túi xách, ghế băng, thùng carton. **Người không tính**, vì người đi qua lối đi là bình thường.
2. Mỗi khung chỉ lấy **25% phía dưới**, gọi là "chân" vật.
3. **Hợp** các phần chân lại, để chỗ hai vật chồng nhau không bị tính 2 lần.
4. R = diện tích (hợp các chân ∩ lối đi) / diện tích lối đi.
5. **R ≥ 5% thì vi phạm.**

**Vẽ lên bảng: vì sao lấy chân.** Camera đặt cao, nhìn chéo xuống. Cái ghế đứng **sát mép** lối đi nhưng phần lưng ghế trong ảnh lại **đè lên** hình lối đi. Nếu lấy cả khung thì báo nhầm. Chỉ phần chân mới chạm sàn, nên chân nằm trong lối đi thì vật mới thật sự trên lối đi.

```
     ┌──────┐  ← lưng ghế: trong ảnh đè lên lối đi (sai nếu tính)
     │      │
     │      │
     ├──────┤  ← 25% dưới = chân ghế: chỉ tính phần này
     └──────┘
 ────────────────── mép lối đi
```

**Vẽ lên bảng: ví dụ tính tay.**

- Lối đi: **20.000 px²**.
- Ghế: khung 100×200 → chân 100×50 = **5.000 px²**, trong đó **3.000 px²** nằm trong lối đi.
- Balo: khung 80×80 → chân 80×20 = **1.600 px²**, nằm hết trong lối đi, nhưng **400 px²** chồng lên chân ghế.
- Hợp trong lối đi = 3.000 + 1.600 − 400 = **4.200 px²**.
- R = 4.200 / 20.000 = **21% ≥ 5%** → **C1 vi phạm**.

**Vì sao ngưỡng 5%:** lối đi trong ảnh rất rộng (cả dải sàn), một cái ghế đặt giữa chỉ chiếm khoảng 5–15%. Ngưỡng 5% đủ bắt một vật cỡ balo trở lên, mà một chân ghế lấn mép thì không bị tính.

## C2.3 ⭐ C2 và C4: luật đếm, kiểm tra tâm khung trong đa giác

**Thuật toán:**

1. Lấy khung thuộc danh sách lớp. C2: điện thoại, laptop, balo, túi xách, sách. C4: cốc, chai, ly, bát, trái cây, bánh…
2. C2 có vùng mặt bàn: chỉ đếm vật có **tâm khung** nằm trong vùng. Tâm = ((x1 + x2)/2 ; (y1 + y2)/2).
   C4 không có vùng: đếm trên toàn ảnh, vì ăn uống ở đâu trong phòng cũng là vi phạm.
3. C2 vi phạm khi **≥ 3 vật**; C4 vi phạm khi **≥ 1 vật**.

**Kiểm tra điểm trong đa giác (nói nếu thầy hỏi):** dùng thuật toán bắn tia (ray casting). Từ điểm cần xét kẻ một tia sang phải, đếm số lần tia cắt cạnh đa giác: **số lẻ là ở trong, số chẵn là ở ngoài**.

```
      ┌────────┐
      │   ●────┼────►   cắt 1 lần (lẻ)  → trong
      │        │
  ●───┼────────┼────►   cắt 2 lần (chẵn) → ngoài
      └────────┘
```

**Vì sao dùng tâm khung chứ không dùng diện tích:** đồ để trên bàn thường có khung chờm ra ngoài mép bàn (laptop mở, balo to). Tâm nằm trên bàn thì gần như chắc chắn vật đang để trên bàn.

**Vì sao C2 ngưỡng 3:** một chiếc điện thoại trên bàn thì người chấm thường bỏ qua; 3 món trở lên thì cả 3 người đều coi là bừa bộn.

## C2.4 ⭐ C3 Bình chữa cháy: luật nhìn thấy

Trong vùng Z (chỗ đặt bình), tính 2 con số:

```
V (phần thấy) = diện tích (khung bình ∩ Z) / diện tích Z
O (phần che)  = diện tích (hợp các khung vật che ∩ Z) / diện tích Z
```

**Vi phạm nếu:** không thấy bình nào, **hoặc** V < 50%, **hoặc** O ≥ 1/3.

**Vẽ lên bảng:**

- Z = **10.000 px²**. Khung bình chiếm **6.000 px²** → V = 60% ≥ 50%, phần thấy đủ.
- Balo trước bình chiếm **4.000 px²** của Z → O = 40% ≥ 33% → **C3 vi phạm**.

**Bài học thật khi chạy video phòng 602 (nên kể, thầy sẽ thấy nhóm hiểu công thức):**

> _"Lần đầu em vẽ vùng bình rộng, lấy cả khoảng tường quanh 2 cái bình. Vì V chia cho diện tích vùng, nên dù máy thấy rõ cả 2 bình, V chỉ được 21%, và máy báo 'bình bị che' suốt cả video. Em vẽ lại vùng ôm sát từng bình thì V lên trên 80%, và máy chỉ báo đúng lúc ghế với balo che bình. Nghĩa là công thức này đòi hỏi **vùng bình phải vẽ sát**."_

## C2.5 Hậu xử lý: bỏ "chai" nằm trên bình

```
tỉ lệ đè = diện tích (khung chai ∩ khung bình) / diện tích khung chai
tỉ lệ đè ≥ 50% → bỏ khung chai
```

**Ví dụ:** khung "chai" 40×100 = 4.000 px², phần chồng lên bình 40×90 = 3.600 px² → tỉ lệ đè 90% → bỏ. Chai nước thật trên bàn, cách xa bình, tỉ lệ đè 0% → giữ.

**Vì sao chia cho diện tích khung chai, không dùng IoU:** khung bình thường to hơn khung "chai" nhận nhầm (chai chỉ là phần thân bình). Khi đó IoU nhỏ dù chai nằm trọn trong bình. Chia cho diện tích chai thì trả lời đúng câu hỏi "chai này có nằm trên bình không".

Kết quả: C4 tăng từ κ 0,78 lên **0,90**, báo nhầm từ 7 xuống 1.

## C2.6 ⭐ Đánh giá: Cohen's kappa

**Đáp án chuẩn:** 3 người chấm độc lập, mỗi ảnh mỗi tiêu chí lấy đa số (ít nhất 2/3 người nói vi phạm thì là vi phạm).

> _"Vì sao không dùng độ chính xác (accuracy)? C2 chỉ có 11 trên 62 ảnh vi phạm. Một máy lúc nào cũng nói 'đạt' vẫn khớp 51/62 = 82%, nghe rất cao nhưng thật ra không biết gì. Kappa trừ đi phần khớp do may rủi, nên máy như vậy có kappa bằng 0."_

```
κ = (p_o − p_e) / (1 − p_e)
p_o = tỉ lệ máy khớp đáp án
p_e = tỉ lệ khớp nếu máy đoán bừa (giữ nguyên tỉ lệ nói "vi phạm" của nó)
```

**Vẽ lên bảng: C1 của bộ luật trên 62 ảnh (số thật).**

- Đáp án: 32 vi phạm, 30 đạt. Máy: 36 vi phạm, 26 đạt. Khớp 54/62 → p_o = **0,871**.
- p_e = (32/62)(36/62) + (30/62)(26/62) = 0,300 + 0,203 = **0,503**.
- κ = (0,871 − 0,503) / (1 − 0,503) = 0,368 / 0,497 = **0,74**.

**Cách đọc:** 0,41–0,60 trung bình · 0,61–0,80 đáng kể · trên 0,80 gần như hoàn hảo (thang Landis–Koch).

**Fleiss' kappa:** cùng ý tưởng cho nhiều hơn 2 người chấm. Nhóm em dùng để đo 3 người khớp nhau đến đâu, làm mức trần: máy khó vượt được mức người khớp với người.

## C2.7 Khoảng tin cậy bootstrap và F1

**Bootstrap:**

> _"62 ảnh là ít, nên kappa có thể lệch nếu đổi bộ ảnh khác. Nhóm em bốc ngẫu nhiên có hoàn lại 62 ảnh từ chính 62 ảnh đó, tính kappa, lặp 2.000 lần, bỏ 2,5% thấp nhất và 2,5% cao nhất. Ví dụ C1 được 0,74 với khoảng tin cậy 95% là [0,56; 0,90]. Khoảng khá rộng, nên nhóm em không kết luận một phương pháp hơn phương pháp kia khi hai khoảng còn chồng nhau nhiều."_

**F1 cho C1:** TP = 30, FP = 6, FN = 2 → Precision = 30/36 = 0,83; Recall = 30/32 = 0,94; F1 = 2 × 0,83 × 0,94 / (0,83 + 0,94) = **0,88**. Bộ luật C1 thiên về **báo thừa hơn bỏ sót**, hợp với an toàn: thà nhắc nhầm còn hơn bỏ sót lối thoát hiểm bị chắn.

**→ Chuyển sang Người 3:** _"Các luật trên đều dựa vào vùng của camera, và trên video còn cần xử lý theo thời gian. Phần đó bạn [Người 3] trình bày."_

---

# PHẦN C3. KIẾN THỨC: VÙNG, PHÂN ĐOẠN NGỮ NGHĨA, VIDEO, GEMINI (Người 3, 8 phút)

## C3.1 Vùng chức năng và toạ độ chuẩn hoá

> _"Vùng lưu theo tỉ lệ 0..1. Điểm (0,5 ; 0,8) nghĩa là giữa ảnh theo chiều ngang, 80% theo chiều dọc. Khi chạy chỉ cần nhân với kích thước ảnh: ảnh 4000×3000 thành (2000 ; 2400) px, video 1920×1080 thành (960 ; 864) px. Nhờ vậy video 4K nhóm em quay được thu về 1080p mà vẫn dùng nguyên bộ vùng."_

Một loại vùng có thể gồm nhiều đa giác (ví dụ vùng bình ở phòng 602 là 2 hình chữ nhật cho 2 bình); khi chạy luật thì gộp lại thành một hình bằng phép hợp.

## C3.2 ⭐ Phân đoạn ngữ nghĩa với SegFormer

**Nói:**

> _"Phát hiện đối tượng cho khung chữ nhật quanh từng vật. Phân đoạn ngữ nghĩa thì gán nhãn cho **từng điểm ảnh**: điểm này là sàn, điểm kia là bàn, là tường. Nên nó hợp với những thứ có hình dạng bất kỳ như mặt sàn, mặt bàn, những thứ không vẽ khung chữ nhật được."_

**Kiến trúc SegFormer (nói ngắn, có thể vẽ):**

1. **Bộ mã hoá** là Transformer phân tầng (Mix Transformer), cho đặc trưng ở 4 mức: 1/4, 1/8, 1/16, 1/32 kích thước ảnh, giống ý tưởng nhiều tầng của YOLO.
2. **Tự chú ý hiệu quả** (efficient self-attention): mỗi vùng ảnh "nhìn" được toàn bộ ảnh, nên hiểu ngữ cảnh (sàn thì ở dưới, nối liền với chân bàn). Để đỡ tốn bộ nhớ, nó giảm số phần tử ở phía khoá/giá trị trước khi tính chú ý.
3. **Mix-FFN** có một lớp tích chập 3×3 thay cho mã hoá vị trí, nên chạy được ở mọi kích thước ảnh.
4. **Bộ giải mã** rất nhẹ, chỉ gồm các lớp MLP: đưa 4 mức đặc trưng về cùng kích thước 1/4, ghép lại, rồi ra 150 kênh (150 lớp của ADE20K).
5. Nhóm em phóng 150 kênh về kích thước ảnh (nội suy song tuyến), rồi mỗi điểm ảnh lấy lớp có điểm cao nhất (argmax).

Mô hình dùng: **SegFormer-B5** đã huấn luyện trên **ADE20K** (150 lớp cảnh trong nhà và ngoài trời). Nhóm em không huấn luyện lại.

**Vì sao chọn B5 mà không phải bản nhỏ B2:** thử B2 trước thì bàn thí nghiệm hay bị nhận thành tủ; B5 to hơn, nhận bàn tốt hơn. Chức năng này chỉ chạy một lần khi cài camera nên chậm vài giây cũng không sao.

## C3.3 Từ mặt nạ điểm ảnh tới đa giác vùng

Đầu vào là **ảnh phòng sạch**. Nếu có balo giữa lối đi thì chỗ đó bị gán nhãn "balo" chứ không phải "sàn", và vùng lối đi bị thủng đúng chỗ cần kiểm tra.

1. **Lấy mặt nạ:** điểm "floor, rug" → mặt nạ sàn; điểm "table, desk, counter, countertop" → mặt nạ bàn.
2. **Bỏ sàn dưới gầm bàn:** với mỗi cột ảnh, tìm mép dưới của bàn rồi bỏ dải sàn ngay bên dưới (sâu 25% chiều cao ảnh), vì gầm bàn không phải lối đi.
3. **Làm sạch bằng hình thái học (morphology)** với nhân hình elip, cỡ khoảng 1,5% cạnh ngắn của ảnh:
   - **Giãn (dilation):** điểm thành 1 nếu trong nhân có ít nhất một điểm 1, nên vùng nở ra. **Co (erosion):** điểm giữ 1 chỉ khi cả nhân toàn 1, nên vùng co lại.
   - **Đóng** = giãn rồi co: **lấp lỗ nhỏ** bên trong (ví dụ vết chân ghế trên sàn).
   - **Mở** = co rồi giãn: **xoá chấm nhiễu** lẻ tẻ bên ngoài.
4. **Bỏ mảng nhỏ:** tìm các thành phần liên thông (8 hướng), mảng nào nhỏ hơn 1% diện tích ảnh thì bỏ.
5. **Đổi mặt nạ thành đa giác:** lấy đường viền ngoài, rồi rút gọn bằng **thuật toán Douglas–Peucker**: nối hai đầu đường viền, tìm điểm xa đoạn thẳng nhất; nếu xa hơn ngưỡng (0,4% chu vi) thì giữ điểm đó và chia đôi để làm tiếp, nếu không thì bỏ hết các điểm ở giữa. Kết quả là đa giác vài chục đỉnh thay vì hàng nghìn điểm. Giữ tối đa 4 mảng lớn nhất.
6. **Vùng bình:** lấy khung bình tự tin nhất của mô hình bình, nới 15% mỗi phía.

**Đánh giá:** độ giống giữa vùng tự động và vùng vẽ tay đo bằng IoU (tô cả hai lên lưới 400×300 điểm ảnh, giao chia hợp): lối đi 0,73, mặt bàn 0,37, bình 0,31. Rồi chấm lại 62 ảnh chỉ bằng vùng tự động: C1 0,34 (vẽ tay 0,71), C2 0,55 (0,58), C3 0,87 (0,87).

> _"Thầy thấy một điều thú vị: lối đi có IoU cao nhất (0,73) nhưng kappa lại tệ nhất. Vì phần lệch rơi đúng vào chỗ quan trọng: máy lấy cả khoảng sàn sát chân ghế, sát bàn, nơi mà người không coi là lối đi, nên đồ để sát đó bị tính là chắn lối. Ngược lại vùng bình IoU thấp (khung tự động hình chữ nhật, vẽ tay hình khác) nhưng chức năng như nhau nên kappa bằng vẽ tay. Nghĩa là IoU của vùng không nói hết, phải đo bằng kết quả cuối."_

## C3.4 Điểm an toàn 0–100

```
Điểm = 100 × (tổng trọng số tiêu chí Đạt) / (tổng trọng số tiêu chí chấm được)
Trọng số: mức Cao = 3 (C1, C3), mức Trung bình = 2 (C2, C4)
```

- Chỉ vi phạm C1: (2 + 3 + 2) / 10 → **70**. Chỉ vi phạm C4: 8/10 → **80**. Chắn lối thoát hiểm bị trừ nặng hơn để đồ ăn trên bàn.
- Tiêu chí chưa vẽ vùng thì "không chấm được", **bỏ khỏi mẫu số** chứ không coi là đạt, để điểm không đẹp giả.
- Điểm theo nhóm (bố trí, vệ sinh, an toàn) tính y hệt nhưng chỉ trong nhóm.

## C3.5 ⭐ Video: lấy mẫu và bộ lọc thời gian (lọc trễ)

**Lấy mẫu:** video 30 khung/giây, chấm hết thì quá chậm và không cần thiết vì phòng thay đổi chậm. Chấm 1 khung mỗi giây: bước nhảy = 30 × 1 = 30, chấm khung 0, 30, 60…

**Bộ lọc thời gian (hysteresis):** mỗi tiêu chí có 2 bộ đếm: `pos` (số giây vi phạm liên tiếp) và `neg` (số giây đạt liên tiếp).

- `pos` ≥ 3 → **mở sự kiện**.
- Đang có sự kiện và `neg` ≥ 3 → **đóng sự kiện**.

**Vẽ lên bảng:**

| Giây      | 1   | 2   | 3   | 4   | 5   | 6      | 7   | 8   | 9   | 10       |
| --------- | --- | --- | --- | --- | --- | ------ | --- | --- | --- | -------- |
| Luật chấm | VP  | VP  | Đạt | VP  | VP  | VP     | VP  | Đạt | Đạt | Đạt      |
| pos       | 1   | 2   | 0   | 1   | 2   | **3**  | 4   | 0   | 0   | 0        |
| neg       | 0   | 0   | 1   | 0   | 0   | 0      | 0   | 1   | 2   | **3**    |
| Sự kiện   |     |     |     |     |     | **MỞ** |     |     |     | **ĐÓNG** |

> _"Giây 1–2 vi phạm rồi hết ngay, như người xách balo đi ngang, nên bị bỏ qua. Từ giây 4 vi phạm kéo dài, đến giây 6 đủ 3 lần thì mở. Gọi là 'trễ' (hysteresis) vì mở và đóng đều phải chờ đủ bằng chứng, nên trạng thái không nhảy qua lại liên tục. Cái giá phải trả là báo chậm khoảng 3 giây, với phòng thí nghiệm thì chấp nhận được."_

## C3.6 Ẩn danh: làm mờ người

1. Lấy khung "người" mà YOLO COCO đã tìm, nới rộng 15% mỗi phía.
2. **Thu nhỏ vùng đó 16 lần** rồi phóng to lại theo kiểu giữ nguyên ô màu, nên ảnh vỡ thành ô vuông to (pixelate).
3. Phủ thêm lớp **làm mờ Gaussian** (σ = 3) cho mịn.

> _"Thu nhỏ 16 lần thì một khuôn mặt 64×64 px chỉ còn 4×4 = 16 điểm ảnh, thông tin đã mất hẳn nên không khôi phục được, khác với chỉ làm mờ nhẹ. Nhóm em làm mờ ở 2 chỗ: trước khi lưu ảnh bằng chứng vào nhật ký, và trước khi gửi ảnh ra ngoài cho Gemini."_

## C3.7 Gemini và chế độ Kết hợp

> _"Gemini là mô hình ngôn ngữ thị giác (vision-language model): vừa nhìn ảnh vừa hiểu chữ. Nhóm em không huấn luyện gì, chỉ viết câu hỏi (prompt). Prompt tự sinh từ bảng kiểm: ghép mô tả tiếng Anh của từng tiêu chí, yêu cầu trả về JSON gồm kết luận 0/1, lý do, và khung bằng chứng. Thêm tiêu chí mới thì Gemini chấm được luôn."_

Các chi tiết kỹ thuật:

- `temperature = 0`: bảo mô hình trả lời ổn định, ít ngẫu nhiên.
- **Bộ nhớ đệm:** tính dấu vân tay SHA-1 của (ảnh + tên mô hình + prompt). Đúng ảnh, đúng câu hỏi đã hỏi rồi thì lấy lại kết quả cũ, không tốn lượt gọi.
- **Xoay vòng API key:** gói miễn phí giới hạn số lượt mỗi ngày; key nào báo hết hạn mức (lỗi 429) hay máy chủ bận (503) thì chuyển key khác.
- Gemini trả khung theo thang 0–1000 dạng [ymin, xmin, ymax, xmax], chia 1000 để đổi về 0..1.

**Chế độ Kết hợp:** luôn chạy bộ luật trước, rồi gọi Gemini. C1, C3 giữ kết quả luật; C2, C4 lấy kết quả Gemini. Gemini lỗi thì tự quay về kết quả luật. Kết quả: **0,74 / 0,88 / 0,90 / 0,97**.

> _"Vì sao chia như vậy? Gemini nhận loại đồ vật rất giỏi, biết cả ví, mũ, áo khoác mà COCO không có, nên giỏi C2, C4. Nhưng Gemini không biết lối đi của phòng ở đâu, vì đó là quy định riêng của phòng, nên kém C1. Còn luật có vùng vẽ sẵn nên giỏi C1, C3. Mỗi bên dùng đúng thế mạnh."_

## C3.8 Dữ liệu: loại ảnh gần trùng bằng aHash

> _"62 ảnh kiểm tra tuyệt đối không được lọt vào dữ liệu huấn luyện, nếu không kết quả sẽ đẹp giả. Nhóm em dùng hàm băm trung bình (aHash): thu ảnh về 16×16 ô xám, ô sáng hơn trung bình ghi 1, tối hơn ghi 0, được dấu vân tay 256 bit. So hai ảnh bằng số bit khác nhau (khoảng cách Hamming); khác nhau từ 12 bit trở xuống thì coi là gần trùng và loại khỏi tập học. Cách này bắt được cả ảnh đã thu nhỏ, nén lại hay chỉnh sáng nhẹ."_

**→ Chuyển sang phần kết quả:** _"Đó là toàn bộ kiến thức của hệ thống. Bạn [Người 2] sẽ tổng kết kết quả."_

---

# PHẦN D. KẾT QUẢ, HẠN CHẾ, HƯỚNG PHÁT TRIỂN (5 phút)

### D1. Bảng kết quả (Người 2)

| Cohen's κ so với đa số 3 người (62 ảnh)     | C1 Lối đi | C2 Đồ cá nhân | C3 Bình  | C4 Ăn uống |
| ------------------------------------------- | --------- | ------------- | -------- | ---------- |
| Người với người (Fleiss κ), mức trần        | 0,89      | 0,69          | 0,98     | 0,96       |
| **YOLO + bộ luật (sản phẩm, chạy offline)** | **0,74**  | **0,58**      | **0,90** | **0,90**   |
| Gemini                                      | 0,44      | 0,88          | 0,78     | 0,97       |
| Kết hợp (luật C1, C3 + Gemini C2, C4)       | 0,74      | 0,88          | 0,90     | 0,97       |
| Chỉ dùng vùng tự động (SegFormer)           | 0,34      | 0,55          | 0,87     | 0,90       |

> _"C3 và C4 đã gần mức người. C1 ở mức đáng kể. C2 yếu nhất; để ý là chính 3 người chấm cũng chỉ khớp nhau 0,69 ở C2, vì 'đồ cá nhân' là khái niệm mơ hồ hơn các tiêu chí khác."_

### D2. Hạn chế (Người 1)

1. **C2 thiếu lớp đồ vật:** COCO không có ví, mũ, áo khoác. LabSafe-6 học từ ảnh trên mạng không cải thiện vì lệch miền dữ liệu.
2. **Vùng phải vẽ cho từng camera**; camera bị xê dịch thì phải vẽ lại.
3. **Vật nhỏ ở xa** (bình, chai) cần ảnh đủ phân giải: video 480p phải phóng lên mới thấy.
4. **62 ảnh còn ít:** khoảng tin cậy kappa khá rộng.

### D3. Hướng phát triển và kết luận (Người 3)

1. Nhóm đang chụp ảnh đồ cá nhân đặt trên bàn trong phòng lab thật (70 ảnh mỗi người), gán nhãn rồi huấn luyện tiếp LabSafe-6, để nâng C2 mà không cần Gemini.
2. Phát hiện camera bị xê dịch: so ảnh hiện tại với ảnh nền, lệch nhiều thì nhắc vẽ lại vùng hoặc chạy lại tự đề xuất vùng.
3. Kết nối camera IP thật thay cho tệp video (giao diện đã có sẵn ô nhập địa chỉ luồng).

> _"Tóm lại, nhóm em xây dựng hệ thống đánh giá an toàn phòng thí nghiệm theo hướng tách 'nhìn' và 'suy luận': YOLO tìm đồ vật, bộ luật hình học kết luận vi phạm có giải thích. Hệ thống chạy được cả ảnh lẫn video thật, có bảng kiểm cấu hình được, cảnh báo theo vùng, nhật ký ẩn danh và chấm điểm theo nhóm, và được đánh giá định lượng so với người chấm. Nhóm em xin cảm ơn thầy đã lắng nghe, và mong nhận câu hỏi của thầy."_

---

# PHẦN E. CÂU HỎI THẦY CÓ THỂ HỎI

## Câu hỏi chung (ai cũng phải trả lời được)

**"Tóm tắt hệ thống trong 30 giây."**

> _"YOLO tìm đồ vật và vị trí. Bộ luật dùng phép giao, hợp hình học giữa khung đồ vật và vùng đã vẽ để kết luận: C1 đo tỉ lệ lối đi bị chiếm, C2 và C4 đếm vật, C3 đo phần bình thấy được và phần bị che. Video có thêm bộ lọc thời gian chống báo động giả. Nhóm đánh giá bằng Cohen's kappa so với đa số 3 người chấm."_

**"Phần nào nhóm tự làm, phần nào dùng có sẵn?"**

> _"Dùng sẵn: YOLO11s COCO, YOLO-World, SegFormer, thư viện Ultralytics, Shapely, OpenCV, Streamlit. Nhóm tự làm: huấn luyện mô hình bình chữa cháy và LabSafe-6, thiết kế 3 loại luật và cách lấy chân vật, bước lọc chai trên bình, bộ lọc thời gian, quy trình tự đề xuất vùng từ mặt nạ phân đoạn, bộ dữ liệu 62 ảnh có 3 người chấm, video phòng 602, và toàn bộ ứng dụng."_

**"Dữ liệu 62 ảnh có dùng để huấn luyện không?"**

> _"Không. 62 ảnh chỉ dùng để đánh giá. Khi gom dữ liệu huấn luyện, nhóm còn dùng aHash để loại mọi ảnh gần trùng với 62 ảnh này."_

## Người 1

**"Tại sao chọn YOLO mà không chọn Faster R-CNN?"**

> _"Faster R-CNN là loại hai giai đoạn: tìm vùng có thể có vật rồi mới phân loại, chính xác nhưng chậm. YOLO là một giai đoạn, nhanh hơn nhiều, hợp với video. Ultralytics còn có sẵn bản học trên COCO và công cụ huấn luyện tiếp, phù hợp GPU 2 GB của nhóm."_

**"conf = 0,30 lấy ở đâu ra? Tăng giảm thì sao?"**

> _"Giảm ngưỡng thì tìm được nhiều vật hơn (recall tăng) nhưng báo nhầm nhiều hơn (precision giảm); tăng thì ngược lại. Mặc định của Ultralytics là 0,25. Nhóm em để 0,30, cao hơn một chút để bớt khung rác, nhưng không để cao như 0,5 vì đồ trong phòng lab thường nhỏ, ở xa, độ tự tin không cao, ngưỡng cao thì bỏ sót."_

**"Epoch, batch, learning rate là gì?"**

> _"Epoch là một lượt học hết toàn bộ ảnh huấn luyện. Batch là số ảnh đưa vào mạng mỗi lần cập nhật trọng số; nhóm để 8 vì GPU 2 GB. Learning rate là bước nhảy khi cập nhật trọng số theo gradient: lớn quá thì dao động, nhỏ quá thì học chậm. Nhóm dùng lịch learning rate mặc định của Ultralytics."_

**"Overfitting là gì, nhóm chống thế nào?"**

> _"Overfitting là mô hình học thuộc ảnh huấn luyện nên chạy tốt trên ảnh đã học mà kém trên ảnh mới. Nhóm chống bằng: học chuyển giao (ít tham số cần chỉnh), tăng cường dữ liệu, ảnh âm, và dừng sớm theo kết quả trên tập kiểm tra, giữ bản tốt nhất ở epoch 36."_

**"mAP@0,5 và mAP@0,5:0,95 khác gì?"**

> _"mAP@0,5 tính khung là đúng khi IoU với khung thật từ 0,5 trở lên. mAP@0,5:0,95 lấy trung bình ở 10 ngưỡng IoU từ 0,5 đến 0,95, nên đòi khung phải khít hơn. Bài này chỉ cần biết vật nằm ở khoảng nào nên nhóm báo mAP@0,5."_

**"Vì sao LabSafe-6 mAP 0,45 mà không dùng?"**

> _"mAP 0,45 đo trên ảnh cùng kiểu với ảnh học (ảnh trên mạng). Trên ảnh phòng lab thật thì kappa không tăng, có lúc còn kém hơn, vì lệch miền dữ liệu. Nhóm chỉ dùng mô hình nào làm kết quả cuối tốt lên."_

## Người 2

**"Ngưỡng 5%, 3 vật, 50%, 1/3 lấy ở đâu?"**

> _"Nhóm đặt theo ý nghĩa thực tế rồi kiểm tra trên 62 ảnh: 5% là cỡ một balo trên lối đi; 3 vật là mức cả 3 người chấm đều coi là bừa bộn; bình thấy dưới nửa hoặc bị che từ 1/3 là khó lấy khi có cháy. Các ngưỡng nằm trong bảng kiểm, phòng khác có quy định khác thì đổi được."_

**"Người đứng trên lối đi có bị tính không?"**

> _"Không. Lớp 'người' không nằm trong danh sách vật cản của C1. Nhưng người đứng trước bình thì bình bị che thật, nên C3 có thể báo; trên video thì bộ lọc 3 giây bỏ qua người đi ngang."_

**"Kappa âm nghĩa là gì?"**

> _"Kappa âm là khớp còn kém hơn đoán bừa, tức máy hay nói ngược với người. Kappa 0 là ngang đoán bừa, 1 là khớp hoàn toàn."_

**"Vì sao không dùng accuracy?"** → xem mục C2.6 (ví dụ C2: máy luôn nói 'đạt' vẫn được 82%).

**"Vì sao chia cho diện tích vùng mà không chia cho diện tích khung bình ở C3?"**

> _"Câu hỏi của C3 là 'chỗ đặt bình có trống và thấy bình không'. Chia cho vùng thì bao được cả trường hợp bình bị lấy đi (V = 0). Đổi lại vùng phải vẽ sát bình; nhóm đã gặp đúng lỗi này với video phòng 602 và đã ghi thành lưu ý khi vẽ vùng."_

**"Hai phương pháp có khoảng tin cậy chồng nhau thì kết luận gì?"**

> _"Thì chưa đủ bằng chứng để khẳng định phương pháp nào hơn. Ví dụ C2: luật 0,58 [0,22; 0,85], Gemini 0,88 [0,68; 1,00]. Hai khoảng còn chồng nhau đoạn 0,68–0,85, nên nhóm em chỉ nói Gemini có xu hướng tốt hơn rõ ở C2, muốn khẳng định chắc thì cần thêm ảnh. Khoảng của C2 rộng vì chỉ có 11 ảnh vi phạm."_

**"C2 của luật sai kiểu gì?"**

> _"Luật C2 không báo nhầm lần nào (FP = 0) nhưng bỏ sót 6 trên 11 ảnh vi phạm (TP = 5, FN = 6). Tức là khi máy nói có đồ cá nhân thì đúng, nhưng nhiều đồ máy không nhận ra vì COCO không có lớp ví, mũ, áo khoác. Đó là lý do nhóm muốn huấn luyện thêm lớp chứ không phải chỉnh ngưỡng."_

## Người 3

**"Semantic segmentation khác instance segmentation thế nào?"**

> _"Semantic gán mỗi điểm ảnh một lớp, không phân biệt từng cá thể: hai cái bàn liền nhau đều là 'bàn'. Instance segmentation tách riêng từng cái bàn. Để tìm vùng mặt bàn thì chỉ cần biết điểm nào là bàn, nên semantic là đủ."_

**"Sao không huấn luyện mô hình phân đoạn 'lối đi' luôn?"**

> _"Lối đi là quy định của từng phòng, không phải thứ nhìn thấy được: cùng một mặt sàn, phòng này coi là lối đi, phòng khác thì không. Mô hình chỉ học được 'sàn'. Ngoài ra nhóm cũng không có dữ liệu gán nhãn lối đi từng điểm ảnh. Nên nhóm để máy đề xuất sàn, người quyết định lối đi."_

**"Đóng và mở hình thái học khác nhau thế nào?"** → mục C3.3: đóng = giãn rồi co, lấp lỗ; mở = co rồi giãn, xoá chấm nhiễu.

**"Video 30 khung/giây sao chỉ chấm 1 khung/giây?"**

> _"Phòng thí nghiệm thay đổi chậm, vi phạm kéo dài hàng chục giây, nên 1 khung mỗi giây là đủ. Chấm cả 30 khung thì tốn gấp 30 lần mà không thêm thông tin. Số giây lấy mẫu chỉnh được trên giao diện."_

**"Bộ lọc thời gian làm chậm cảnh báo bao lâu?"**

> _"Khoảng 3 giây (3 khung × 1 giây). Có thể đổi trên giao diện: tăng lên thì ít báo nhầm hơn nhưng chậm hơn."_

**"Gửi ảnh cho Gemini có lộ thông tin không?"**

> _"Nhóm làm mờ người trước khi gửi, thu nhỏ ảnh, và chế độ mặc định của sản phẩm là bộ luật chạy hoàn toàn offline. Gemini là tuỳ chọn."_

**"Làm mờ người có làm sai kết quả không?"**

> _"Không, vì làm mờ sau khi YOLO đã chạy trên ảnh gốc. Ảnh làm mờ chỉ dùng để hiển thị, lưu bằng chứng và gửi Gemini."_

## Câu hỏi khó (chuẩn bị tinh thần)

**"Nếu đổi sang phòng khác thì cần làm gì?"**

> _"Gắn camera, chụp một ảnh phòng sạch, bấm tự đề xuất vùng, sửa lại lối đi, chỉnh bảng kiểm nếu quy định khác. Không phải huấn luyện lại. Đó là lợi ích của việc tách nhìn và suy luận."_

**"Đâu là điểm mới của nhóm?"**

> _"Ba điểm: (1) biểu diễn vi phạm an toàn thành luật hình học trên vùng, có giải thích và cấu hình được; (2) các xử lý rút ra từ phân tích lỗi thật: lấy chân vật cho C1, lọc chai trên bình cho C4, bộ lọc thời gian cho video; (3) đánh giá định lượng có mức trần của người và khoảng tin cậy, kể cả các kết quả không thành công như LabSafe-6 và vùng tự động cho lối đi."_

**"Nếu được làm lại, nhóm làm khác gì?"**

> _"Chụp dữ liệu đồ cá nhân trên bàn ở phòng lab ngay từ đầu để huấn luyện, thay vì thử dữ liệu trên mạng trước. Và quay video ở độ phân giải cao, gửi file gốc ngay từ lần đầu."_

---

## Phụ lục: số liệu phải thuộc

| Nội dung                    | Số                                                                                              |
| --------------------------- | ----------------------------------------------------------------------------------------------- |
| Dữ liệu đánh giá            | 62 ảnh, 6 góc camera, 3 người chấm                                                              |
| κ bộ luật C1 / C2 / C3 / C4 | 0,74 / 0,58 / 0,90 / 0,90                                                                       |
| κ người–người (Fleiss)      | 0,89 / 0,69 / 0,98 / 0,96                                                                       |
| κ Kết hợp                   | 0,74 / 0,88 / 0,90 / 0,97                                                                       |
| Mô hình bình                | 358 ảnh (287 học / 71 kiểm tra), mAP@0,5 0,80, P 0,88, R 0,67, dừng epoch 46, tốt nhất epoch 36 |
| LabSafe-6                   | 4.733 ảnh, mAP@0,5 0,45, ví 0,07, κ không tăng                                                  |
| Lọc chai trên bình          | C4 0,78 → 0,90, báo nhầm 7 → 1                                                                  |
| Vùng tự động                | IoU lối đi 0,73 / bàn 0,37 / bình 0,31; κ C1 0,34, C2 0,55, C3 0,87                             |
| Ngưỡng luật                 | C1 chân 25%, R ≥ 5% · C2 ≥ 3 vật · C3 V < 50% hoặc O ≥ 1/3 · C4 ≥ 1 vật                         |
| Video                       | 1 khung/giây, mở sau 3 khung, đóng sau 3 khung                                                  |
| Phóng ảnh video             | 640 → 1280: bình 7/30 → 30/30, chai 0/10 → 10/10                                                |
| Điểm                        | Cao = 3, Trung bình = 2; ví dụ v2c_05 = 50                                                      |

## Phụ lục: sự cố khi demo

| Sự cố                                 | Cách xử lý                                                                                                                   |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Trang trắng hoặc báo lỗi              | Bấm F5. Vẫn lỗi thì tắt cửa sổ đen, chạy lại `run_demo.bat`                                                                  |
| Video chạy giật, chậm                 | Chọn tốc độ "tối đa" hoặc lấy mẫu mỗi 2 giây. Hoặc chỉ nói theo bảng mốc thời gian ở Bước 6                                  |
| Gemini báo lỗi hoặc hết lượt          | Không demo Gemini, chỉ nói số liệu ở trang Đánh giá (đã có sẵn)                                                              |
| Lỡ bấm "Áp dụng đề xuất" ở trang Vùng | Vùng cũ được sao lưu tự động trong `app_data/zones.backup.json`; báo bạn phụ trách khôi phục sau buổi, demo tiếp bình thường |
