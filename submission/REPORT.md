# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Anh Tú (cá nhân) · Máy: Kaggle, GPU Tesla T4 (chỉ dùng 1 GPU) · Adapter: live do tôi train
Đường: LogiX (dữ liệu và benchmark của lab) · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NguyenAnhTu-2A202603434-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: chưa đăng công khai; adapter n21-lora (37,7 MB) và 3 file GGUF lưu ở máy huấn luyện, tôi gửi khi giảng viên cần · Công cụ AI đã dùng: Claude (Anthropic), để hướng dẫn chạy lab và soạn nháp nhận xét; số liệu lấy trực tiếp từ results/

## 1 · Mask audit
Chỉ khối `<tool_call>...</tool_call><|im_end|>` của lượt đang học được tính loss: 37 trên 1194 token (3,1%). System prompt, lời user, các lượt trước và kết quả tool (tool_response) đều bị che, vì kết quả tool là lời của môi trường chứ không phải quyết định của model. Mode `everything` tính loss trên 1194/1194 token nên sẽ dạy model chép lại luật và schema.

## 2 · Train
Config: r=16, α=32, target modules = all-linear, lr=2e-4, 1 epoch · rows: 1040 · thời gian: 11,7 phút (10.092.544 tham số huấn luyện, 1,67%).
Loss giảm xuống khoảng 0,002–0,004 nhưng chỉ cho biết model khớp dữ liệu train, không cho biết nó làm đúng task trên dev. Vì vậy kết luận dựa vào bước 3 (chạy thật, chấm bằng trạng thái SQLite cuối).

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 1.00 | 3396 |
| regression: contract còn lại (SQL) | base → adapted | 0.17 → 0.30 | |

Kết luận: train thắng prompt mạnh nhất trên contract tool (pass^k 0,27 → 1,00) và tốn ít token hơn khoảng 3,9 lần mỗi task giải được (13283 → 3396), vì adapted chạy zero-shot (prompt 1056 token/lần gọi so với 1920 của few-shot) và ít phải thử lại. Đổi lại, model chuyên hoá cho một định dạng tool-call; trên contract SQL không bị tụt (0,17 → 0,30, delta +0,13), nhưng tôi không khẳng định adapter làm SQL tốt lên (xem mục 5).

## 4 · Export

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198,2 | 0.9667 |
| n21-Q8_0.gguf | 639,4 | 0.9667 |
| n21-Q4_K_M.gguf | 396,7 | 0.90 |

Export gần như không làm mất chất lượng ở f16 và Q8_0 (còn 0,9667, pass^1 0,9889); Q4_K_M nhỏ hơn 3 lần so với f16 nhưng giảm còn 0,90. Chat template có nằm trong GGUF (`template_in_gguf: true`), cùng task IDs, và đã gửi tham số template khi gọi server.

## 5 · Điều chúng tôi chưa chắc
Chỉ có một lần train, một seed, k = 3 và 60 dev task; bước export chỉ đo 30 task, nên chênh 1–2 task đã làm pass^k đổi khoảng 0,03–0,07 (ví dụ Q4_K_M 0,90 so với 0,9667 nằm trong mức nhiễu). Mức tăng trên SQL (+0,13) cũng có thể do nhiễu lấy mẫu hoặc do base hay sai định dạng (format 0,68 so với 0,96), chưa đủ để kết luận adapter cải thiện SQL. Pass^k của HF (1,00) và của GGUF f16 (0,9667) đo trên hai stack chạy khác nhau (transformers và llama-server). Lần chạy đầu trên Colab bị mất file khi máy ảo bị thu hồi, nên toàn bộ số liệu ở đây đến từ lần chạy lại trên Kaggle.
