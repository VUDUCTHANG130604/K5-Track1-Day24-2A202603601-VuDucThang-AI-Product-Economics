# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Phần A · Ba báo cáo tài chính | Phân loại 11 giao dịch theo kỳ phát sinh và tính thử 3 báo cáo cho Trợ Lý Xanh | Đối chiếu từng giao dịch với ghi chú cột F và tự kiểm tra logic ghi nhận theo kỳ | Kiểm tra các ô tự kiểm cột G (`G23:G72`, gồm `G33`, `G52`, `G71`) đều báo `Đạt` |
| NV1–NV3 · Số liệu Đề bài 1 SổSạch | Điền bộ số Đề bài 1 vào sheet `0_Đầu vào` đến `3_Giả định` và kiểm tra các chỉ số tính ra | Chốt chọn Đề bài 1 · SổSạch trong `README.md` và đối chiếu từng dòng nguồn | Đối chiếu từng ô với `docs/02-ba-de-gia-dinh.md`, chạy `scripts/tom_tat.py` kiểm tra đơn vị và độ sốc `B21`, `B22` |
| NV4–NV5 · Quyết định và 3 slide | Gợi ý cấu trúc 5 câu quyết định, luật `NẾU – TRONG – THÌ – KHÔNG THÌ` và khung 3 slide khớp số | Kiểm tra lập luận chọn `Thử nghiệm nhỏ`, kế hoạch cắt giảm và thông điệp trình bày | Chạy `scripts/kiem_nop_bai.py` kiểm tra khớp `9/9` dòng số trên Slide 2, 0 lỗi và 0 cảnh báo |
