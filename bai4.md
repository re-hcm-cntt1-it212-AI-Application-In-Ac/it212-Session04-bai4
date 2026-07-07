# BÀI 4: Phân tích & Lựa chọn

## Kỹ thuật Prompt lặp tối ưu hóa thuật toán

## 1. Đáp án lựa chọn

**Đáp án đúng: B**

---

## 2. Giải thích lý do lựa chọn phương án B

Phương án B là phản hồi tối ưu nhất trong kỹ thuật **Iterative Prompting** vì nó chỉ rõ vấn đề của mã nguồn ban đầu và đưa ra yêu cầu cải tiến cụ thể.

Mã nguồn ban đầu:

```java
public class Fibonacci {

    public static long fib(int n) {

        if (n <= 1) return n;

        return fib(n - 1) + fib(n - 2);

    }
}
```

Thuật toán trên sử dụng đệ quy cổ điển. Với mỗi giá trị `n`, hàm phải gọi lại `fib(n - 1)` và `fib(n - 2)`, dẫn đến nhiều phép tính bị lặp lại. Vì vậy, độ phức tạp thời gian là rất lớn, xấp xỉ **O(2^N)**.

Khi tính `fib(50)`, chương trình có thể bị treo hoặc chạy rất lâu do số lượng lời gọi đệ quy tăng quá nhanh.

Phương án B tốt nhất vì có các điểm mạnh sau:

* Chỉ rõ nguyên nhân code chạy chậm là do thuật toán đệ quy có độ phức tạp **O(2^N)**.
* Nêu rõ tình huống lỗi thực tế: gây treo hệ thống khi `n = 50`.
* Yêu cầu cụ thể dùng **Quy hoạch động (Dynamic Programming)**.
* Cho phép dùng **Tabulation** hoặc **Memoization**, đều là hướng tối ưu hợp lý.
* Đặt mục tiêu độ phức tạp thời gian về **O(N)**.
* Nêu rõ ràng buộc về độ phức tạp không gian là **O(1)** hoặc **O(N)**.
* Giữ nguyên kiểu trả về `long`, tránh làm thay đổi giao diện hàm.

Đây là prompt lặp tốt vì không chỉ nói “code chậm”, mà còn phản hồi dựa trên lỗi cụ thể và yêu cầu AI cải tiến đúng hướng.

---

## 3. Phân tích nhược điểm của các phương án còn lại

## Phương án A

> "Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

### Nhược điểm

Phương án A quá chung chung. Nó chỉ nói rằng code chạy chậm nhưng không chỉ rõ nguyên nhân chậm là do đệ quy lặp lại quá nhiều lần.

Phương án này thiếu các thông tin quan trọng như:

* Không nêu độ phức tạp hiện tại là **O(2^N)**.
* Không nêu trường hợp cụ thể `n = 50`.
* Không yêu cầu dùng Dynamic Programming.
* Không đặt mục tiêu độ phức tạp cần đạt là **O(N)**.
* Không yêu cầu giữ nguyên kiểu trả về `long`.

### Nguy cơ

AI có thể viết lại bằng một cách khác nhưng chưa chắc tối ưu đúng yêu cầu. Ví dụ, AI có thể chỉ chỉnh sửa nhỏ trong code đệ quy hoặc dùng thuật toán khác không phù hợp.

Vì vậy, phương án A chưa phải là một prompt lặp tối ưu.

---

## Phương án C

> "Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."

### Nhược điểm

Phương án C định hướng sai giải pháp. Vấn đề chính của thuật toán Fibonacci ban đầu không nằm ở việc thiếu xử lý song song, mà nằm ở thuật toán đệ quy có quá nhiều phép tính lặp lại.

Việc dùng Java Stream API hoặc parallel stream không giải quyết được bản chất của độ phức tạp **O(2^N)**.

Phương án này có các hạn chế:

* Không yêu cầu Dynamic Programming.
* Không yêu cầu giảm độ phức tạp xuống **O(N)**.
* Stream API không phù hợp để giải bài toán Fibonacci theo cách rõ ràng và dễ bảo trì.
* Xử lý song song có thể làm code phức tạp hơn.
* Có thể tốn thêm tài nguyên hệ thống mà vẫn không giải quyết đúng gốc rễ vấn đề.

### Nguy cơ

AI có thể tạo ra đoạn code dùng Stream API nhìn có vẻ hiện đại nhưng khó hiểu, khó bảo trì và vẫn không đảm bảo tối ưu thuật toán thật sự.

---

# Kết luận

**Đáp án đúng là: B.**

Phương án B là lựa chọn tối ưu nhất vì phản hồi rõ ràng theo kỹ thuật **Iterative Prompting**:

* Nêu chính xác lỗi hiệu năng của thuật toán ban đầu.
* Chỉ ra độ phức tạp hiện tại.
* Đưa ra hướng tối ưu cụ thể bằng Dynamic Programming.
* Yêu cầu độ phức tạp mong muốn là **O(N)**.
* Giữ nguyên ràng buộc kỹ thuật về kiểu trả về `long`.

Do đó, phương án B giúp AI hiểu rõ cần sửa gì, sửa theo hướng nào và kết quả tối ưu cần đạt ra sao.
