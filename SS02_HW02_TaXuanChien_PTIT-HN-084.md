# BÀI 2: Tối ưu Prompt (Bảo mật thông tin nhạy cảm)

## Nội dung Prompt sau khi tối ưu

```text
Hãy viết một class Java tên là VNPayPaymentService để xử lý thanh toán trực tuyến qua VNPay.

Yêu cầu bảo mật:
- Tuyệt đối không hardcode API Key, Secret Key hoặc bất kỳ thông tin nhạy cảm nào trong mã nguồn.
- Sử dụng System.getenv() để đọc khóa bí mật từ biến môi trường VNPAY_HASH_SECRET.
- Nếu biến môi trường không tồn tại, bằng null hoặc rỗng, phải ném ra IllegalStateException với thông báo phù hợp.
- Viết mã nguồn rõ ràng, dễ bảo trì và tuân thủ các nguyên tắc bảo mật cơ bản.
- Chỉ sử dụng giá trị mẫu cho URL VNPay, không chứa bất kỳ khóa bí mật thực tế nào.
```

## Đoạn mã nguồn Java hoàn chỉnh, an toàn

```java
public class VNPayPaymentService {

    private static final String VNP_URL =
            "https://sandbox.vnpayment.vn/paymentv2/vpcpay.html";

    private final String hashSecret;

    public VNPayPaymentService() {
        this.hashSecret = loadHashSecret();
    }

    private String loadHashSecret() {
        String secret = System.getenv("VNPAY_HASH_SECRET");

        if (secret == null || secret.trim().isEmpty()) {
            throw new IllegalStateException(
                    "Missing environment variable: VNPAY_HASH_SECRET"
            );
        }

        return secret;
    }

    public String createPaymentRequest(String transactionId,
                                       long amount,
                                       String orderInfo) {

        if (transactionId == null || transactionId.isBlank()) {
            throw new IllegalArgumentException(
                    "Transaction ID must not be empty"
            );
        }

        if (amount <= 0) {
            throw new IllegalArgumentException(
                    "Amount must be greater than 0"
            );
        }

        if (orderInfo == null || orderInfo.isBlank()) {
            throw new IllegalArgumentException(
                    "Order information must not be empty"
            );
        }

        // Ví dụ minh họa cách sử dụng secret đã nạp an toàn
        // Trong thực tế sẽ dùng để tạo chữ ký HMAC theo tài liệu VNPay
        String secureToken = hashSecret.substring(0, 4) + "****";

        return VNP_URL
                + "?txnRef=" + transactionId
                + "&amount=" + amount
                + "&orderInfo=" + orderInfo
                + "&token=" + secureToken;
    }
}
```
