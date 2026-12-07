# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Thị Thu Hà (cá nhân) · Máy: Colab T4 · Adapter: live do mình train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NguyenThiThuHa-2A202603719-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: (chưa có: adapter và GGUF nằm trên Colab đã bị thu hồi, cần train lại để upload) · Công cụ AI đã dùng: Claude (đọc repo, chạy bước 1, soạn nháp mask audit)

## 1 · Mask audit
Chỉ quyết định cuối của dòng (`<tool_call>…</tool_call><|im_end|>`) mang loss: 37/1194 token (3.1%) ở dòng mẫu A-0002 bước 3. System prompt, schema tool, lời user, lượt assistant trước và mọi `<tool_response>` là context, không tính loss, vì tool result là lời của thế giới và tính loss lên nó dạy model tự bịa observation. Mode `everything` cho 100% token mang loss nên tín hiệu của quyết định thật bị loãng.

## 2 · Train
Config: r=16, α=32, all-linear, lr 2e-4, 1 epoch · rows: 1040 · thời gian: 11.3 phút.
Loss cuối khoảng 0.0046, tức model học thuộc rất nhanh format quyết định; nhưng loss thấp chỉ cho biết khớp dữ liệu train, không chứng minh giải đúng task mới nên kết luận dựa vào pass^k trên dev task.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 1.00 | 3396 |
| regression: contract còn lại | base → adapted | 0.17 → 0.30 (SQL) | |

Kết luận: Có: trên contract tool, adapted zero-shot đạt pass^k 1.00 so với 0.27 của base few-shot (prompt tốt nhất), và dùng 3396 token/task giải được thay vì 13283. Contract SQL không train vẫn không tụt (0.17 → 0.30, format 0.68 → 0.98). Cái giá là phải train và giữ adapter.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| f16 | 1198.2 | 0.97 |
| Q8_0 | 639.4 | 0.97 |
| Q4_K_M | 396.7 | 0.97 |

Export làm pass^k giảm nhẹ từ 1.00 xuống 0.9667 ở cả f16, Q8_0 và Q4_K_M (pass^1 0.9889, format 1.00), nên chênh lệch đến từ bước chuyển sang llama.cpp chứ không phải từ lượng tử hoá. Chat template có nằm trong GGUF (template_in_gguf = true). Đo trên 30 task.

## 5 · Điều chúng tôi chưa chắc
Chỉ 60 dev task (30 cho export), k=3, một seed, một lần chạy nên chênh 0.03 khi export có thể chỉ là nhiễu. Few-shot phải chạy batch 4 vì hết bộ nhớ T4 ở batch 16. Colab dùng bản thư viện đã pin (bước 1 chạy local với transformers 5.20.2). Runtime Colab bị thu hồi trước khi tải file về, nên các file trial-level và adapter không còn; `results/summary.md`, `compare.json`, `export.json` được chép từ output notebook, không có link adapter/GGUF.
