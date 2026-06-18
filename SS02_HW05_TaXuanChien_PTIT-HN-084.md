BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm chứng Đầu ra - AI Verifier)
1. Bối cảnh và ý đồ thiết kế

Dự án GreenBus yêu cầu kiểm tra tính hợp lệ của mã vé xe khách theo nhiều quy tắc nghiệp vụ và điều kiện biên. Để giảm nguy cơ AI sinh ra mã nguồn có lỗi logic, tôi thiết kế quy trình 2 bước gồm: (1) AI sinh mã nguồn theo yêu cầu nghiệp vụ, (2) một AI khác đóng vai trò kiểm toán độc lập để rà soát và phản biện mã nguồn. Cách làm này giúp tăng độ tin cậy, phát hiện lỗi tiềm ẩn và nâng cao chất lượng phần mềm trước khi đưa vào sử dụng.

2. Prompt sinh mã nguồn (Bước 1)
Hãy viết lớp Java tên TicketValidator để kiểm tra tính hợp lệ của mã vé GreenBus.

Quy tắc:
- Mã vé phải có định dạng: BUS-XX-YYMMDD
- "BUS-" là tiền tố bắt buộc.
- XX là mã tỉnh/thành gồm đúng 2 chữ cái in hoa.
- YYMMDD là ngày đi xe.
- Ngày phải là ngày hợp lệ theo lịch thực tế.
- Ngày đi xe không được nằm trong quá khứ so với ngày hiện tại.

Yêu cầu:
- Xử lý các trường hợp ticketCode null hoặc chuỗi rỗng.
- Không cho phép ngày không hợp lệ như 321332.
- Trả về true nếu hợp lệ, false nếu không hợp lệ.
- Sử dụng Java hiện đại, ưu tiên thư viện java.time.
- Viết mã nguồn rõ ràng và dễ bảo trì.
3. Prompt kiểm chứng độc lập (Bước 2)
Bạn đang đóng vai trò Kỹ sư kiểm thử và Kiểm toán phần mềm độc lập.

Hãy phân tích đoạn mã TicketValidator dưới đây và tìm mọi lỗi tiềm ẩn liên quan đến:

1. NullPointerException.
2. Sai sót khi cắt chuỗi.
3. Kiểm tra định dạng mã vé.
4. Kiểm tra ngày tháng không hợp lệ.
5. Chuyển giao năm mới.
6. Múi giờ hệ thống.
7. Sai lệch khi so sánh ngày hiện tại.
8. Các trường hợp biên mà người dùng có thể nhập.

Không chỉ mô tả lỗi, hãy đề xuất cách sửa cụ thể và giải thích lý do kỹ thuật.
4. Minh chứng thực tế
Bước 1 - AI sinh mã nguồn lần đầu
Prompt
Hãy viết lớp Java tên TicketValidator để kiểm tra tính hợp lệ của mã vé GreenBus...
AI Response
public class TicketValidator {

    public static boolean isValid(String ticketCode) {

        if (ticketCode == null || ticketCode.isEmpty()) {
            return false;
        }

        if (!ticketCode.matches("BUS-[A-Z]{2}-\\d{6}")) {
            return false;
        }

        String datePart = ticketCode.substring(7);

        return true;
    }
}
Bước 2 - AI Auditing phát hiện lỗi
Prompt
Bạn là Kỹ sư kiểm thử độc lập. Hãy rà soát đoạn mã TicketValidator sau...
AI Response
Các vấn đề phát hiện được:

1. Chỉ kiểm tra định dạng bằng regex nhưng chưa xác thực ngày thực tế.
   Ví dụ: BUS-HN-321332 vẫn được chấp nhận.

2. Chưa kiểm tra ngày đi xe có nằm trong quá khứ hay không.

3. Sử dụng substring(7) mà không xử lý đầy đủ các trường hợp lỗi định dạng.

4. Chưa sử dụng java.time.LocalDate để xử lý ngày tháng đáng tin cậy.

5. Chưa xem xét ảnh hưởng của múi giờ hệ thống khi xác định ngày hiện tại.
Mã nguồn cuối cùng sau khi sửa
import java.time.LocalDate;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.time.format.ResolverStyle;
import java.time.format.DateTimeParseException;

public class TicketValidator {

    private static final String PATTERN =
            "^BUS-[A-Z]{2}-\\d{6}$";

    private static final DateTimeFormatter DATE_FORMATTER =
            DateTimeFormatter.ofPattern("uuMMdd")
                    .withResolverStyle(ResolverStyle.STRICT);

    public static boolean isValid(String ticketCode) {

        if (ticketCode == null || ticketCode.isBlank()) {
            return false;
        }

        if (!ticketCode.matches(PATTERN)) {
            return false;
        }

        try {

            String[] parts = ticketCode.split("-");

            String datePart = parts[2];

            LocalDate travelDate =
                    LocalDate.parse(datePart, DATE_FORMATTER);

            LocalDate today =
                    LocalDate.now(ZoneId.systemDefault());

            return !travelDate.isBefore(today);

        } catch (DateTimeParseException ex) {
            return false;
        } catch (Exception ex) {
            return false;
        }
    }

    public static void main(String[] args) {

        System.out.println(
                isValid("BUS-HN-260615")
        );

        System.out.println(
                isValid("BUS-HN-321332")
        );

        System.out.println(
                isValid("BUS-HN-200101")
        );
    }
}
Giải thích

Phiên bản cuối cùng sử dụng java.time.LocalDate và DateTimeFormatter với ResolverStyle.STRICT để bảo đảm ngày tháng hợp lệ theo lịch thực tế. Đồng thời hệ thống kiểm tra ngày đi xe không được nằm trong quá khứ và xử lý an toàn các trường hợp dữ liệu đầu vào không hợp lệ.