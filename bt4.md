# BÀI 4: Phân tích & Lựa chọn Prompt học kiến thức kỹ thuật nâng cao

## 1. Đáp án lựa chọn: **Phương án B**

Phương án **B** là prompt tốt nhất vì nó không chỉ yêu cầu AI viết code, mà còn giúp người học **hiểu bản chất Spring AOP**, so sánh với kiến thức đã biết và áp dụng vào ví dụ thực tế.

---

## 2. Vì sao phương án B tối ưu nhất?

### a. Đáp ứng kỹ thuật Level-based Explanation

Phương án B yêu cầu AI giải thích Spring AOP theo **2 cấp độ**:

* Cấp độ người mới bắt đầu: dùng ví dụ đời sống như bộ lọc camera hoặc trạm kiểm soát giao thông.
* Cấp độ Senior Developer: dùng thuật ngữ chuyên sâu như `Aspect`, `Pointcut`, `Advice`, `JoinPoint`.

Cách này giúp người học đi từ dễ đến khó, tránh bị “ngợp” bởi thuật ngữ hàn lâm.

Spring AOP thực tế dùng để tách các xử lý cắt ngang như logging, transaction, security ra khỏi logic nghiệp vụ chính. Spring hỗ trợ cách viết aspect bằng `@AspectJ`, dùng pointcut để xác định vị trí cần can thiệp và advice để chạy logic trước, sau hoặc xung quanh method được match.

---

### b. Đáp ứng kỹ thuật Comparative Analysis

Phương án B yêu cầu lập bảng so sánh giữa **AOP** và **OOP**.

Điều này rất quan trọng vì người học Java thường đã quen với OOP. Khi so sánh, người học sẽ hiểu:

| Tiêu chí          | OOP                                  | AOP                                   |
| ----------------- | ------------------------------------ | ------------------------------------- |
| Trọng tâm         | Chia chương trình thành class/object | Tách các xử lý cắt ngang              |
| Phù hợp xử lý     | Logic nghiệp vụ chính                | Logging, security, transaction, audit |
| Vấn đề giải quyết | Tổ chức dữ liệu và hành vi           | Tránh lặp code ở nhiều class          |
| Ví dụ             | `UserService`, `OrderService`        | `LoggingAspect`, `SecurityAspect`     |

Ý nghĩa: AOP không thay thế OOP, mà bổ sung cho OOP để xử lý các phần bị lặp lại ở nhiều nơi.

---

### c. Đáp ứng kỹ thuật Practical Examples

Phương án B yêu cầu ví dụ Java Spring Boot ngắn gọn, dùng `@Aspect`, `@Before`, `@After`.

Đây là điểm mạnh vì sau khi hiểu lý thuyết, người học có thể thấy ngay cách áp dụng vào dự án thật. Spring AOP chủ yếu áp dụng trên các method execution của Spring bean, vì vậy ví dụ ghi log cho các method trong tầng Service là phù hợp.

---

### d. Có đầy đủ cấu trúc prompt học kỹ thuật nâng cao

| Thành phần | Biểu hiện trong phương án B                   | Ý nghĩa                        |
| ---------- | --------------------------------------------- | ------------------------------ |
| Vai trò    | System Architect giàu kinh nghiệm sư phạm     | Giúp AI giải thích có hệ thống |
| Mục tiêu   | Học hiểu Spring AOP                           | Không chỉ sinh code            |
| Bối cảnh   | Ghi log tự động cho Service trong Spring Boot | Gắn với vấn đề thực tế         |
| Ràng buộc  | Giải thích đa cấp độ, so sánh, ví dụ code     | Kiểm soát chất lượng đầu ra    |
| Định dạng  | 3 phần rõ ràng                                | Dễ học, dễ nộp bài             |

---

## 3. Lý do loại trừ các phương án còn lại

## Phương án A

> "Giải thích Spring AOP là gì và viết cho tôi một ví dụ ghi log bằng Spring AOP."

Phương án A có ưu điểm là ngắn gọn, dễ hiểu. Tuy nhiên, nó còn quá chung chung.

Nhược điểm:

* Không yêu cầu giải thích theo cấp độ.
* Không yêu cầu so sánh AOP với OOP.
* Không chỉ rõ cần giải thích các thuật ngữ như `Aspect`, `Pointcut`, `Advice`.
* Không yêu cầu chú thích code bằng tiếng Việt.
* AI có thể trả lời rất ngắn, làm người học chỉ biết “copy code” mà chưa hiểu bản chất.

=> Phương án A phù hợp để hỏi nhanh, nhưng chưa tối ưu cho việc học kiến thức kỹ thuật nâng cao.

---

## Phương án C

> "Hãy viết một class Aspect trong Spring Boot để ghi log khi chạy ứng dụng. Giải thích cách cấu hình trong file pom.xml."

Phương án C tập trung nhiều vào code và cấu hình, nhưng thiếu phần học hiểu khái niệm.

Nhược điểm:

* Đi thẳng vào triển khai, chưa giải thích bản chất AOP.
* Không có so sánh với OOP.
* Không có giải thích đa cấp độ.
* Không làm rõ các thuật ngữ quan trọng.
* Người học dễ hiểu máy móc rằng AOP chỉ là một class dùng để log.

=> Phương án C phù hợp khi đã hiểu AOP và chỉ cần code mẫu, nhưng không phù hợp với người mới học khái niệm trừu tượng.

---

## 4. Mã nguồn Java ví dụ Aspect ghi log

```java
package com.example.demo.aspect;

import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.AfterReturning;
import org.aspectj.lang.annotation.AfterThrowing;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.stereotype.Component;

@Slf4j
@Aspect
@Component
public class LoggingAspect {

    private final ThreadLocal<Long> startTime = new ThreadLocal<>();

    /*
     * Pointcut:
     * Áp dụng cho tất cả các method nằm trong package service
     * Ví dụ: com.example.demo.service.UserService
     *        com.example.demo.service.OrderService
     */
    @Before("execution(* com.example.demo.service..*(..))")
    public void logBeforeServiceMethod(JoinPoint joinPoint) {
        startTime.set(System.currentTimeMillis());

        log.info("Bắt đầu gọi method: {}.{}()",
                joinPoint.getSignature().getDeclaringTypeName(),
                joinPoint.getSignature().getName());
    }

    /*
     * Advice này chạy sau khi method trong Service thực thi thành công.
     */
    @AfterReturning("execution(* com.example.demo.service..*(..))")
    public void logAfterServiceMethodSuccess(JoinPoint joinPoint) {
        long duration = System.currentTimeMillis() - startTime.get();

        log.info("Method {}.{}() thực thi thành công trong {} ms",
                joinPoint.getSignature().getDeclaringTypeName(),
                joinPoint.getSignature().getName(),
                duration);

        startTime.remove();
    }

    /*
     * Advice này chạy khi method trong Service bị lỗi.
     */
    @AfterThrowing(
            pointcut = "execution(* com.example.demo.service..*(..))",
            throwing = "exception"
    )
    public void logAfterServiceMethodError(JoinPoint joinPoint, Exception exception) {
        long duration = System.currentTimeMillis() - startTime.get();

        log.error("Method {}.{}() bị lỗi sau {} ms. Lỗi: {}",
                joinPoint.getSignature().getDeclaringTypeName(),
                joinPoint.getSignature().getName(),
                duration,
                exception.getMessage());

        startTime.remove();
    }
}
```

## 5. Dependency Maven cần có

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>

<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
</dependency>
```

## 6. Kết luận

Phương án **B** là prompt tối ưu nhất vì đáp ứng đầy đủ 3 nguyên tắc học kỹ thuật nâng cao:

* **Level-based Explanation**: giải thích từ dễ đến chuyên sâu.
* **Comparative Analysis**: so sánh AOP với OOP để hiểu đúng vai trò.
* **Practical Examples**: có ví dụ Spring Boot áp dụng vào ghi log thực tế.

Vì vậy, phương án B giúp người học không chỉ biết viết một class Aspect, mà còn hiểu được vì sao cần Spring AOP và khi nào nên dùng nó trong dự án thực tế.
