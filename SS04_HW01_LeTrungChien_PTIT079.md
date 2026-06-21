# BÀI 1: Phân tích & Lựa chọn (Thực hành thiết kế prompt tối ưu hóa mã nguồn)

## Đáp án lựa chọn

**Phương án B**

## Phân tích tại sao phương án B tối ưu nhất

Phương án B là lựa chọn tốt nhất vì chứa đầy đủ 5 thành phần cốt lõi của một Prompt chất lượng cao: **Role, Goal, Context, Constraint, Format**.

### 1. Role (Vai trò)

> "Hãy đóng vai trò là một Java Senior Developer."

AI được định hướng rõ ràng về chuyên môn cần sử dụng khi giải quyết bài toán. Điều này giúp AI áp dụng các nguyên tắc Clean Code, Refactoring và Best Practices phù hợp với lập trình Java.

### 2. Goal (Mục tiêu)

> "Tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)."

Mục tiêu được mô tả rất cụ thể:

* Không chỉ yêu cầu "cải thiện code".
* Chỉ rõ kỹ thuật cần áp dụng là Guard Clauses.
* Chỉ rõ đối tượng cần refactor là DiscountService.

Điều này giúp AI hiểu chính xác kết quả mong muốn.

### 3. Context (Ngữ cảnh)

> "Logic rẽ nhánh lồng nhau phức tạp của class DiscountService."

Prompt cung cấp bối cảnh về vấn đề đang gặp phải:

* Nested if-else gây khó đọc.
* Mục tiêu là tăng khả năng bảo trì.
* Đây là một bài toán refactor chứ không phải viết mới.

### 4. Constraint (Ràng buộc)

> "Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu, không thay đổi kiểu dữ liệu đầu vào/đầu ra, sử dụng Java 11."

Đây là phần rất quan trọng.

AI được yêu cầu:

* Không thay đổi hành vi nghiệp vụ.
* Không thay đổi signature của hàm.
* Không sử dụng tính năng ngoài Java 11.

Nhờ đó giảm đáng kể nguy cơ phát sinh lỗi logic.

### 5. Format (Định dạng đầu ra)

> "Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."

AI biết chính xác cách trình bày kết quả:

* Có mã nguồn hoàn chỉnh.
* Có giải thích.
* Dễ kiểm tra và sử dụng.

### Kết luận

Prompt B vừa cụ thể vừa có ràng buộc kỹ thuật rõ ràng nên khả năng AI sinh đúng kết quả ngay lần đầu là cao nhất.

---

## Tại sao loại phương án A

### Prompt A

```text
Tái cấu trúc code Java trên để nó đẹp hơn.
```

### Nhược điểm

Thiếu gần như toàn bộ 5 thành phần:

* Không có Role.
* Không có mục tiêu refactor cụ thể.
* Không có ràng buộc giữ nguyên nghiệp vụ.
* Không có phiên bản Java.
* Không có định dạng đầu ra.

### Nguy cơ

Từ "đẹp hơn" rất mơ hồ.

AI có thể:

* Đổi hoàn toàn cấu trúc chương trình.
* Tự ý áp dụng Design Pattern không cần thiết.
* Thay đổi logic tính chiết khấu.
* Trả về giải thích thay vì mã nguồn.

Kết quả dễ sai lệch so với yêu cầu thực tế.

---

## Tại sao loại phương án C

### Prompt C

```text
Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể.
```

### Nhược điểm

Mặc dù có mục tiêu tương đối rõ ràng nhưng lại định hướng sai kỹ thuật.

Bài toán hiện tại là:

* Logic điều kiện.
* Refactor bằng Guard Clauses.

Trong khi đó:

* Java Stream API chủ yếu phục vụ xử lý Collection và luồng dữ liệu.
* Không phù hợp để thay thế các nhánh nghiệp vụ dạng if-else như trong ví dụ.

### Nguy cơ

AI có thể:

* Cố ép logic vào Stream API.
* Sinh mã nguồn khó đọc hơn.
* Làm giảm khả năng bảo trì.
* Phát sinh lỗi logic khi chuyển đổi điều kiện.

Ngoài ra Prompt C cũng thiếu:

* Vai trò (Role).
* Ràng buộc bảo toàn nghiệp vụ.
* Phiên bản Java.
* Định dạng đầu ra.

### Kết luận

Phương án C tuy chi tiết hơn A nhưng định hướng kỹ thuật chưa phù hợp với bài toán refactor điều kiện nghiệp vụ. Vì vậy không tối ưu bằng phương án B.
