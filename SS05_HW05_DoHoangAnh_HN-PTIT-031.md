# BÀI TẬP 5: Sáng tạo

## Thiết kế Quy trình và Prompt cho Bộ Giới hạn Tần suất - Rate Limiter

---

## 1. Ý đồ thiết kế quy trình 3 bước

Bài toán Rate Limiting không nên yêu cầu AI viết mã ngay từ đầu. Quy trình được chia thành ba bước để giảm rủi ro chọn sai kiến trúc:

1. **Tư vấn thuật toán:** So sánh các thuật toán Rate Limiting trước khi chọn giải pháp.
2. **Phân tích hệ thống phân tán:** Xác định vì sao bộ đếm trong Local Memory sai khi hệ thống chạy nhiều máy chủ, sau đó chuyển sang Redis dùng chung.
3. **Sinh mã có kiểm soát:** Yêu cầu AI phân tích thiết kế theo từng bước trước khi sinh mã Spring Boot, đồng thời xử lý trường hợp Redis bị lỗi và ghi log đầy đủ.

Quy trình này giúp giải pháp cuối cùng vừa đúng quy tắc nghiệp vụ, vừa phù hợp môi trường Distributed System.

---

## 2. Prompt Bước 1 - Tư vấn và lựa chọn thuật toán

```text
Hãy đóng vai trò là System Architect kiêm Java Backend Engineer.

Bối cảnh:
Tôi xây dựng API Gateway cho ứng dụng tài chính SafePay. Mỗi API Key chỉ được gửi tối đa 100 request trong 1 phút. Nếu vượt giới hạn, API phải trả HTTP 429 Too Many Requests.

Nhiệm vụ:
Đề xuất ít nhất 2 thuật toán Rate Limiting phù hợp để triển khai bằng Java, bắt buộc có:
- Fixed Window Counter.
- Token Bucket.
Có thể đề xuất thêm Sliding Window nếu cần.

Yêu cầu:
1. Giải thích nguyên lý hoạt động của từng thuật toán.
2. Lập bảng so sánh về: độ chính xác, khả năng chống burst request, độ phức tạp triển khai, mức dùng bộ nhớ, khả năng chạy trên nhiều máy chủ và mức độ phù hợp với quy tắc 100 request/phút.
3. Chỉ rõ nhược điểm boundary burst của Fixed Window.
4. Đề xuất một thuật toán nên dùng cho phiên bản đầu tiên của SafePay và giải thích lý do lựa chọn.
5. Không viết code trước khi hoàn thành phân tích và bảng trade-offs.
```

---

## 3. Prompt Bước 2 - Phân tích kịch bản hệ thống phân tán

```text
Hãy đóng vai trò là Distributed Systems Architect.

Bối cảnh:
API Gateway SafePay chạy trên cụm 3 máy chủ. Mỗi API Key bị giới hạn 100 request trong 1 phút. Phiên bản hiện tại dùng biến đếm trong Local Memory của từng máy chủ.

What-if Scenario:
Nếu cùng một API Key gửi 90 request vào Server A, 90 request vào Server B và 90 request vào Server C trong cùng 1 phút thì từng server đều thấy chưa vượt 100 request, nhưng tổng thực tế là 270 request.

Yêu cầu:
1. Phân tích vì sao Local Memory làm sai quy tắc Rate Limiting trong Distributed System.
2. Đề xuất kiến trúc dùng Redis làm kho dữ liệu tập trung.
3. Mô tả key Redis phù hợp, TTL, thao tác tăng bộ đếm nguyên tử và cách tránh race condition.
4. Phân tích cách hoạt động khi nhiều request đồng thời đến từ 3 server.
5. Đề xuất chính sách khi Redis bị mất kết nối: fail-open, fail-closed hoặc local fallback; so sánh ngắn gọn và chọn phương án bảo vệ phù hợp cho API tài chính.
6. Trình bày bằng sơ đồ text và giải thích ngắn gọn, chưa cần viết mã Java hoàn chỉnh.
```

---

## 4. Prompt Bước 3 - Sinh mã nguồn theo quy trình suy luận có cấu trúc

```text
Hãy đóng vai trò là Senior Java Spring Boot Developer chuyên xây dựng API Gateway cho hệ thống tài chính.

Bối cảnh:
SafePay cần giới hạn mỗi API Key tối đa 100 request trong 60 giây trên nhiều server. Redis là kho dữ liệu dùng chung. Khi vượt giới hạn, hệ thống phải trả HTTP 429 Too Many Requests.

Yêu cầu kỹ thuật:
- Dùng Spring Boot, Spring Data Redis và Java 17.
- Dùng Fixed Window Counter triển khai bằng Redis Lua Script để thao tác INCR và EXPIRE là nguyên tử.
- Redis key theo dạng rate-limit:{apiKey}:{windowStart}.
- API Key lấy từ HTTP Header X-API-Key.
- Viết HandlerInterceptor để chặn request trước khi vào Controller.
- Nếu vượt 100 request, trả status 429 và JSON lỗi đơn giản.
- Dùng @Slf4j để log khi request bị chặn, Redis lỗi và fallback được kích hoạt.
- Không log trực tiếp toàn bộ API Key; chỉ log dạng che bớt thông tin.
- Nếu Redis đột ngột lỗi, dùng Local Fallback nghiêm ngặt hơn: tối đa 10 request/phút/API Key trên đúng instance hiện tại. Nếu Local Fallback cũng lỗi, trả HTTP 503 Service Unavailable để fail-closed bảo vệ ứng dụng.
- Dữ liệu fallback phải tự hết hạn, tránh tăng bộ nhớ vô hạn.
- Trả về mã Java hoàn chỉnh gồm: cấu hình Redis Script, RateLimiterService, LocalFallbackRateLimiter, HandlerInterceptor, WebConfig và Error Response.

Quy trình đầu ra:
1. Trước hết, trình bày ngắn gọn các bước thiết kế: xác định window, key Redis, thao tác nguyên tử, xử lý 429 và fallback.
2. Sau đó, cung cấp mã Java hoàn chỉnh trong các khối code markdown.
3. Cuối cùng, nêu độ phức tạp thời gian và giới hạn của Fixed Window.
Không dùng lời giải thích dài dòng ngoài các nội dung trên.
```

---

# 5. Minh chứng thực tế: Log chat Bước 1

## Người dùng

```text
Hãy đóng vai trò là System Architect kiêm Java Backend Engineer.

Bối cảnh:
Tôi xây dựng API Gateway cho ứng dụng tài chính SafePay. Mỗi API Key chỉ được gửi tối đa 100 request trong 1 phút. Nếu vượt giới hạn, API phải trả HTTP 429 Too Many Requests.

Nhiệm vụ:
Đề xuất ít nhất 2 thuật toán Rate Limiting phù hợp để triển khai bằng Java, bắt buộc có:
- Fixed Window Counter.
- Token Bucket.
Có thể đề xuất thêm Sliding Window nếu cần.

Yêu cầu:
1. Giải thích nguyên lý hoạt động của từng thuật toán.
2. Lập bảng so sánh về: độ chính xác, khả năng chống burst request, độ phức tạp triển khai, mức dùng bộ nhớ, khả năng chạy trên nhiều máy chủ và mức độ phù hợp với quy tắc 100 request/phút.
3. Chỉ rõ nhược điểm boundary burst của Fixed Window.
4. Đề xuất một thuật toán nên dùng cho phiên bản đầu tiên của SafePay và giải thích lý do lựa chọn.
5. Không viết code trước khi hoàn thành phân tích và bảng trade-offs.
```

## Trợ lý AI

### Phân tích thuật toán

**Fixed Window Counter**

Thời gian được chia thành các cửa sổ cố định, ví dụ từ `10:00:00` đến `10:00:59`. Mỗi API Key có một bộ đếm request trong cửa sổ đó. Khi request đến, hệ thống tăng bộ đếm. Nếu bộ đếm vượt 100 thì từ chối request bằng HTTP 429.

**Token Bucket**

Mỗi API Key có một “xô” chứa tối đa một số token nhất định, ví dụ 100 token. Mỗi request lấy đi 1 token. Token được nạp lại theo tốc độ cố định, ví dụ 100 token/phút. Khi xô hết token, request bị từ chối.

**Sliding Window Log**

Hệ thống lưu thời điểm của các request gần nhất của từng API Key và chỉ giữ lại các request trong 60 giây gần đây. Request mới được chấp nhận khi số timestamp đang lưu nhỏ hơn hoặc bằng 100.

### Bảng so sánh Trade-offs

| Tiêu chí                                  | Fixed Window Counter                       | Token Bucket                                     | Sliding Window Log                                    |
| ----------------------------------------- | ------------------------------------------ | ------------------------------------------------ | ----------------------------------------------------- |
| Nguyên lý                                 | Đếm request trong cửa sổ thời gian cố định | Token bị tiêu thụ và được nạp lại theo thời gian | Lưu timestamp của từng request trong 60 giây gần nhất |
| Độ chính xác với quy tắc 100 request/phút | Trung bình                                 | Cao với lưu lượng liên tục                       | Cao nhất                                              |
| Chống burst request                       | Thấp hơn                                   | Tốt, kiểm soát burst theo dung lượng bucket      | Rất tốt                                               |
| Độ phức tạp triển khai                    | Thấp                                       | Trung bình                                       | Cao                                                   |
| Dùng bộ nhớ                               | Thấp                                       | Thấp                                             | Cao hơn do lưu timestamp                              |
| Chạy Distributed System                   | Tốt khi dùng Redis                         | Tốt khi dùng Redis hoặc Lua Script               | Tốt nhưng Redis phải lưu sorted set                   |
| Phù hợp phiên bản đầu                     | Rất phù hợp                                | Phù hợp nếu cần kiểm soát burst chính xác        | Phù hợp yêu cầu nghiêm ngặt, lưu lượng cao            |

### Boundary Burst của Fixed Window

Fixed Window có thể bị burst ở ranh giới hai cửa sổ. Ví dụ:

- API Key gửi 100 request tại `10:00:59`.
- API Key tiếp tục gửi 100 request tại `10:01:00`.

Hệ thống vẫn chấp nhận 200 request chỉ trong khoảng 2 giây vì hai nhóm request nằm ở hai cửa sổ khác nhau. Đây là nhược điểm quan trọng nếu API cần chống burst nghiêm ngặt.

### Khuyến nghị

Đối với phiên bản đầu của SafePay, có thể chọn **Fixed Window Counter dùng Redis** vì:

- Quy tắc nghiệp vụ đang được mô tả đơn giản: tối đa 100 request trong 1 phút.
- Dễ triển khai, ít dùng bộ nhớ và dễ kiểm chứng.
- Redis cho phép dùng thao tác nguyên tử để áp dụng đúng trên nhiều server.
- Có thể nâng cấp sang Token Bucket hoặc Sliding Window khi cần kiểm soát burst chặt hơn.

---

# 6. Minh chứng thực tế: Log chat Bước 2

## Người dùng

```text
Hãy đóng vai trò là Distributed Systems Architect.

Bối cảnh:
API Gateway SafePay chạy trên cụm 3 máy chủ. Mỗi API Key bị giới hạn 100 request trong 1 phút. Phiên bản hiện tại dùng biến đếm trong Local Memory của từng máy chủ.

What-if Scenario:
Nếu cùng một API Key gửi 90 request vào Server A, 90 request vào Server B và 90 request vào Server C trong cùng 1 phút thì từng server đều thấy chưa vượt 100 request, nhưng tổng thực tế là 270 request.

Yêu cầu:
1. Phân tích vì sao Local Memory làm sai quy tắc Rate Limiting trong Distributed System.
2. Đề xuất kiến trúc dùng Redis làm kho dữ liệu tập trung.
3. Mô tả key Redis phù hợp, TTL, thao tác tăng bộ đếm nguyên tử và cách tránh race condition.
4. Phân tích cách hoạt động khi nhiều request đồng thời đến từ 3 server.
5. Đề xuất chính sách khi Redis bị mất kết nối: fail-open, fail-closed hoặc local fallback; so sánh ngắn gọn và chọn phương án bảo vệ phù hợp cho API tài chính.
6. Trình bày bằng sơ đồ text và giải thích ngắn gọn, chưa cần viết mã Java hoàn chỉnh.
```

## Trợ lý AI

### Vì sao Local Memory sai trong cụm nhiều máy chủ

Biến đếm trong Local Memory chỉ được nhìn thấy bởi đúng máy chủ đang giữ biến đó. Ba Server A, B và C không chia sẻ trạng thái với nhau. Vì vậy:

```text
Server A dem 90 request
Server B dem 90 request
Server C dem 90 request

Moi server deu cho rang API Key chua vuot 100 request.
Tong so request thuc te: 270 request trong 1 phut.
```

Quy tắc “mỗi API Key tối đa 100 request/phút” bị phá vỡ vì giới hạn đang áp dụng theo server thay vì áp dụng theo toàn hệ thống.

### Kiến trúc dùng Redis tập trung

```text
Client
  |
  v
Load Balancer
  |----------------------|----------------------|
  v                      v                      v
Gateway Server A      Gateway Server B      Gateway Server C
  \                      |                      /
   \                     |                     /
    +---------------- Redis Cluster ----------+
                       |
                       v
         rate-limit:{apiKey}:{windowStart}
```

Mọi server đều đọc và tăng cùng một Redis key. Ví dụ:

```text
rate-limit:ab***9f:202606221030
```

Trong đó:

- `ab***9f` là API Key đã che bớt để tránh ghi giá trị bí mật vào log.
- `202606221030` là cửa sổ phút hiện tại.
- Giá trị của key là số request đã nhận trong cửa sổ đó.

### TTL và thao tác nguyên tử

Khi request đầu tiên của một cửa sổ đến:

1. Redis tăng bộ đếm bằng `INCR`.
2. Nếu giá trị sau khi tăng là `1`, Redis đặt `EXPIRE 60`.
3. Nếu giá trị lớn hơn `100`, Gateway trả HTTP 429.

Cần dùng Lua Script hoặc một lệnh nguyên tử tương đương để `INCR` và `EXPIRE` không bị tách rời. Nếu thực hiện thành hai lệnh độc lập, ứng dụng có thể bị dừng sau `INCR` nhưng trước `EXPIRE`; key sẽ không hết hạn đúng thời điểm.

### Xử lý request đồng thời từ ba server

Redis xử lý từng Lua Script theo tính nguyên tử. Dù nhiều request đến đồng thời từ ba Gateway Server, mỗi lần chạy script sẽ nhận một giá trị bộ đếm riêng. Vì vậy, chỉ 100 request đầu tiên trong cửa sổ được chấp nhận, các request tiếp theo nhận HTTP 429.

### Chính sách khi Redis lỗi

| Chính sách     | Ưu điểm                                            | Rủi ro                                         |
| -------------- | -------------------------------------------------- | ---------------------------------------------- |
| Fail-open      | Duy trì tính sẵn sàng, request vẫn đi qua          | Có thể bị DDoS hoặc lạm dụng API khi Redis lỗi |
| Fail-closed    | Bảo vệ hệ thống mạnh nhất                          | API có thể từ chối cả request hợp lệ           |
| Local fallback | Giữ được một phần khả năng phục vụ và vẫn giảm tải | Không còn giới hạn chính xác giữa các server   |

Khuyến nghị cho SafePay:

- Khi Redis lỗi, dùng **Local Fallback nghiêm ngặt hơn**, ví dụ 10 request/phút/API Key cho mỗi server.
- Nếu Local Fallback lỗi hoặc không thể hoạt động, trả HTTP 503 để **fail-closed**.
- Local Fallback không bảo đảm giới hạn chính xác toàn cụm, nhưng giúp giảm tải tức thời và bảo vệ API trong thời gian Redis gặp sự cố.

---

# 7. Minh chứng thực tế: Log chat Bước 3

## Người dùng

```text
Hãy đóng vai trò là Senior Java Spring Boot Developer chuyên xây dựng API Gateway cho hệ thống tài chính.

Bối cảnh:
SafePay cần giới hạn mỗi API Key tối đa 100 request trong 60 giây trên nhiều server. Redis là kho dữ liệu dùng chung. Khi vượt giới hạn, hệ thống phải trả HTTP 429 Too Many Requests.

Yêu cầu kỹ thuật:
- Dùng Spring Boot, Spring Data Redis và Java 17.
- Dùng Fixed Window Counter triển khai bằng Redis Lua Script để thao tác INCR và EXPIRE là nguyên tử.
- Redis key theo dạng rate-limit:{apiKey}:{windowStart}.
- API Key lấy từ HTTP Header X-API-Key.
- Viết HandlerInterceptor để chặn request trước khi vào Controller.
- Nếu vượt 100 request, trả status 429 và JSON lỗi đơn giản.
- Dùng @Slf4j để log khi request bị chặn, Redis lỗi và fallback được kích hoạt.
- Không log trực tiếp toàn bộ API Key; chỉ log dạng che bớt thông tin.
- Nếu Redis đột ngột lỗi, dùng Local Fallback nghiêm ngặt hơn: tối đa 10 request/phút/API Key trên đúng instance hiện tại. Nếu Local Fallback cũng lỗi, trả HTTP 503 Service Unavailable để fail-closed bảo vệ ứng dụng.
- Dữ liệu fallback phải tự hết hạn, tránh tăng bộ nhớ vô hạn.
- Trả về mã Java hoàn chỉnh gồm: cấu hình Redis Script, RateLimiterService, LocalFallbackRateLimiter, HandlerInterceptor, WebConfig và Error Response.

Quy trình đầu ra:
1. Trước hết, trình bày ngắn gọn các bước thiết kế: xác định window, key Redis, thao tác nguyên tử, xử lý 429 và fallback.
2. Sau đó, cung cấp mã Java hoàn chỉnh trong các khối code markdown.
3. Cuối cùng, nêu độ phức tạp thời gian và giới hạn của Fixed Window.
Không dùng lời giải thích dài dòng ngoài các nội dung trên.
```

## Trợ lý AI

### Các bước thiết kế

1. Tính `windowStart` theo phút hiện tại để tạo key `rate-limit:{apiKey}:{windowStart}`.
2. Dùng Lua Script: tăng bộ đếm, nếu là request đầu tiên thì đặt TTL 60 giây, sau đó trả về số request hiện tại.
3. Nếu số request lớn hơn 100, Interceptor trả HTTP 429.
4. Nếu Redis lỗi, chuyển sang Local Fallback giới hạn 10 request/phút/API Key trên instance hiện tại.
5. Nếu Local Fallback cũng lỗi, trả HTTP 503 để fail-closed.
6. Che API Key trước khi ghi log.

### Maven dependency cần có

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>

<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
</dependency>
```

### RedisScriptConfig.java

```java
import java.util.Collections;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.core.script.DefaultRedisScript;

@Configuration
public class RedisScriptConfig {

    @Bean
    public DefaultRedisScript<Long> fixedWindowRateLimitScript() {
        DefaultRedisScript<Long> script = new DefaultRedisScript<Long>();

        script.setScriptText(
                "local current = redis.call('INCR', KEYS[1]) "
                + "if current == 1 then "
                + "  redis.call('EXPIRE', KEYS[1], ARGV[1]) "
                + "end "
                + "return current"
        );

        script.setResultType(Long.class);
        return script;
    }
}
```

### RateLimitDecision.java

```java
public record RateLimitDecision(
        boolean allowed,
        boolean redisAvailable,
        long currentCount
) {
    public static RateLimitDecision allowed(long currentCount) {
        return new RateLimitDecision(true, true, currentCount);
    }

    public static RateLimitDecision rejected(long currentCount) {
        return new RateLimitDecision(false, true, currentCount);
    }

    public static RateLimitDecision fallbackAllowed(long currentCount) {
        return new RateLimitDecision(true, false, currentCount);
    }

    public static RateLimitDecision fallbackRejected(long currentCount) {
        return new RateLimitDecision(false, false, currentCount);
    }
}
```

### LocalFallbackRateLimiter.java

```java
import java.time.Instant;
import java.util.concurrent.ConcurrentHashMap;

import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

@Component
public class LocalFallbackRateLimiter {

    private static final int FALLBACK_LIMIT = 10;
    private static final long WINDOW_SECONDS = 60L;

    private final ConcurrentHashMap<String, WindowCounter> counters =
            new ConcurrentHashMap<String, WindowCounter>();

    public synchronized boolean tryAcquire(String apiKey, long nowEpochSecond) {
        long windowStart = nowEpochSecond - (nowEpochSecond % WINDOW_SECONDS);
        String key = apiKey + ":" + windowStart;

        WindowCounter counter = counters.computeIfAbsent(
                key,
                ignored -> new WindowCounter(windowStart)
        );

        counter.increment();
        return counter.getCount() <= FALLBACK_LIMIT;
    }

    @Scheduled(fixedDelay = 60_000L)
    public void removeExpiredCounters() {
        long now = Instant.now().getEpochSecond();

        counters.entrySet().removeIf(entry ->
                entry.getValue().getWindowStart() + WINDOW_SECONDS < now
        );
    }

    private static class WindowCounter {
        private final long windowStart;
        private int count;

        private WindowCounter(long windowStart) {
            this.windowStart = windowStart;
            this.count = 0;
        }

        private void increment() {
            count++;
        }

        private int getCount() {
            return count;
        }

        private long getWindowStart() {
            return windowStart;
        }
    }
}
```

### RateLimiterService.java

```java
import java.time.Instant;
import java.util.Collections;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.dao.DataAccessException;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
@Slf4j
public class RateLimiterService {

    private static final int REQUEST_LIMIT = 100;
    private static final long WINDOW_SECONDS = 60L;

    private final StringRedisTemplate stringRedisTemplate;
    private final DefaultRedisScript<Long> fixedWindowRateLimitScript;
    private final LocalFallbackRateLimiter localFallbackRateLimiter;

    public RateLimitDecision checkLimit(String apiKey) {
        long now = Instant.now().getEpochSecond();
        long windowStart = now - (now % WINDOW_SECONDS);

        String redisKey = "rate-limit:{" + apiKey + "}:" + windowStart;

        try {
            Long currentCount = stringRedisTemplate.execute(
                    fixedWindowRateLimitScript,
                    Collections.singletonList(redisKey),
                    String.valueOf(WINDOW_SECONDS)
            );

            long count = currentCount == null ? 0L : currentCount;

            if (count > REQUEST_LIMIT) {
                log.warn(
                        "Rate limit exceeded. apiKey={}, count={}",
                        maskApiKey(apiKey),
                        count
                );
                return RateLimitDecision.rejected(count);
            }

            return RateLimitDecision.allowed(count);
        } catch (DataAccessException exception) {
            log.error(
                    "Redis rate limiter unavailable. Activating local fallback. apiKey={}",
                    maskApiKey(apiKey),
                    exception
            );

            try {
                boolean allowed = localFallbackRateLimiter.tryAcquire(apiKey, now);

                if (allowed) {
                    log.warn(
                            "Local fallback accepted request. apiKey={}",
                            maskApiKey(apiKey)
                    );
                    return RateLimitDecision.fallbackAllowed(0L);
                }

                log.warn(
                        "Local fallback rejected request. apiKey={}",
                        maskApiKey(apiKey)
                );
                return RateLimitDecision.fallbackRejected(0L);
            } catch (RuntimeException fallbackException) {
                log.error(
                        "Local fallback failed. Fail-closed for apiKey={}",
                        maskApiKey(apiKey),
                        fallbackException
                );
                throw new RateLimiterUnavailableException();
            }
        }
    }

    private String maskApiKey(String apiKey) {
        if (apiKey == null || apiKey.length() < 6) {
            return "***";
        }

        return apiKey.substring(0, 3)
                + "***"
                + apiKey.substring(apiKey.length() - 3);
    }
}
```

### RateLimiterUnavailableException.java

```java
public class RateLimiterUnavailableException extends RuntimeException {

    public RateLimiterUnavailableException() {
        super("Rate limiter is temporarily unavailable.");
    }
}
```

### ApiErrorResponse.java

```java
import java.time.Instant;

public record ApiErrorResponse(
        int status,
        String message,
        Instant timestamp
) {
}
```

### RateLimitInterceptor.java

```java
import java.io.IOException;
import java.time.Instant;

import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

@Component
@RequiredArgsConstructor
@Slf4j
public class RateLimitInterceptor implements HandlerInterceptor {

    private final RateLimiterService rateLimiterService;
    private final ObjectMapper objectMapper;

    @Override
    public boolean preHandle(
            HttpServletRequest request,
            HttpServletResponse response,
            Object handler
    ) throws IOException {
        String apiKey = request.getHeader("X-API-Key");

        if (apiKey == null || apiKey.trim().isEmpty()) {
            writeError(
                    response,
                    HttpStatus.UNAUTHORIZED,
                    "Missing X-API-Key header."
            );
            return false;
        }

        try {
            RateLimitDecision decision = rateLimiterService.checkLimit(apiKey);

            if (!decision.allowed()) {
                writeError(
                        response,
                        HttpStatus.TOO_MANY_REQUESTS,
                        "Too many requests. Please try again later."
                );
                return false;
            }

            return true;
        } catch (RateLimiterUnavailableException exception) {
            log.error("Rate limiter unavailable. Request denied.");
            writeError(
                    response,
                    HttpStatus.SERVICE_UNAVAILABLE,
                    "Rate limiter temporarily unavailable."
            );
            return false;
        }
    }

    private void writeError(
            HttpServletResponse response,
            HttpStatus status,
            String message
    ) throws IOException {
        response.setStatus(status.value());
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);

        ApiErrorResponse errorResponse = new ApiErrorResponse(
                status.value(),
                message,
                Instant.now()
        );

        objectMapper.writeValue(response.getWriter(), errorResponse);
    }
}
```

### WebConfig.java

```java
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.annotation.EnableScheduling;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
@EnableScheduling
@RequiredArgsConstructor
public class WebConfig implements WebMvcConfigurer {

    private final RateLimitInterceptor rateLimitInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(rateLimitInterceptor)
                .addPathPatterns("/api/**")
                .excludePathPatterns("/actuator/health");
    }
}
```

### Độ phức tạp và giới hạn

- Mỗi request thực hiện tăng bộ đếm Redis: thời gian trung bình `O(1)`.
- Local Fallback cũng kiểm tra bộ đếm trung bình `O(1)`.
- Fixed Window đơn giản và hiệu quả, nhưng vẫn có nhược điểm **boundary burst**: request có thể dồn ở cuối cửa sổ cũ và đầu cửa sổ mới.
- Khi SafePay cần kiểm soát burst chặt hơn, có thể chuyển sang Token Bucket hoặc Sliding Window trên Redis.

---

## 8. Kết luận

Ba lượt Prompt đã tạo thành một quy trình hoàn chỉnh:

- Lượt 1 chọn thuật toán thông qua Multiple Options và Trade-offs.
- Lượt 2 kiểm tra giả định Distributed System, loại bỏ sai lệch của Local Memory bằng Redis tập trung.
- Lượt 3 dùng Prompt suy luận có cấu trúc để sinh mã Spring Boot, xử lý HTTP 429, log bảo mật và fallback khi Redis lỗi.

Giải pháp cuối cùng đáp ứng quy tắc 100 request/phút/API Key, hoạt động đúng trên nhiều server và có cơ chế bảo vệ ứng dụng khi Redis gặp sự cố.
