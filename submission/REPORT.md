# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Thị Thu Hà (cá nhân) · Máy: Kaggle T4 · Adapter: live do mình train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NguyenThiThuHa-2A202603719-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: adapter LoRA: https://huggingface.co/ThuHa26012005/n21-lora-logix · GGUF Q4_K_M (396.7 MB, cùng repo): https://huggingface.co/ThuHa26012005/n21-lora-logix/blob/main/n21-Q4_K_M.gguf (f16 và Q8_0 chỉ đánh giá trong results/export.json, không upload) · Công cụ AI đã dùng: Claude (đọc repo, chạy bước 1, soạn nháp mask audit)

## 1 · Mask audit
Chỉ quyết định cuối của dòng (`<tool_call>…</tool_call><|im_end|>`) mang loss: 37/1194 token (3.1%) ở dòng mẫu A-0002 bước 3. System prompt, schema tool, lời user, lượt assistant trước và mọi `<tool_response>` là context, không tính loss, vì tool result là lời của thế giới và tính loss lên nó dạy model tự bịa observation. Mode `everything` cho 100% token mang loss nên tín hiệu của quyết định thật bị loãng.

## 2 · Train
Config: r=16, α=32, all-linear, lr 2e-4, 1 epoch · rows: 1040 · thời gian: 11.9 phút.
Loss cuối khoảng 0.0041, tức model học thuộc rất nhanh format quyết định; nhưng loss thấp chỉ cho biết khớp dữ liệu train, không chứng minh giải đúng task mới nên kết luận dựa vào pass^k trên dev task.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 0.98 | 3434 |
| regression: contract còn lại | base → adapted | 0.17 → 0.33 (SQL) | |

Kết luận: Có: trên contract tool, adapted zero-shot đạt pass^k 0.98 so với 0.27 của base few-shot (prompt tốt nhất), và dùng 3434 token/task giải được thay vì 13283. Contract SQL không train vẫn không tụt (0.17 → 0.33, format 0.68 → 0.94). Cái giá là phải train và giữ adapter.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| f16 | 1198.2 | 0.97 |
| Q8_0 | 639.4 | 0.97 |
| Q4_K_M | 396.7 | 0.87 |

Export giữ f16 và Q8_0 ở pass^k 0.9667 (pass^1 0.9889, format 1.00), thấp nhẹ so với 1.00 của bản HF; Q4_K_M giảm rõ hơn xuống 0.8667 (pass^1 0.9222) dù format vẫn 1.00, nên lượng tử hoá 4-bit có cái giá thật còn Q8_0 gần như miễn phí. Chat template có nằm trong GGUF (template_in_gguf = true). Đo trên 30 task.

## 5 · Điều chúng tôi chưa chắc
Chỉ 60 dev task (30 cho export), k=3, một seed, một lần chạy nên chênh 0.03 giữa HF và f16/Q8_0 có thể chỉ là nhiễu, còn Q4_K_M thấp hơn 0.10 thì đáng tin hơn nhưng vẫn chỉ trên 30 task. Few-shot phải chạy batch 4 vì hết bộ nhớ T4 ở batch 16. Kết quả lấy từ lần chạy trên Kaggle T4 (sampling nhiệt độ 0.7 nên chạy lại sẽ lệch vài phần trăm; một lần chạy Colab trước đó cho số hơi khác và không được dùng). Adapter và GGUF Q4_K_M có link công khai trên Hugging Face; f16 và Q8_0 không upload.
