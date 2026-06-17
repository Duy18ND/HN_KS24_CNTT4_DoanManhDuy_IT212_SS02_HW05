# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm chứng Đầu ra - AI Verifier)

### 1. Bối cảnh và Ý đồ thiết kế quy trình 2 bước
**Ý đồ thiết kế:** Quy trình này áp dụng chiến lược **"Maker - Checker"** (Người tạo - Người kiểm duyệt) để khắc phục "thiên kiến xác nhận" của AI. 
- **Bước 1 (Maker):** Tập trung vào việc giải quyết bài toán nghiệp vụ nhanh nhất có thể. Tuy nhiên, code sinh ra lần đầu thường mang tư duy lối mòn, sử dụng các thư viện cũ (như `SimpleDateFormat`) hoặc xử lý chuỗi thủ công rất dễ sinh lỗi.
- **Bước 2 (Checker):** Ép AI đổi vai thành "Kỹ sư kiểm toán" khắt khe để soi xét mã nguồn dưới góc độ bảo mật, hiệu năng và các lỗi biên (Edge Cases). Việc ép AI tự hoài nghi chính nó giúp lòi ra các lỗi ẩn sâu như sai lệch múi giờ hệ thống máy chủ, hoặc lỗi đồng thời (concurrency), từ đó chốt lại giải pháp hoàn hảo bằng thư viện `java.time.LocalDate` hiện đại.

### 2. Nội dung Prompt sinh mã nguồn (Bước 1)
```text
Hãy đóng vai một Lập trình viên Java Backend. Viết một class `TicketValidator` chứa phương thức `isValidTicket(String ticketCode)` để kiểm tra mã vé xe khách "GreenBus".
Quy tắc:
1. Tiền tố bắt buộc: "BUS-"
2. Tiếp theo: 2 ký tự chữ in hoa đại diện tỉnh/thành.
3. Tiếp theo: Dấu "-" và 6 chữ số định dạng YYMMDD.
4. Ràng buộc: Ngày đi xe phải >= ngày hiện tại của hệ thống.

Yêu cầu: Code phải bắt được các trường hợp lỗi như null, chuỗi rỗng, hoặc định dạng ngày không hợp lệ. Trả về true nếu hợp lệ, false nếu sai.
```

### 3. Nội dung Prompt kiểm chứng độc lập (Bước 2)
```text
Bây giờ, hãy đổi vai thành một Kỹ sư Kiểm thử & Kiểm toán Bảo mật khắt khe. Hãy rà soát lại đoạn code `TicketValidator` vừa sinh ra và chỉ ra các lỗ hổng tiềm ẩn.
Gợi ý rà soát:
1. Cách phân tích ngày tháng hiện tại có an toàn với đa luồng (Thread-safe) không? Có chặn được tuyệt đối ngày vô lý như 31/02 không?
2. Việc lấy "ngày hiện tại" có bị ảnh hưởng bởi múi giờ (TimeZone) của máy chủ vật lý không?
3. Việc cắt chuỗi thủ công có nguy cơ gây lỗi Exception không?

Sau khi phân tích, hãy viết lại toàn bộ class tối ưu nhất. Bắt buộc dùng Regular Expression (Regex) để Validate cấu trúc chuỗi, và dùng thư viện `java.time.LocalDate` (kèm ResolverStyle.STRICT) của Java 8+ để xử lý ngày tháng và múi giờ triệt để.
```

### 4. Minh chứng thực tế (Bản ghi Hội thoại AI)

**[KẾT QUẢ BƯỚC 1 - MÃ NGUỒN SINH LẦN ĐẦU]**
```java
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;

public class TicketValidator {
    public static boolean isValidTicket(String ticketCode) {
        if (ticketCode == null || ticketCode.length() != 13) return false;
        if (!ticketCode.startsWith("BUS-")) return false;
        
        String provinceCode = ticketCode.substring(4, 6);
        if (!provinceCode.matches("[A-Z]{2}")) return false;
        if (ticketCode.charAt(6) != '-') return false;
        
        String dateStr = ticketCode.substring(7, 13);
        SimpleDateFormat sdf = new SimpleDateFormat("yyMMdd");
        sdf.setLenient(false);
        
        try {
            Date travelDate = sdf.parse(dateStr);
            Date today = new Date();
            today.setHours(0); today.setMinutes(0); today.setSeconds(0); // Deprecated API
            return !travelDate.before(today);
        } catch (ParseException e) {
            return false;
        }
    }
}
```

**[KẾT QUẢ BƯỚC 2 - AI TỰ KIỂM TOÁN VÀ CHỈ RA LỖI]**
```text
Dưới góc độ Kỹ sư Kiểm toán, đoạn code trên hoạt động được nhưng ẩn chứa rủi ro vận hành cực lớn:
1. **Thread-Safety:** `SimpleDateFormat` không an toàn trong môi trường đa luồng. Nếu deploy lên Web Server, nhiều người dùng gọi API cùng lúc sẽ gây crash hoặc parse sai ngày.
2. **TimeZone Bug:** `new Date()` lấy múi giờ mặc định của máy chủ. Nếu hệ thống deploy lên server AWS ở Mỹ (chậm hơn VN nửa ngày), logic "ngày quá khứ" sẽ bị tính sai, khiến vé hợp lệ của khách bị từ chối oan.
3. **API lỗi thời:** Dùng `setHours(0)` để reset thời gian đã bị Java đánh dấu `@Deprecated` và không nên dùng trong dự án thực tế.

Dưới đây là mã nguồn đã được tái cấu trúc, giải quyết triệt để các rủi ro trên:
```

**[MÃ NGUỒN TỐI ƯU CUỐI CÙNG]**
```java
import java.time.LocalDate;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.time.format.ResolverStyle;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class TicketValidator {
    
    // Dùng Regex gom toàn bộ rule về form: bắt đầu BUS-, 2 chữ hoa, -, 6 số
    private static final Pattern TICKET_PATTERN = Pattern.compile("^BUS-([A-Z]{2})-(\\d{6})$");
    
    // Dùng ResolverStyle.STRICT để chặn đứng các ngày ảo (ví dụ: 29/02 năm không nhuận)
    private static final DateTimeFormatter DATE_FORMATTER = DateTimeFormatter.ofPattern("uuMMdd")
                                                                             .withResolverStyle(ResolverStyle.STRICT);

    public static boolean isValidTicket(String ticketCode) {
        if (ticketCode == null || ticketCode.isBlank()) {
            return false;
        }

        Matcher matcher = TICKET_PATTERN.matcher(ticketCode);
        if (!matcher.matches()) {
            return false;
        }

        String datePart = matcher.group(2); // Lấy chuỗi YYMMDD từ Regex group

        try {
            LocalDate travelDate = LocalDate.parse(datePart, DATE_FORMATTER);
            
            // Ép cứng múi giờ Việt Nam để tránh lỗi sai lệch khi deploy lên Cloud quốc tế
            LocalDate today = LocalDate.now(ZoneId.of("Asia/Ho_Chi_Minh"));
            
            // Vé hợp lệ nếu ngày đi KHÔNG nằm trước ngày hôm nay
            return !travelDate.isBefore(today);
            
        } catch (DateTimeParseException e) {
            return false; // Bắt gọn mọi lỗi format hoặc ngày tháng vô lý
        }
    }
}
```
