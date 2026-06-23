# BÀI 4: Phân tích & Lựa chọn (Prompt học kiến thức kỹ thuật nâng cao)

## 1. Đáp án lựa chọn: **Phương án B**

## 2. Phân tích lý do Phương án B tối ưu nhất

Phương án B áp dụng đầy đủ 3 nguyên tắc học kỹ thuật nâng cao và cấu trúc 5 thành phần Prompt chuẩn:

### Đáp ứng 3 nguyên tắc học kỹ thuật nâng cao:

| Nguyên tắc | Phương án B thể hiện |
|---|---|
| **Level-based Explanation (Giải thích đa cấp độ)** | Yêu cầu giải thích 2 cấp: Cấp 1 cho người mới (dùng phép ẩn dụ thực tế: bộ lọc camera, trạm kiểm soát giao thông) và Cấp 2 cho Senior Developer (thuật ngữ chuyên sâu: Aspect, Pointcut, Advice) |
| **Comparative Analysis (Phân tích so sánh)** | Yêu cầu lập bảng so sánh AOP vs OOP về mục đích sử dụng và khả năng giải quyết Cross-cutting Concerns |
| **Practical Examples (Ví dụ thực tiễn)** | Yêu cầu code Java Spring Boot ngắn gọn dùng @Aspect + @Before/@After để ghi log thời gian thực thi, có chú thích tiếng Việt |

### Đáp ứng 5 thành phần Prompt chuẩn:

| Thành phần | Phương án B |
|---|---|
| **Role** | "System Architect giàu kinh nghiệm sư phạm" — vừa kỹ thuật vừa biết cách truyền đạt |
| **Context** | Học hiểu Spring AOP, khái niệm trừu tượng với nhiều thuật ngữ hàn lâm |
| **Task** | Giảng giải qua 3 phần rõ ràng, có đánh số |
| **Constraint** | Code "cực kỳ ngắn gọn", chú thích "chi tiết bằng tiếng Việt" |
| **Format** | Cấu trúc 3 phần: giải thích đa cấp → bảng so sánh → ví dụ code |

### Điểm mạnh cốt lõi:

- **Tiếp cận từ dễ đến khó:** Cấp độ 1 dùng ẩn dụ giúp nắm bản chất trước, cấp độ 2 đi sâu thuật ngữ — phù hợp quy trình học tự nhiên.
- **So sánh AOP vs OOP:** Giúp hiểu AOP trong mối quan hệ với kiến thức OOP đã biết — học cái mới dựa trên cái cũ (scaffolding).
- **Code có chú thích tiếng Việt:** Giảm rào cản ngôn ngữ, tập trung hiểu logic thay vì dịch thuật.

## 3. Phân tích loại trừ các phương án còn lại

### Phương án A — Loại

> "Giải thích Spring AOP là gì và viết cho tôi một ví dụ ghi log bằng Spring AOP."

**Nhược điểm:**

- **Thiếu Level-based Explanation:** Chỉ yêu cầu "giải thích" chung chung, không phân cấp độ. AI có thể trả lời quá hàn lâm (khó hiểu) hoặc quá đơn giản (không đủ sâu).
- **Thiếu Comparative Analysis:** Không yêu cầu so sánh AOP với OOP. Người học không thấy được tại sao AOP cần thiết và OOP không giải quyết được vấn đề Cross-cutting Concerns.
- **Không có vai trò (Role):** AI trả lời theo phong cách mặc định, không tối ưu cho mục đích dạy học.
- **"Viết cho tôi" thay vì "giải thích cách hoạt động":** Hướng tới nhận code thụ động thay vì chủ động hiểu bản chất.
- **Không ràng buộc độ dài hay ngôn ngữ chú thích:** AI có thể sinh code dài, phức tạp, chú thích tiếng Anh — khó tiếp cận.

### Phương án C — Loại

> "Hãy viết một class Aspect trong Spring Boot để ghi log khi chạy ứng dụng. Giải thích cách cấu hình trong file pom.xml."

**Nhược điểm:**

- **Hoàn toàn không có phần học khái niệm:** Bỏ qua giải thích AOP là gì, nhảy thẳng vào code. Người học copy-paste được nhưng không hiểu bản chất Aspect, Pointcut, Advice.
- **Thiếu cả 3 nguyên tắc:** Không có Level-based Explanation, không có Comparative Analysis, không có Practical Example có chú thích.
- **Sai trọng tâm — tập trung cấu hình pom.xml:** Cấu hình dependency trong pom.xml chỉ cần 1 dòng `spring-boot-starter-aop`, không đáng là trọng tâm học. Trong khi đó, bản chất Pointcut Expression, loại Advice (@Before, @After, @Around) mới là phần quan trọng.
- **Không có vai trò sư phạm:** AI trả lời như một code generator, không phải người dạy.

## 4. Mã nguồn Java Aspect ghi log (sinh từ Prompt Phương án B)

### Phần 1: Giải thích đa cấp độ

**Cấp độ 1 — Người mới bắt đầu (Ẩn dụ thực tế):**

Hãy tưởng tượng AOP như **trạm kiểm soát giao thông tự động** trên cao tốc. Mỗi xe (method) đi qua đều bị camera ghi lại biển số, thời gian vào/ra — mà tài xế không cần dừng lại hay làm gì cả. Trạm kiểm soát này hoạt động độc lập, "cắt ngang" mọi làn xe mà không ảnh hưởng đến hành trình của từng chiếc.

Tương tự, AOP cho phép bạn đặt một "trạm kiểm soát" (Aspect) tự động thực hiện công việc phụ (ghi log, kiểm tra bảo mật, đo hiệu năng) cho tất cả các method mà không cần sửa code bên trong từng method.

**Cấp độ 2 — Senior Developer (Thuật ngữ chuyên sâu):**

- **Aspect:** Class chứa logic cắt ngang (cross-cutting concern) — ví dụ class `LoggingAspect` chứa logic ghi log.
- **JoinPoint:** Điểm trong chương trình nơi Aspect có thể can thiệp — thường là khi một method được gọi.
- **Pointcut:** Biểu thức xác định *những JoinPoint nào* sẽ bị Aspect can thiệp — ví dụ "tất cả method trong package `service`".
- **Advice:** Hành động cụ thể mà Aspect thực hiện tại JoinPoint — gồm `@Before` (trước method), `@After` (sau method), `@Around` (bao quanh method).

### Phần 2: Bảng so sánh AOP vs OOP

```
| Tiêu chí                    | OOP (Hướng đối tượng)           | AOP (Hướng khía cạnh)              |
|-----------------------------|----------------------------------|--------------------------------------|
| Mục đích chính              | Mô hình hóa đối tượng thực tế,  | Tách riêng các mối quan tâm cắt     |
|                             | đóng gói dữ liệu + hành vi      | ngang (cross-cutting concerns)       |
| Đơn vị tổ chức              | Class, Object, Interface         | Aspect                              |
| Giải quyết vấn đề gì        | Business logic chính             | Logging, Security, Transaction,      |
|                             | (User, Order, Payment...)        | Caching, Error Handling...           |
| Cross-cutting Concerns       | Phải viết lặp lại trong mỗi     | Viết một lần trong Aspect, tự động  |
|                             | class → code trùng lặp (DRY)    | áp dụng cho tất cả class phù hợp   |
| Ví dụ                       | class OrderService có method     | LoggingAspect tự động ghi log cho   |
|                             | createOrder() chứa logic đặt    | TẤT CẢ method trong mọi Service    |
|                             | hàng + ghi log thủ công          | mà không cần sửa code Service       |
| Mối quan hệ                 | AOP bổ sung cho OOP, không       | AOP giải quyết vấn đề mà OOP       |
|                             | thay thế                         | không xử lý gọn gàng được           |
```

### Phần 3: Mã nguồn Java Spring Boot — Aspect ghi log thời gian thực thi

```java
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Pointcut;
import org.springframework.stereotype.Component;

import lombok.extern.slf4j.Slf4j;

@Slf4j        // Tự động tạo biến log (Lombok)
@Aspect       // Đánh dấu đây là class AOP
@Component    // Đăng ký vào Spring Container
public class LoggingAspect {

    // Pointcut: áp dụng cho TẤT CẢ method trong package "service"
    @Pointcut("execution(* com.example.project.service..*(..))")
    public void serviceLayer() {
        // Pointcut rỗng — chỉ đóng vai trò khai báo biểu thức
    }

    // Advice @Around: bao quanh method, đo thời gian thực thi
    @Around("serviceLayer()")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        // Lấy tên class và method đang được gọi
        String className = joinPoint.getTarget().getClass().getSimpleName();
        String methodName = joinPoint.getSignature().getName();

        // Ghi log TRƯỚC khi method chạy
        log.info("[AOP] ▶ Bắt đầu: {}.{}() — tham số: {}",
                className, methodName, joinPoint.getArgs());

        // Bắt đầu đo thời gian
        long startTime = System.currentTimeMillis();

        try {
            // Cho phép method gốc chạy
            Object result = joinPoint.proceed();

            // Tính thời gian thực thi
            long duration = System.currentTimeMillis() - startTime;

            // Ghi log SAU khi method chạy thành công
            log.info("[AOP] ✔ Hoàn thành: {}.{}() — thời gian: {}ms",
                    className, methodName, duration);

            return result;

        } catch (Throwable ex) {
            long duration = System.currentTimeMillis() - startTime;

            // Ghi log KHI method bị lỗi
            log.error("[AOP] ✘ Lỗi: {}.{}() — thời gian: {}ms — lỗi: {}",
                    className, methodName, duration, ex.getMessage());

            throw ex; // Ném lại exception để không che giấu lỗi
        }
    }
}
```

**Kết quả log khi gọi `OrderService.createOrder()`:**

```
[AOP] ▶ Bắt đầu: OrderService.createOrder() — tham số: [OrderDTO{...}]
[AOP] ✔ Hoàn thành: OrderService.createOrder() — thời gian: 45ms
```

**Dependency cần thêm trong pom.xml:**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

Chỉ cần 1 class `LoggingAspect` này, toàn bộ method trong tất cả Service đều được ghi log tự động mà không cần sửa bất kỳ dòng code nào trong các Service class.
