# BÀI TẬP 05 - FILE PROMPT: Code Review, Refactor & Clean Code

**Họ và tên:** Hồ Quốc Khải
**Mã sinh viên:** N24DTCN042

---

## Prompt 1: Phân tích Code Smell & Technical Debt

```text
Hãy đóng vai một Senior Lead Developer kiêm Code Reviewer có 12 năm kinh nghiệm Java/Spring Boot.

[Ngữ cảnh]:
Phiên bản API đầu tiên của hệ thống eKYC (Bài 3) tuy chạy được nhưng thiết kế còn thô. Dưới đây là source code cũ cần được review:

[Source code cũ - AccountServiceImpl.java]:
```java
@Service
@RequiredArgsConstructor
public class AccountServiceImpl implements AccountService {
    private final AccountRepository accountRepository;

    @Override
    @Transactional
    public AccountRegistrationResponse registerAccount(AccountRegistrationRequest request) {
        if (accountRepository.existsByCitizenId(request.getCitizenId())) {
            throw new IllegalArgumentException("Số CCCD " + request.getCitizenId() + " đã được đăng ký trong hệ thống.");
        }
        if (accountRepository.existsByPhone(request.getPhone())) {
            throw new IllegalArgumentException("Số điện thoại " + request.getPhone() + " đã được đăng ký trong hệ thống.");
        }
        if (accountRepository.existsByEmail(request.getEmail())) {
            throw new IllegalArgumentException("Email " + request.getEmail() + " đã được đăng ký trong hệ thống.");
        }
        String accountNumber = generateAccountNumber();
        Account account = Account.builder()
                .fullName(request.getFullName())
                .phone(request.getPhone())
                .email(request.getEmail())
                .citizenId(request.getCitizenId())
                .accountNumber(accountNumber)
                .status(AccountStatus.PENDING)
                .build();
        Account savedAccount = accountRepository.save(account);
        return AccountRegistrationResponse.builder()
                .accountId(savedAccount.getAccountId())
                .accountNumber(savedAccount.getAccountNumber())
                .status(savedAccount.getStatus())
                .message("Đăng ký thành công!")
                .createdAt(savedAccount.getCreatedAt())
                .build();
    }

    private String generateAccountNumber() {
        Random random = new Random();
        String branchCode = "100";
        StringBuilder sb = new StringBuilder(branchCode);
        for (int i = 0; i < 10; i++) {
            sb.append(random.nextInt(10));
        }
        return sb.toString();
    }
}
```

[Source code cũ - AccountController.java]:
```java
@RestController
@RequestMapping("/api/v1/accounts")
@RequiredArgsConstructor
public class AccountController {
    private final AccountService accountService;

    @PostMapping("/register")
    public ResponseEntity<AccountRegistrationResponse> registerAccount(
            @Valid @RequestBody AccountRegistrationRequest request) {
        AccountRegistrationResponse response = accountService.registerAccount(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }
}
```

[Mục tiêu]:
1. Chỉ ra tất cả Code Smell, Technical Debt, điểm vi phạm nguyên lý SOLID.
2. Đề xuất kế hoạch Refactor chi tiết.

[Định dạng]: Trình bày dạng bảng: STT | Vấn đề | Nguyên lý vi phạm | Mức độ nghiêm trọng | Giải pháp đề xuất.
```

---

## Prompt 2: Thực hiện Refactor toàn diện

```text
Tiếp tục đóng vai Senior Lead Developer. Dựa trên kết quả phân tích Code Smell ở trên, hãy thực hiện Refactor toàn bộ mã nguồn eKYC API.

[Mục tiêu Refactor]:
1. **Tách lớp Validation**: Đưa toàn bộ logic kiểm tra trùng lặp (citizenId, phone, email) ra khỏi Service chính, tạo class `AccountValidator` riêng biệt. Tuân thủ nguyên lý Single Responsibility (SOLID - chữ S).
2. **Global Exception Handler**: Tạo class `GlobalExceptionHandler` dùng @RestControllerAdvice để gom toàn bộ Exception về một cấu trúc phản hồi lỗi duy nhất `ErrorResponse` DTO. Phải xử lý được: MethodArgumentNotValidException (validation lỗi), IllegalArgumentException (business logic lỗi), Exception (lỗi hệ thống không mong đợi).
3. **Thêm Logging**: Bổ sung SLF4J Logger tại các điểm quan trọng: bắt đầu request (log.info), khi có lỗi (log.warn/error), kết thúc thành công (log.info). Log phải chứa thông tin có ích cho truy vết (citizenId, phone...).

[Ràng buộc]:
- Phải có JavaDoc và comment tiếng Việt.
- Phải sinh đầy đủ các class mới: ErrorResponse DTO, AccountValidator, GlobalExceptionHandler.
- Service cũ phải được sửa lại để sử dụng AccountValidator (Dependency Injection).
- Mỗi class đặt trong code block Java riêng, ghi rõ đường dẫn file.
```

---

## Prompt 3: Lập báo cáo tóm tắt Trước vs Sau Refactor

```text
Cuối cùng, hãy lập một bảng tóm tắt so sánh: "Mã nguồn TRƯỚC Refactor vs SAU Refactor đã cải thiện được điều gì?"

[Định dạng]: Bảng Markdown gồm các cột: Tiêu chí | Trước Refactor | Sau Refactor | Cải thiện.
Phải bao gồm các tiêu chí: Single Responsibility, Exception Handling, Logging, Testability, Maintainability, Security.
```
