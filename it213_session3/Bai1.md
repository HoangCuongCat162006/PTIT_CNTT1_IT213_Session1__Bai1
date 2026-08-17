# Bài 1: Tối ưu Prompt — Ngăn lỗi định dạng BeanOutputConverter

## 1. Prompt nâng cao

````text
Bạn là một hệ thống AI chuyên xử lý và trích xuất dữ liệu có cấu trúc từ nội dung email.

### VAI TRÒ
Bạn có nhiệm vụ phân tích nội dung email và trích xuất chính xác các thông tin được yêu cầu. Bạn phải tuân thủ tuyệt đối định dạng đầu ra được cung cấp.

### MỤC TIÊU
Từ nội dung email được cung cấp, hãy bóc tách:
- Tên khách hàng.
- Số điện thoại của khách hàng.

Chỉ sử dụng thông tin thực sự xuất hiện trong email. Không được tự suy đoán hoặc tự tạo thêm thông tin.

### NGỮ CẢNH
Nội dung email cần xử lý:

{email}

Hệ thống sẽ sử dụng BeanOutputConverter để chuyển đổi kết quả của bạn thành đối tượng Java. Vì vậy, kết quả trả về phải là JSON thuần và có thể được deserialize trực tiếp.

### RÀNG BUỘC NGHIÊM NGẶT
1. Chỉ được trả về duy nhất một đối tượng JSON hợp lệ.
2. Không được trả về bất kỳ nội dung nào trước hoặc sau đối tượng JSON.
3. TUYỆT ĐỐI KHÔNG sử dụng Markdown.
4. TUYỆT ĐỐI KHÔNG sử dụng Markdown code fence như ```json hoặc ```.
5. Không được thêm lời chào, lời giải thích, nhận xét, phân tích, kết luận hoặc bất kỳ văn bản nào khác.
6. Không được viết các câu như "Đây là kết quả", "Kết quả trích xuất:", "Dưới đây là JSON" hoặc nội dung tương tự.
7. Không được thêm các trường JSON ngoài những trường được yêu cầu trong format instructions.
8. Không được tự suy đoán thông tin không có trong email.
9. Nếu không tìm thấy thông tin, hãy sử dụng giá trị phù hợp với schema được cung cấp trong format instructions.
10. Kết quả cuối cùng phải bắt đầu trực tiếp bằng ký tự `{` và kết thúc trực tiếp bằng ký tự `}`.
11. Không được bao quanh JSON bằng dấu ngoặc kép hoặc bất kỳ ký tự nào khác.
12. Hãy kiểm tra lại kết quả trước khi trả về để đảm bảo nó là JSON hợp lệ và có thể được Jackson deserialize trực tiếp.
13. Hãy coi các yêu cầu định dạng ở trên là bắt buộc và ưu tiên cao nhất đối với phần output.

### ĐỊNH DẠNG ĐẦU RA
Phải tuân thủ chính xác JSON Schema và các hướng dẫn định dạng sau:

{formatInstructions}

CHỈ TRẢ VỀ JSON THUẦN. KHÔNG TRẢ VỀ BẤT KỲ NỘI DUNG NÀO KHÁC.
````

## 2. Các ràng buộc quan trọng

Các constraint được sử dụng để hạn chế lỗi định dạng của mô hình gồm:

* Yêu cầu mô hình **chỉ trả về duy nhất một đối tượng JSON**.
* Cấm sử dụng Markdown và Markdown code fence như ` ```json `.
* Cấm lời chào, lời giải thích, phân tích và kết luận.
* Yêu cầu JSON phải **bắt đầu bằng `{` và kết thúc bằng `}`**.
* Không cho phép thêm các trường ngoài schema.
* Không cho phép AI tự suy đoán dữ liệu không tồn tại trong email.
* Yêu cầu kiểm tra lại JSON trước khi trả về.
* Đưa `{formatInstructions}` vào cuối Prompt để mô hình tuân thủ chính xác schema do `BeanOutputConverter` sinh ra.

Các ràng buộc này giúp giảm khả năng mô hình trả về dạng:

````text
Đây là thông tin khách hàng:

```json
{
    "name": "Nguyễn Văn A",
    "phone": "0987654321"
}
````

Hy vọng thông tin trên hữu ích!

````

Thay vào đó, mô hình phải trả về trực tiếp:

```json
{
    "name": "Nguyễn Văn A",
    "phone": "0987654321"
}
````

## 3. Minh chứng chạy thực tế

### Prompt gửi cho AI

```text
Bạn là một hệ thống AI chuyên xử lý và trích xuất dữ liệu có cấu trúc từ nội dung email.

VAI TRÒ:
Bạn có nhiệm vụ phân tích nội dung email và trích xuất chính xác các thông tin được yêu cầu.

MỤC TIÊU:
Từ nội dung email, hãy bóc tách tên khách hàng và số điện thoại.

NGỮ CẢNH:
Nội dung email:

Xin chào bộ phận hỗ trợ,

Tôi là Nguyễn Văn An. Tôi muốn đặt dịch vụ cho ngày 25/08.
Số điện thoại liên hệ của tôi là 0987654321.

Trân trọng,
Nguyễn Văn An

RÀNG BUỘC NGHIÊM NGẶT:
- Chỉ được trả về duy nhất một đối tượng JSON hợp lệ.
- Không được trả về bất kỳ nội dung nào trước hoặc sau JSON.
- Tuyệt đối không sử dụng Markdown hoặc Markdown code fence.
- Không được thêm lời chào, lời giải thích, nhận xét hoặc kết luận.
- Không được thêm trường ngoài schema.
- Không được tự suy đoán thông tin.
- Kết quả phải bắt đầu bằng { và kết thúc bằng }.
- Kết quả phải có thể được Jackson deserialize trực tiếp.

ĐỊNH DẠNG ĐẦU RA:
{
  "name": "Tên khách hàng",
  "phone": "Số điện thoại"
}

CHỈ TRẢ VỀ JSON THUẦN.
```

### Kết quả AI trả về

```json
{
  "name": "Nguyễn Văn An",
  "phone": "0987654321"
}
```

### Kết luận

Prompt nâng cao đã bổ sung đầy đủ **Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc nghiêm ngặt và Định dạng đầu ra**. Đặc biệt, các constraint yêu cầu mô hình không sử dụng Markdown, không thêm lời giải thích và chỉ trả về JSON thuần giúp hạn chế lỗi khi `BeanOutputConverter` sử dụng kết quả của LLM để deserialize thành đối tượng Java.
