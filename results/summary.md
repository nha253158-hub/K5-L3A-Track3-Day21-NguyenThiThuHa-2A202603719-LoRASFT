# Tổng hợp kết quả (LogiX, Qwen3-0.6B, k=3, 60 dev task)

> Bảng và hai file JSON dưới đây được chép nguyên từ output của notebook Colab (T4). Runtime Colab bị thu hồi trước khi tải file về nên các file trial-level (`base-*.json`, `adapted-*.json`) và adapter không còn trên máy.

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.11 | 0.07 | 1.00 | 947 | 16631 | live |
| base-tool-few | tool | few | 0.30 | 0.27 | 1.00 | 1920 | 13283 | live |
| base-sql-few | sql | few | 0.28 | 0.17 | 0.68 | 471 | 1816 | live |
| adapted-tool-zero | tool | zero | 1.00 | 1.00 | 1.00 | 1056 | 3396 | live |
| adapted-sql-few | sql | few | 0.35 | 0.30 | 0.98 | 471 | 1468 | live |

Export (30 dev task): HF trước export 1.00; f16 1198.2 MB 0.9667; Q8_0 639.4 MB 0.9667; Q4_K_M 396.7 MB 0.9667.
