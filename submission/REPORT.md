# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Thị Thu Hà (cá nhân) · Máy: [điền: Colab T4 / GPU / Mac / CPU] · Adapter: [điền: live do nhóm train / recorded của GV]
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NguyenThiThuHa-2A202603719-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [điền link HF hoặc Drive] · Công cụ AI đã dùng: Claude (đọc repo, chạy bước 1, soạn nháp mask audit)

## 1 · Mask audit
Chỉ quyết định cuối của dòng (`<tool_call>…</tool_call><|im_end|>`) mang loss: 37/1194 token (3.1%) ở dòng mẫu A-0002 bước 3. System prompt, schema tool, lời user, lượt assistant trước và mọi `<tool_response>` là context, không tính loss, vì tool result là lời của thế giới và tính loss lên nó dạy model tự bịa observation. Mode `everything` cho 100% token mang loss nên tín hiệu của quyết định thật bị loãng.

## 2 · Train
Config: [điền r, α, target modules, lr, epochs] · rows: [số] · thời gian: [số] phút.
[viết 1–2 câu: loss nói gì, và vì sao không dùng nó để kết luận]

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = [số])

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | [điền mode] | [số] | [số] |
| adapted | zero | [số] | [số] |
| regression: contract còn lại | base → adapted | [số] → [số] | |

Kết luận: [viết: train có thắng prompt mạnh nhất không, trên contract nào, đổi lại cái gì]

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
[viết: giới hạn của phép đo: số task, k, một seed, máy khác nhau …]
