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

<!-- 3–5 câu: phần nào bị loại, vì sao tool result không được tính loss, điều gì xảy ra nếu dùng mode "everything". -->

Chỉ khối <tool_call>...</tool_call><|im_end|> cuối của lượt đó được tính loss: 37 trên 1194 token, khoảng 3.1%. System prompt, lời user, các lượt trước và đặc biệt là kết quả tool (tool_response) đều nằm trong phần xám nên không có loss. Kết quả tool là lời của môi trường chứ không phải quyết định của model, nếu tính loss lên đó thì model sẽ học cách tự bịa ra observation thay vì chỉ học cách gọi tool đúng. Kiểm tra "tool results supervised?" cho kết quả False, còn mode everything tính loss trên 1194/1194 token (gồm cả system prompt và tool result) nên sẽ dạy model chép lại luật và schema thay vì học quyết định. Prompt lúc suy luận cũng được kiểm tra là tiền tố của text lúc train (True), nên model được train đúng trên định dạng mà nó sẽ gặp khi chạy thật.

Chỉ khối <tool_call>...</tool_call><|im_end|> cuối của lượt đó được tính loss: 37 trên 1194 token, khoảng 3.1%. System prompt, lời user, các lượt trước và đặc biệt là kết quả tool (tool_response) đều nằm trong phần xám nên không có loss. Kết quả tool là lời của môi trường chứ không phải quyết định của model, nếu tính loss lên đó thì model sẽ học cách tự bịa ra observation thay vì chỉ học cách gọi tool đúng. Kiểm tra "tool results supervised?" cho kết quả False, còn mode everything tính loss trên 1194/1194 token (gồm cả system prompt và tool result) nên sẽ dạy model chép lại luật và schema thay vì học quyết định. Prompt lúc suy luận cũng được kiểm tra là tiền tố của text lúc train (True), nên model được train đúng trên định dạng mà nó sẽ gặp khi chạy thật.
