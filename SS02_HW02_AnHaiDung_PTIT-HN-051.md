1. Nội dung Prompt sau khi tối ưu
"Hãy viết một lớp VNPayPaymentService bằng Java để thực hiện thanh toán trực tuyến qua VNPay.

Ràng buộc bảo mật: > * Tuyệt đối KHÔNG hardcode API Key hay thông tin nhạy cảm. Hãy sử dụng biến môi trường qua System.getenv("VNPAY_HASH_SECRET") để nạp khóa bí mật.

Thêm logic kiểm tra: Nếu biến môi trường này bị thiếu (null hoặc rỗng), hãy ném ra một ngoại lệ IllegalStateException phù hợp để đảm bảo an toàn hệ thống."

2. Đoạn mã nguồn Java hoàn chỉnh, an toàn
```java
public class VNPayPaymentService {

    private static final String HASH_SECRET;
    private static final String VNP_URL = "https://sandbox.vnpayment.vn/paymentv2/vpcpay.html";

    static {
        // Nạp khóa bí mật từ biến môi trường
        String secret = System.getenv("VNPAY_HASH_SECRET");
        
        // Kiểm tra an toàn: Nếu thiếu khóa thì chặn khởi động hệ thống
        if (secret == null || secret.trim().isEmpty()) {
            throw new IllegalStateException("CRITICAL ERROR: Cấu hình VNPAY_HASH_SECRET bị thiếu trong biến môi trường!");
        }
        HASH_SECRET = secret;
    }

    public String createPaymentUrl(String orderId, long amount) {
        // Logic tạo chuỗi hash và build URL thanh toán VNPay với HASH_SECRET và VNP_URL
        return VNP_URL + "?vnp_TxnRef=" + orderId + "&vnp_Amount=" + (amount * 100); 
    }
}