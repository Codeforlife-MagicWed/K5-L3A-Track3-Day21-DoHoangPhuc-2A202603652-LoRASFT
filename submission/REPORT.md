# LAB 21 · Báo cáo (1 trang)

Nhóm: Đỗ Hoàng Phúc (cá nhân, MSSV 2A202603652) · Máy: Google Colab (T4 GPU cho CP1–CP3; CPU cho CP4 `llama-server`) · Adapter: live do nhóm train (`adapters/n21-lora`)
Đường: LogiX (mặc định) · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L3A-Track3-Day21-DoHoangPhuc-2A202603652-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [n21-lora.zip](https://drive.google.com/file/d/1SC7sxt0KBVOAQgsQh6JxBkV0q0c1MDvJ/view?usp=drivesdk) · [n21-Q4_K_M.gguf](https://drive.google.com/file/d/10j06cJypF6-fk7Kj-wUTcLtxpoRgF4yJ/view?usp=drive_link) · Công cụ AI đã dùng: Antigravity (hỗ trợ kiểm tra môi trường, chạy script trên Colab qua MCP, tổng hợp báo cáo)

## 1 · Mask audit
Ở chế độ `decision`, chỉ có **37 / 1194 token (3.1%)** ở quyết định cuối (`<tool_call>…</tool_call><|im_end|>`) được tính loss; toàn bộ system prompt, câu hỏi người dùng, các lượt trước đó, khối `<think></think>` và mọi `tool result` đều bị loại (`tool results supervised = False`). `tool result` không bao giờ được tính loss vì đó là phản hồi từ môi trường (SQLite), không phải đầu ra của model — train lên nó sẽ dạy model tự bịa observation; đồng thời tách mỗi quyết định thành một dòng riêng đảm bảo prompt lúc inference luôn là prefix chính xác của văn bản training (`True`).

## 2 · Train
Config: LoRA `r=16`, `α=32`, `all-linear`, `lr=2e-4`, `epochs=1`, `fp16` trên Tesla T4 (`10,092,544` trainable params = `1.67%`), lọc pool `1058 → 782` (verdict) `→ 727` (dedupe), tách held-out theo `task_id` (task dev không bao giờ vào train) · rows: `1040` (`3.1%` supervised tokens) · thời gian: `11.2` phút.
Train loss giảm từ `0.645` (step 5) xuống `0.0046` (step 130, trung bình `0.05832`), nhưng loss giảm chỉ cho thấy model khớp phân phối token trên tập train chứ không đảm bảo thực thi đúng chuỗi tool-call end-to-end trên database dev — phải dùng kết quả chấm ở Bước 3 để kết luận.

## 3 · Base vs adapted trên cùng dev task IDs (30 dev tasks / contract, k = 3, tất cả `live`)

| | prompt | pass^3 | tokens / solved |
|---|---|---|---|
| base (zero-shot, tham khảo) | zero | 0.13 | 8897 |
| base (prompt tốt nhất) | few | 0.37 (0.3667) | 10599 |
| adapted (`adapters/n21-lora`) | zero | 0.97 (0.9667) | 2976 |
| regression: Contract B (`sql`) | base `few` → adapted `few` | 0.13 (0.1333) → 0.13 (0.1333) (`delta = 0.0`) | 2271 → 2088 |

Kết luận: LoRA SFT trên `Qwen3-0.6B` **thắng vượt trội** prompt mạnh nhất của base (`few-shot`) trên Contract A (`tool`): `pass^3` tăng từ **0.37 lên 0.97** (`pass^1`: `0.39 → 0.99`), đồng thời giảm chi phí token trên mỗi task giải được gần **3.6×** (`10599 → 2976`) vì không cần nhồi 4 ví dụ vào prompt và ít lượt hỏng hơn. Trên Contract B (`sql`, không được train), `pass^3` giữ nguyên `0.1333 → 0.1333` (`delta = 0.0`, tỷ lệ đúng format SQL còn tăng `0.66 → 0.88`), cho thấy adapter không gây regression trên năng lực text-to-SQL.

## 4 · Export (10 dev tasks đầu, cùng `task_ids`, k = 3)

| file | MB | pass^3 | pass^1 | format |
|---|---|---|---|---|
| trước export (HF · cùng 10 task) | — | 0.90 | 0.97 | 1.00 |
| `n21-f16.gguf` | 1198.2 | 1.00 | 1.00 | 1.00 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.90 | 0.97 | 1.00 |

Export sang GGUF và lượng tử hóa xuống `Q4_K_M` (giảm dung lượng từ `1198.2 MB` xuống `396.7 MB`, nhỏ hơn ~3×) **không làm mất điểm** so với bản HF trước export (`pass^3 = 0.90`, `format = 1.00`). Chat template của Qwen3 đã được nhúng đầy đủ trong file GGUF (`template_in_gguf = true`, 4168 ký tự) và `llama-server --jinja` nhận đúng `template_kwargs_sent = true`.

## 5 · Điều chúng tôi chưa chắc
- **Cỡ mẫu dev:** CP3 chạy trên 30 dev tasks đầu mỗi contract (`--limit 30`, giảm `--batch 4` để tránh OOM trên T4 ở `few-shot`) và CP4 chạy trên 10 dev tasks đầu (`--limit 10`) do tốc độ CPU của `llama-server`; chưa đo hết toàn bộ 60 dev tasks.
- **Phương sai & cấu hình:** Chỉ chạy 1 seed huấn luyện, `k = 3` lượt/task (`temperature = 0.7`) và 1 cấu hình LoRA cố định; chênh lệch `0.90 → 1.00` giữa HF và `n21-f16.gguf` trên 10 task có thể do nhiễu sampling ở cỡ mẫu nhỏ.
- **Baseline & quant chưa thử hết:** Chưa chạy `many-shot` cho base ở CP3, chưa đo thêm `Q8_0` và cờ `--no-template-kwargs` ở CP4.
