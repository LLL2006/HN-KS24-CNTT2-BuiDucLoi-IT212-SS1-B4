# BÀI 4: Phân tích & Lựa chọn (Tối ưu hóa hiệu năng)

## Đáp án lựa chọn: **Prompt 2**

### Phân tích

Prompt 2 mang lại kết quả tối ưu và chính xác hơn vì đã xác định rõ mục tiêu ("chuyển sang Java Stream API"), yêu cầu cụ thể về kết quả mong muốn ("code ngắn gọn và dễ bảo trì hơn") và yêu cầu AI giải thích lý do tối ưu. Đây là cách thiết kế prompt có mục tiêu và ràng buộc rõ ràng theo Lesson 2, giúp AI tạo ra kết quả đúng với nhu cầu của người dùng.

Prompt 1 chưa tốt vì yêu cầu quá chung chung và mơ hồ. Cụm từ "chạy nhanh hơn" không chỉ rõ hướng tối ưu nào (hiệu năng, khả năng đọc hiểu hay bảo trì), do đó AI có thể đưa ra nhiều phương án khác nhau và không đúng với mục tiêu thực sự của bài toán.

Ví dụ kết quả tối ưu bằng Stream API:

```java
import java.util.List;

public class NumberFinder {

    public static boolean hasLargeNumber(List<Integer> numbers) {
        return numbers.stream()
                      .anyMatch(number -> number > 100);
    }
}
```

Đoạn code trên ngắn gọn hơn, dễ đọc và dễ bảo trì trong khi vẫn giữ nguyên chức năng kiểm tra xem danh sách có chứa số lớn hơn 100 hay không.
