BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện Ảo giác AI - Hallucination)
Giải thích nguyên lý sinh lỗi ảo giác của AI

AI tạo câu trả lời bằng cách dự đoán mẫu văn bản có khả năng xuất hiện tiếp theo dựa trên dữ liệu đã học, chứ không thực sự kiểm tra mã nguồn hoặc tài liệu API trong thời gian thực. Vì vậy, nếu người dùng đưa vào prompt một giả định sai như "StringUtils.hasSpecialCharacters()", AI có thể xem đây là một phương thức hợp lệ và tiếp tục sinh mã nguồn sử dụng phương thức đó.

Hiện tượng này được gọi là Hallucination (ảo giác AI), tức là AI tạo ra thông tin có vẻ hợp lý nhưng thực tế không tồn tại. Trong lập trình, lỗi này đặc biệt nguy hiểm vì mã nguồn có thể biên dịch thất bại hoặc hoạt động không đúng như mong muốn.

Prompt tối ưu mới
Hãy viết một hàm Java kiểm tra xem một chuỗi có chứa ký tự đặc biệt hay không.

Yêu cầu:
- Chỉ sử dụng các API chính thức của Java Standard Library hoặc các thư viện phổ biến có tài liệu chính thức.
- Không được tự tạo hoặc giả định sự tồn tại của phương thức không có thật.
- Sau khi viết code, hãy giải thích phương thức hoặc lớp được sử dụng và cho biết tài liệu chính thống nào chứng minh API đó tồn tại.
- Ưu tiên sử dụng java.util.regex.Pattern hoặc các API chuẩn của Java.
Đoạn mã nguồn Java do AI sinh ra
import java.util.regex.Pattern;

public class StringValidator {

    private static final Pattern SPECIAL_CHARACTER_PATTERN =
            Pattern.compile("[^a-zA-Z0-9 ]");

    public static boolean hasSpecialCharacter(String input) {

        if (input == null) {
            return false;
        }

        return SPECIAL_CHARACTER_PATTERN.matcher(input).find();
    }

    public static void main(String[] args) {
        System.out.println(hasSpecialCharacter("Hello123"));
        System.out.println(hasSpecialCharacter("Hello@123"));
    }
}
Giải thích API được sử dụng
java.util.regex.Pattern là lớp chính thức của Java dùng để làm việc với biểu thức chính quy (Regular Expression).
Phương thức Pattern.compile() dùng để tạo mẫu regex.
Phương thức matcher() tạo đối tượng Matcher để kiểm tra chuỗi.
Phương thức find() trả về true nếu tìm thấy ký tự phù hợp với mẫu regex.
Tài liệu chính thống

Tài liệu Oracle Java:
https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html

Tài liệu này xác nhận sự tồn tại của lớp Pattern và các phương thức compile(), matcher() và find() được sử dụng trong ví dụ trên.