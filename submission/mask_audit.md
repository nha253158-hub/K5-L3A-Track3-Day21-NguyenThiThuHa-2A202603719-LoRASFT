# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Chỉ có quyết định cuối của dòng mang loss: khối `<tool_call>…</tool_call><|im_end|>` (37/1194 token, 3.1%). System prompt, schema tool, lời user, các lượt assistant trước và mọi `<tool_response>` đều là context (màu xám): model nhìn thấy nhưng không bị chấm. Tool result bị loại vì đó là lời của thế giới chứ không phải của model; nếu tính loss lên nó, model học cách tự bịa observation (ví dụ tự viết danh sách xe) thay vì dừng lại chờ tool trả về. Mode `everything` cho 100% token mang loss, tức phần lớn công sức học đổ vào việc chép lại system prompt và tool result, loãng tín hiệu của quyết định thật. Ở bảng kiểm tra, prompt lúc inference là prefix của text train (True), nhưng khi render cả trajectory thì chỉ 1/4 lượt có prefix đúng, vì template Qwen3 chỉ thêm khối `<think>` rỗng ở lượt assistant cuối; đó là lý do pipeline tách mỗi quyết định thành một dòng riêng thay vì train trên cả trajectory một lần.
