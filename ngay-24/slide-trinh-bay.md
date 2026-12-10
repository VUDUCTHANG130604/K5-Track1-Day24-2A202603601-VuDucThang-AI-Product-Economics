# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất **Thử nghiệm nhỏ** SổSạch trong 3 tháng trên 15 văn phòng kế toán với giá gói kết hợp **1.990.000 đồng/tháng** (gồm 1.000 hoá đơn) và phí vượt **2.200 đồng/hoá đơn**, vì kịch bản cơ sở đạt NPV **+935,5 triệu** (LTV ÷ CAC 10,1 lần) nhưng kịch bản xấu âm **-5.001,5 triệu** và hết tiền ở tháng **7**.

- **Cấu trúc chi phí & giá:** Tổng chi phí mỗi hoá đơn là **704 đồng** (trong đó gọi AI **254 đồng**, nhỉnh hơn chi phí kế toán kiểm tra **250 đồng**); phí vượt **2.200 đồng** cao hơn giá sàn **2.113 đồng**.
- **Điều kiện mở rộng & phòng thủ:** Chỉ mở rộng khi giữ được từ **11 khách mới/tháng** và hoàn vốn CAC dưới **4 tháng**; nếu kịch bản xấu xảy ra, từ tháng 4 cắt giảm 30% chi phí cố định bằng cách hoãn tuyển nhân sự và thu hẹp tiếp thị.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

Tiền mặt thấp nhất và thời điểm hết tiền: cơ sở **173,3 triệu đồng**, **không hết tiền trong 24 tháng**; kịch bản xấu **-3.088,7 triệu đồng**, **hết tiền tháng 7** (sheet 5, C46:C47 và D46:D47).

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704 đ | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,8% | Sheet 4, C7 |
| LTV ÷ CAC | 10,1 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,6 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,3 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,0 tháng | Sheet 4, D12 |
| NPV 24 tháng | 935,5 triệu | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -5.001,5 triệu | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 7 | Sheet 5, D47 |

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất:** **Doanh thu bình quân giảm** (khi giảm 20%, NPV giảm **2.900,6 triệu** xuống **-1.965,1 triệu** và hết tiền ở tháng **8**). Nguyên nhân dễ biến động là nhóm văn phòng lớn (30% số khách) tạo tới **64,9% doanh thu** nhưng phải trả **8.590.000 đồng/tháng** (**107,4%** lương 1 nhân viên nhập liệu 8 triệu), dễ mặc cả hoặc rời đi; nếu nhóm này bỏ đi và thay bằng văn phòng nhỏ, NPV giảm còn **-3.827,4 triệu** (hết tiền tháng 7).
- **Luật xử lý:** **NẾU** doanh thu bình quân mỗi khách dưới **3.714.000 đồng/tháng** **TRONG** 2 tháng liên tiếp trên ít nhất 15 văn phòng **THÌ** dừng mở rộng và thiết kế lại gói bậc thang cho văn phòng lớn **KHÔNG THÌ** không giảm giá gói cơ bản hay chuyển sang gói không giới hạn.
- **Mức cảnh báo theo dõi hằng tuần (ngưỡng hoà vốn):** Doanh thu bình quân `< 3.713.926 đ/tháng`, biên gộp `< 62,3%`, khách mới `< 11 văn phòng/tháng`, CAC `> 11.097.587 đ`, chi phí cố định `> 245.357.465 đ/tháng`, chia đối tác `> 6,5%`.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
