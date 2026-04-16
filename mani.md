hân tích chi tiết cho hai phương pháp phổ biến nhất: Constructor Injection và Field Injection.1. Phân tích hai giải pháp DIGiải pháp A: Constructor InjectionChúng ta truyền các phụ thuộc (EmailSender, SmsSender) ngay khi khởi tạo đối tượng qua hàm dựng.Java@Service
public class NotificationService {
    private final EmailSender emailSender;
    private final SmsSender smsSender;

    @Autowired // Spring 4.x+ có thể bỏ qua @Autowired ở đây nếu chỉ có 1 constructor
    public NotificationService(EmailSender emailSender, SmsSender smsSender) {
        this.emailSender = emailSender;
        this.smsSender = smsSender;
    }
}
Giải pháp B: Field InjectionSử dụng annotation @Autowired trực tiếp lên các biến thành viên (fields). Đây là cách mà nhiều "lập trình viên lười" (nhưng nhanh) hay dùng.Java@Service
public class NotificationService {
    @Autowired
    private EmailSender emailSender;
    
    @Autowired
    private SmsSender smsSender;
}
2. Bảng so sánh ưu và nhược điểmTiêu chíConstructor Injection (Khuyên dùng)Field Injection (Cũ/Hạn chế)Tính bất biến (Immutability)Tốt. Có thể dùng từ khóa final. Object không bị thay đổi sau khi tạo.Kém. Không thể dùng final.Tính an toàn (Null Safety)Cao. Hệ thống sẽ báo lỗi ngay khi khởi tạo nếu thiếu phụ thuộc.Thấp. Có thể gây NullPointerException nếu Spring chưa kịp tiêm.Khả năng Unit TestRất dễ. Có thể truyền Mock object vào qua constructor mà không cần dùng Spring Container.Khó. Phải dùng Reflection hoặc khởi động Spring Context để tiêm giá trị vào field private.Tính minh bạchRõ ràng. Nhìn vào constructor là biết class này cần những gì để hoạt động.Ẩn giấu. Các phụ thuộc bị che khuất bên trong class.Vi phạm Single ResponsibilityDễ phát hiện (nếu constructor quá dài -> class đang làm quá nhiều việc).Khó phát hiện (dù có 20 fields @Autowired nhìn vẫn rất gọn).3. Giải quyết "Bẫy dữ liệu": Khi dịch vụ SMS bị đứt mạngĐây là lúc tư duy xử lý lỗi (Exception Handling) và Setter Injection (phương pháp thứ 3) có thể được cân nhắc, hoặc tốt hơn là áp dụng Strategy Pattern.Vấn đề: Nếu SmsSender là một dependency "cứng" (mandatory), khi kết nối mạng đứt, toàn bộ tiến trình nạp tiền có thể bị treo hoặc rollback vô lý.Xử lý: * Trong NotificationService, ta không nên để logic gửi thông báo làm chết luồng chính.Sử dụng cơ chế Fallback: Nếu SMS thất bại, hệ thống tự động ghi log và thử lại sau (Retry logic), hoặc chỉ gửi Email.Nếu SMS là phụ thuộc không bắt buộc (Optional), Setter Injection có thể được dùng để thay thế sender bằng một "Null Object" hoặc "Mock Sender" khi dịch vụ thật bị lỗi, tránh làm crash ứng dụng.4. Lựa chọn giải pháp tối ưu nhấtChốt: Chọn Constructor Injection.Lý do:Chống lại sự thiếu sót: Đảm bảo NotificationService luôn có đủ công cụ (Email & SMS) trước khi bắt đầu làm việc.Dễ bảo trì: Với tư cách là sinh viên PTIT đang hướng tới Full-stack, việc viết code dễ test (Unit Test) là điểm cộng cực lớn trong mắt các nhà tuyển dụng (như Rikkeisoft chẳng hạn).Hỗ trợ final: Giúp đảm bảo các cổng thông báo không bị thay đổi (vô tình hoặc hữu ý) trong suốt vòng đời của Service.