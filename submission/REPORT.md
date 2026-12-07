# LAB 21 · Báo cáo cá nhân

**Người làm:** Ho Van Dung · **Đường:** LogiX · **Model:** Qwen/Qwen3-0.6B
**Runtime đã dùng:** Google Colab Tesla T4 · **Công cụ AI:** ChatGPT
**Nguồn số liệu:** output đã lưu trong notebook Colab cá nhân. Sau khi runtime cũ reset, adapter và JSON kết quả không được lưu sang Drive; số CP3 dưới đây được chép từ bảng tổng kết trong notebook.

## 1 · Mask audit (CP1)

Ở ví dụ A-0002, mode `decision` chỉ tính loss trên lệnh `assign_vehicle` cuối cùng và token kết thúc lượt: **37/1194 token (3,1%)**. System, user, lịch sử hội thoại và tool result vẫn là context. Tool result do môi trường trả về, không phải nội dung model cần học để phát ra. Khi chạy mode `everything`, cả **1194/1194 token (100%)** chịu loss, bao gồm tool result. Audit cũng xác nhận inference prompt là prefix của training text.

## 2 · Dữ liệu và train (CP2)

| Thiết lập | Kết quả |
|---|---|
| Adapter | LoRA, r=16, α=32, all-linear |
| Learning rate / epochs | 2×10⁻⁴ / 1 |
| Train rows / steps | 1040 / 130 |
| Tổng token / token chịu loss | 1.118.648 / 34.400 (3,08%) |
| Train loss / thời gian | 0,05874 / 623,7 giây (10,4 phút) |
| Thiết bị | Colab Tesla T4, 15.360 MiB |

Adapter được lưu ở `/content/lab21/adapters/n21-lora` trong runtime lúc train. Bản adapter của lần chạy cũ không được lưu sang Drive nên không thể khôi phục từ runtime đã reset.

## 3 · So sánh base và adapted (CP3)

So sánh dùng cùng 60 dev task IDs mỗi contract, k=3. Các run trong notebook đều mang nhãn `live`.

| Run | Contract / mode | pass¹ | pass³ | Format | Prompt tok/call | Tok/solved |
|---|---|---:|---:|---:|---:|---:|
| Base | tool / zero | 0,10 | 0,07 | 1,00 | 946 | 17.387 |
| Base | tool / few | 0,29 | **0,27** | 1,00 | 1.918 | 13.700 |
| Adapted | tool / zero | **0,91** | **0,87** | 1,00 | 1.051 | **3.650** |
| Base | sql / few | 0,28 | 0,15 | 0,65 | 471 | 1.780 |
| Adapted | sql / few | 0,41 | 0,33 | 1,00 | 471 | 1.241 |

Prompt base tốt nhất là `few`: pass³ **0,2667**. Adapter đạt **0,8667** trên tool zero-shot, cao hơn **0,6000**; tokens/solved giảm từ **13.700** xuống **3.650**. SQL là contract không train dùng làm regression check; điểm pass³ tăng từ **0,1500** lên **0,3333** (Δ **+0,1833**), không thấy regression trong phép đo này.

## 4 · Export và round-trip (CP4) — đang dở

Log Colab cũ ghi nhận các trạng thái sau. Tổng số episode mục tiêu là 90 (30 task × k=3).

| Phần | Trạng thái trong log | Điều chưa có |
|---|---|---|
| Merge adapter | Hoàn tất; đã tạo `out/merged` | Không có bản lưu hiện tại để kiểm tra lại |
| GGUF f16 | Đã tạo, có chat template; chạy xong **90/90** episode trong **1825 giây** | Không có pass rate tổng hợp hoặc kích thước file |
| GGUF Q8_0 | Đã tạo; log dừng ở **69/90** episode sau **1553 giây** | Chưa đủ 90 episode nên chưa có kết quả cuối |
| GGUF Q4_K_M | Đã tạo | Log không ghi nhận lượt đánh giá hoàn tất |
| `results/export.json` | Không thấy kết quả hoàn chỉnh | Chưa xác nhận round-trip tổng thể |

Vì vậy CP4 mới hoàn tất một phần: f16 có tiến độ đánh giá đầy đủ nhưng thiếu số pass tổng hợp; Q8_0 đang chạy dở; Q4_K_M chưa có kết quả đánh giá được xác nhận. Không suy ra pass rate hay kích thước GGUF từ log này. Các file chỉ ở runtime Colab tạm thời, hiện không có link tải.

## 5 · Giới hạn dữ liệu

CP1–CP3 đã chạy và các số ở trên được chép từ output lưu trong notebook. Các JSON chi tiết của CP3 không được tải về repo; vì thế báo cáo này chưa thể đối chiếu từng run với `results/compare.json` tại máy local. CP4 còn dở như ghi ở trên và được bỏ qua theo phạm vi hiện tại.
