# BÀI TẬP 05 – FILE 04: Báo Cáo Tóm Tắt Quá Trình Cải Tiến (Improvement Summary)

**Họ và tên:** Hồ Quốc Khải
**Mã sinh viên:** N24DTCN042

---

## 1. Bảng Phân Tích Code Smell & Technical Debt (Phát Hiện)

| # | Vấn đề (Code Smell) | Nguyên lý vi phạm | Mức độ | Giải pháp |
|---|---------------------|-------------------|--------|-----------|
| 1 | Service ôm đồm cả Validation (kiểm tra trùng CCCD/SĐT/Email) lẫn Business Logic (tạo tài khoản) | **SRP** (Single Responsibility) | 🔴 Cao | Tách class `AccountValidator` chuyên trách validate |
| 2 | Ném `IllegalArgumentException` cho lỗi nghiệp vụ → Spring trả HTTP 500 thay vì 400 | **ISP** (Interface Segregation) | 🔴 Cao | Tạo `BusinessException` custom + `GlobalExceptionHandler` |
| 3 | Không có cấu trúc phản hồi lỗi chuẩn → Frontend khó parse | Convention | 🟡 Trung bình | Tạo `ErrorResponse` DTO thống nhất cho mọi lỗi |
| 4 | Không có Logging → Khi production lỗi, không thể truy vết nguyên nhân | Observability | 🔴 Cao | Bổ sung SLF4J Logger tại Controller + Service + Validator |
| 5 | Sử dụng `java.util.Random` (không an toàn cho mục đích bảo mật) | Security Best Practice | 🟡 Trung bình | Thay bằng `SecureRandom` |
| 6 | Log trực tiếp dữ liệu nhạy cảm (CCCD, SĐT) trong lỗi message | **PDPD Compliance** | 🔴 Cao | Mask dữ liệu nhạy cảm: `079*****2345` |
| 7 | Method `registerAccount()` quá dài (God Method), trộn lẫn nhiều bước xử lý | Clean Code | 🟡 Trung bình | Tách thành các private method nhỏ: `buildAccountEntity()`, `buildResponse()` |
| 8 | Vòng lặp sinh account number không có giới hạn → Rủi ro infinite loop | Defensive Programming | 🟡 Trung bình | Thêm `maxAttempts = 10` để giới hạn số lần thử |

---

## 2. Bảng So Sánh: TRƯỚC vs SAU Refactor

| Tiêu chí | 🔴 Trước Refactor | ✅ Sau Refactor | Cải thiện |
|----------|-------------------|----------------|-----------|
| **Single Responsibility (SRP)** | Service chứa cả validation logic (kiểm tra trùng lặp) + business logic (tạo tài khoản) trong cùng 1 class | Validation được tách ra `AccountValidator` riêng biệt. Service chỉ lo xử lý tạo tài khoản. | Mỗi class chỉ có 1 lý do để thay đổi. Dễ bảo trì, dễ test độc lập. |
| **Exception Handling** | Ném `IllegalArgumentException` → Spring mặc định trả HTTP 500 Internal Server Error. Client nhận response lỗi không có cấu trúc chuẩn. | `GlobalExceptionHandler` (@RestControllerAdvice) bắt 3 loại: ValidationException → 400, BusinessException → 400, Exception → 500. Trả về `ErrorResponse` JSON chuẩn. | Client luôn nhận JSON có cùng format, Frontend parse dễ dàng. Phân biệt rõ lỗi validation vs business vs system. |
| **Logging** | Không có bất kỳ dòng log nào. Khi lỗi trên Production, đội vận hành không biết lỗi ở đâu, do ai, lúc nào. | SLF4J Logger ở 3 tầng: Controller (nhận/trả request), Service (bắt đầu/kết thúc xử lý), Validator (phát hiện trùng lặp). Emoji giúp dễ đọc log. | Truy vết lỗi nhanh chóng. Có thể tích hợp ELK Stack/Grafana để monitor. |
| **Testability** | Khó test riêng validation logic vì nó nằm trong Service. Muốn test validation phải mock cả Service. | `AccountValidator` là class riêng có thể test độc lập bằng Unit Test. Service test cũng đơn giản hơn vì chỉ cần mock Validator. | Test coverage tăng, test suite chạy nhanh hơn, test case đơn giản hơn. |
| **Maintainability** | Khi cần thêm rule validate mới (VD: kiểm tra blacklist), phải sửa Service → Rủi ro ảnh hưởng business logic. | Thêm rule mới chỉ cần sửa `AccountValidator`. Service không bị ảnh hưởng (Open/Closed Principle). | Giảm rủi ro regression bug khi thêm tính năng mới. |
| **Security** | Log chứa số CCCD và SĐT nguyên bản trong message lỗi → Rủi ro lộ dữ liệu cá nhân. Dùng `Random` không an toàn. | Dữ liệu nhạy cảm được mask trong log (`079*****2345`). Sử dụng `SecureRandom` cho sinh số tài khoản. Lỗi trả về client không chứa thông tin hệ thống. | Tuân thủ PDPD (NĐ 13/2023). Giảm bề mặt tấn công (Attack Surface). |

---

## 3. Danh Sách File Thay Đổi

| # | File | Trạng thái | Mô tả |
|---|------|-----------|-------|
| 1 | `dto/ErrorResponse.java` | 🆕 MỚI | DTO chuẩn hóa cấu trúc phản hồi lỗi cho toàn bộ API |
| 2 | `exception/BusinessException.java` | 🆕 MỚI | Custom Exception cho lỗi nghiệp vụ (thay thế IllegalArgumentException) |
| 3 | `exception/GlobalExceptionHandler.java` | 🆕 MỚI | @RestControllerAdvice xử lý tập trung Validation/Business/System exceptions |
| 4 | `validation/AccountValidator.java` | 🆕 MỚI | Class chuyên trách validate trùng lặp CCCD/SĐT/Email, có masking dữ liệu nhạy cảm |
| 5 | `service/impl/AccountServiceImpl.java` | ✏️ SỬA | Tách validation ra, thêm logging, dùng SecureRandom, tách helper methods |
| 6 | `controller/AccountController.java` | ✏️ SỬA | Thêm @Slf4j logging, bỏ phần xử lý exception (ủy quyền cho GlobalExceptionHandler) |

---

## 4. Kết Luận

Sau quá trình Refactor, hệ thống đã chuyển từ trạng thái **"chạy được"** (Working) sang **"sẵn sàng cho Production"** (Production-Ready) bằng cách:

1. **Tuân thủ SOLID**: Mỗi class chỉ có 1 trách nhiệm duy nhất.
2. **Exception Handling chuẩn**: Mọi lỗi đều trả về JSON cùng format, phân biệt rõ 3 loại lỗi.
3. **Observability**: Log đầy đủ ở 3 tầng, mask dữ liệu nhạy cảm, sẵn sàng tích hợp monitoring.
4. **Security**: SecureRandom, masking PII, không lộ stack trace cho client.
5. **Maintainability**: Thêm tính năng mới (VD: thêm rule validate) không ảnh hưởng code hiện tại.
