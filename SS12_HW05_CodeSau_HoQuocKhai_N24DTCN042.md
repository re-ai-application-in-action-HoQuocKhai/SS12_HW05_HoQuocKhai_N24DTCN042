# BÀI TẬP 05 – FILE 03: Mã Nguồn SAU Refactor (Code Mới)

**Họ và tên:** Hồ Quốc Khải
**Mã sinh viên:** N24DTCN042

---

## Cấu trúc dự án sau Refactor

```text
src/main/java/com/abcbank/ekyc/
├── controller/
│   └── AccountController.java          ← [SỬA] Thêm Logging
├── dto/
│   ├── AccountRegistrationRequest.java (giữ nguyên)
│   ├── AccountRegistrationResponse.java (giữ nguyên)
│   └── ErrorResponse.java             ← [MỚI] Cấu trúc phản hồi lỗi chuẩn
├── exception/
│   ├── BusinessException.java         ← [MỚI] Custom Exception cho lỗi nghiệp vụ
│   └── GlobalExceptionHandler.java    ← [MỚI] Gom toàn bộ Exception xử lý tập trung
├── service/
│   └── impl/
│       └── AccountServiceImpl.java    ← [SỬA] Tách Validation ra, thêm Logging
└── validation/
    └── AccountValidator.java          ← [MỚI] Class chuyên kiểm tra trùng lặp
```

---

## 1. ErrorResponse.java (MỚI – DTO phản hồi lỗi chuẩn)

```java
// File: src/main/java/com/abcbank/ekyc/dto/ErrorResponse.java
package com.abcbank.ekyc.dto;

import com.fasterxml.jackson.annotation.JsonInclude;
import lombok.*;

import java.time.LocalDateTime;
import java.util.List;

/**
 * DTO chuẩn hóa cấu trúc phản hồi lỗi cho toàn bộ API.
 * Đảm bảo mọi lỗi (Validation, Business, System) đều trả về cùng một format JSON,
 * giúp Frontend dễ dàng parse và hiển thị thông báo lỗi thống nhất.
 *
 * @author HoQuocKhai
 */
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
@JsonInclude(JsonInclude.Include.NON_NULL) // Ẩn các trường null trong JSON response
public class ErrorResponse {

    /** HTTP Status Code (VD: 400, 404, 500) */
    private int status;

    /** Mã lỗi nội bộ để Frontend/Mobile App xử lý (VD: "DUPLICATE_CITIZEN_ID") */
    private String errorCode;

    /** Thông báo lỗi chính (dành cho developer/debugging) */
    private String message;

    /** Danh sách lỗi chi tiết cho từng trường (dùng cho Validation errors) */
    private List<FieldError> fieldErrors;

    /** Thời điểm xảy ra lỗi */
    @Builder.Default
    private LocalDateTime timestamp = LocalDateTime.now();

    /** API endpoint gây ra lỗi */
    private String path;

    /**
     * Inner class mô tả lỗi cụ thể của từng trường đầu vào.
     * Ví dụ: field="email", message="Email không đúng định dạng".
     */
    @Getter
    @Setter
    @NoArgsConstructor
    @AllArgsConstructor
    @Builder
    public static class FieldError {
        private String field;
        private String message;
        private Object rejectedValue;
    }
}
```

---

## 2. BusinessException.java (MỚI – Custom Exception)

```java
// File: src/main/java/com/abcbank/ekyc/exception/BusinessException.java
package com.abcbank.ekyc.exception;

import lombok.Getter;

/**
 * Custom Exception cho các lỗi nghiệp vụ (Business Logic Error).
 * Thay thế IllegalArgumentException để phân biệt rõ ràng giữa lỗi nghiệp vụ
 * và lỗi hệ thống. GlobalExceptionHandler sẽ bắt exception này và trả về HTTP 400.
 *
 * @author HoQuocKhai
 */
@Getter
public class BusinessException extends RuntimeException {

    /** Mã lỗi nội bộ để Frontend xử lý (VD: "DUPLICATE_CITIZEN_ID") */
    private final String errorCode;

    /**
     * Constructor tạo BusinessException với mã lỗi và thông báo.
     *
     * @param errorCode Mã lỗi nội bộ
     * @param message   Thông báo lỗi chi tiết
     */
    public BusinessException(String errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
    }
}
```

---

## 3. GlobalExceptionHandler.java (MỚI – @RestControllerAdvice)

```java
// File: src/main/java/com/abcbank/ekyc/exception/GlobalExceptionHandler.java
package com.abcbank.ekyc.exception;

import com.abcbank.ekyc.dto.ErrorResponse;
import jakarta.servlet.http.HttpServletRequest;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.util.List;

/**
 * Bộ xử lý Exception toàn cục cho tất cả API endpoint.
 * Gom toàn bộ các loại lỗi về một cấu trúc phản hồi duy nhất {@link ErrorResponse},
 * giúp Client luôn nhận được JSON response có cùng format dù lỗi xảy ra ở đâu.
 *
 * <p>Xử lý 3 nhóm Exception:</p>
 * <ul>
 *     <li>MethodArgumentNotValidException → Lỗi Validation (Bean Validation)</li>
 *     <li>BusinessException → Lỗi nghiệp vụ (trùng CCCD, SĐT, Email...)</li>
 *     <li>Exception → Lỗi hệ thống không mong đợi (Internal Server Error)</li>
 * </ul>
 *
 * @author HoQuocKhai
 */
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    /**
     * Xử lý lỗi Validation (Bean Validation JSR 380).
     * Xảy ra khi @Valid phát hiện request body vi phạm constraint (@NotBlank, @Email...).
     * Trả về HTTP 400 kèm danh sách lỗi chi tiết từng trường.
     */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationException(
            MethodArgumentNotValidException ex, HttpServletRequest request) {

        // Thu thập tất cả lỗi validation từ BindingResult
        List<ErrorResponse.FieldError> fieldErrors = ex.getBindingResult()
                .getFieldErrors()
                .stream()
                .map(error -> ErrorResponse.FieldError.builder()
                        .field(error.getField())
                        .message(error.getDefaultMessage())
                        .rejectedValue(error.getRejectedValue())
                        .build())
                .toList();

        // Ghi log cảnh báo: có request vi phạm validation
        log.warn("⚠️ Validation thất bại tại [{}]: {} lỗi phát hiện",
                request.getRequestURI(), fieldErrors.size());

        ErrorResponse errorResponse = ErrorResponse.builder()
                .status(HttpStatus.BAD_REQUEST.value())
                .errorCode("VALIDATION_FAILED")
                .message("Dữ liệu đầu vào không hợp lệ. Vui lòng kiểm tra lại các trường.")
                .fieldErrors(fieldErrors)
                .path(request.getRequestURI())
                .build();

        return ResponseEntity.badRequest().body(errorResponse);
    }

    /**
     * Xử lý lỗi nghiệp vụ (Business Logic Error).
     * Xảy ra khi logic nghiệp vụ phát hiện vi phạm (VD: CCCD trùng, SĐT đã tồn tại).
     * Trả về HTTP 400 (Bad Request) với mã lỗi nội bộ.
     */
    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ErrorResponse> handleBusinessException(
            BusinessException ex, HttpServletRequest request) {

        // Ghi log cảnh báo: lỗi nghiệp vụ xảy ra
        log.warn("⚠️ Lỗi nghiệp vụ [{}]: {} - {}",
                request.getRequestURI(), ex.getErrorCode(), ex.getMessage());

        ErrorResponse errorResponse = ErrorResponse.builder()
                .status(HttpStatus.BAD_REQUEST.value())
                .errorCode(ex.getErrorCode())
                .message(ex.getMessage())
                .path(request.getRequestURI())
                .build();

        return ResponseEntity.badRequest().body(errorResponse);
    }

    /**
     * Xử lý tất cả các Exception không mong đợi (Fallback Handler).
     * Đây là lưới an toàn cuối cùng, đảm bảo client không bao giờ nhận
     * được stack trace thô từ server (rủi ro bảo mật).
     * Trả về HTTP 500 (Internal Server Error).
     */
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnexpectedException(
            Exception ex, HttpServletRequest request) {

        // Ghi log nghiêm trọng: lỗi hệ thống không mong đợi
        log.error("🔴 LỖI HỆ THỐNG NGHIÊM TRỌNG tại [{}]: {}",
                request.getRequestURI(), ex.getMessage(), ex);

        ErrorResponse errorResponse = ErrorResponse.builder()
                .status(HttpStatus.INTERNAL_SERVER_ERROR.value())
                .errorCode("INTERNAL_ERROR")
                .message("Hệ thống đang gặp sự cố. Vui lòng thử lại sau hoặc liên hệ hotline 1900-xxxx.")
                .path(request.getRequestURI())
                .build();

        return ResponseEntity.internalServerError().body(errorResponse);
    }
}
```

---

## 4. AccountValidator.java (MỚI – Tách lớp Validation)

```java
// File: src/main/java/com/abcbank/ekyc/validation/AccountValidator.java
package com.abcbank.ekyc.validation;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.exception.BusinessException;
import com.abcbank.ekyc.repository.AccountRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;

/**
 * Component chuyên trách kiểm tra tính hợp lệ về nghiệp vụ cho việc đăng ký tài khoản.
 * Tách riêng khỏi Service để tuân thủ nguyên lý Single Responsibility (SOLID - S):
 * - AccountValidator: Chịu trách nhiệm DUY NHẤT là validate dữ liệu.
 * - AccountServiceImpl: Chịu trách nhiệm DUY NHẤT là xử lý logic tạo tài khoản.
 *
 * @author HoQuocKhai
 */
@Component
@RequiredArgsConstructor
@Slf4j
public class AccountValidator {

    private final AccountRepository accountRepository;

    /**
     * Kiểm tra toàn bộ điều kiện nghiệp vụ trước khi cho phép đăng ký tài khoản.
     * Ném {@link BusinessException} nếu phát hiện vi phạm.
     *
     * @param request DTO chứa thông tin đăng ký cần validate
     * @throws BusinessException nếu citizenId/phone/email đã tồn tại trong hệ thống
     */
    public void validateRegistration(AccountRegistrationRequest request) {
        log.debug("Bắt đầu validate dữ liệu đăng ký cho CCCD: {}",
                maskCitizenId(request.getCitizenId()));

        // Kiểm tra trùng lặp Số CCCD
        if (accountRepository.existsByCitizenId(request.getCitizenId())) {
            log.warn("❌ Phát hiện CCCD trùng lặp: {}", maskCitizenId(request.getCitizenId()));
            throw new BusinessException("DUPLICATE_CITIZEN_ID",
                    "Số CCCD đã được đăng ký trong hệ thống. Vui lòng liên hệ hotline nếu cần hỗ trợ.");
        }

        // Kiểm tra trùng lặp Số điện thoại
        if (accountRepository.existsByPhone(request.getPhone())) {
            log.warn("❌ Phát hiện SĐT trùng lặp: {}", maskPhone(request.getPhone()));
            throw new BusinessException("DUPLICATE_PHONE",
                    "Số điện thoại đã được đăng ký trong hệ thống.");
        }

        // Kiểm tra trùng lặp Email
        if (accountRepository.existsByEmail(request.getEmail())) {
            log.warn("❌ Phát hiện Email trùng lặp: {}", request.getEmail());
            throw new BusinessException("DUPLICATE_EMAIL",
                    "Email đã được đăng ký trong hệ thống.");
        }

        log.debug("✅ Validate thành công cho CCCD: {}", maskCitizenId(request.getCitizenId()));
    }

    /**
     * Che giấu (mask) số CCCD trong log để bảo vệ dữ liệu cá nhân.
     * Ví dụ: 079200012345 → 079*****2345
     */
    private String maskCitizenId(String citizenId) {
        if (citizenId == null || citizenId.length() < 8) return "***";
        return citizenId.substring(0, 3) + "*****" + citizenId.substring(citizenId.length() - 4);
    }

    /**
     * Che giấu (mask) số điện thoại trong log.
     * Ví dụ: 0901234567 → 090****567
     */
    private String maskPhone(String phone) {
        if (phone == null || phone.length() < 7) return "***";
        return phone.substring(0, 3) + "****" + phone.substring(phone.length() - 3);
    }
}
```

---

## 5. AccountServiceImpl.java (SAU Refactor)

```java
// File: src/main/java/com/abcbank/ekyc/service/impl/AccountServiceImpl.java
// ✅ PHIÊN BẢN SAU REFACTOR – Clean Code, SRP, Logging đầy đủ

package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;
import com.abcbank.ekyc.entity.Account;
import com.abcbank.ekyc.enums.AccountStatus;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.AccountService;
import com.abcbank.ekyc.validation.AccountValidator;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.security.SecureRandom;

/**
 * Triển khai nghiệp vụ đăng ký tài khoản eKYC (Phiên bản Refactored).
 *
 * <p>Cải thiện so với phiên bản cũ:</p>
 * <ul>
 *     <li>✅ Tuân thủ SRP: Validation được tách sang {@link AccountValidator}.</li>
 *     <li>✅ Sử dụng {@link com.abcbank.ekyc.exception.BusinessException} thay vì IllegalArgumentException.</li>
 *     <li>✅ Thêm SLF4J Logging tại mọi điểm quan trọng.</li>
 *     <li>✅ Sử dụng SecureRandom thay vì Random (bảo mật hơn).</li>
 * </ul>
 *
 * @author HoQuocKhai
 */
@Service
@RequiredArgsConstructor
@Slf4j
public class AccountServiceImpl implements AccountService {

    private final AccountRepository accountRepository;
    private final AccountValidator accountValidator; // ✅ Inject Validator riêng biệt

    private static final SecureRandom SECURE_RANDOM = new SecureRandom(); // ✅ Thread-safe, bảo mật
    private static final String DEFAULT_BRANCH_CODE = "100";

    /**
     * {@inheritDoc}
     */
    @Override
    @Transactional
    public AccountRegistrationResponse registerAccount(AccountRegistrationRequest request) {
        // Ghi log bắt đầu xử lý request
        log.info("📥 Bắt đầu xử lý đăng ký tài khoản cho SĐT: {}***{}",
                request.getPhone().substring(0, 3),
                request.getPhone().substring(request.getPhone().length() - 3));

        // Bước 1: Validate dữ liệu nghiệp vụ (ủy quyền cho AccountValidator)
        accountValidator.validateRegistration(request);

        // Bước 2: Sinh số tài khoản 13 chữ số
        String accountNumber = generateUniqueAccountNumber();
        log.debug("Số tài khoản được sinh: {}", accountNumber);

        // Bước 3: Tạo Entity và lưu vào CSDL
        Account account = buildAccountEntity(request, accountNumber);
        Account savedAccount = accountRepository.save(account);

        // Bước 4: Chuyển đổi Entity → Response DTO
        AccountRegistrationResponse response = buildResponse(savedAccount);

        // Ghi log kết thúc thành công
        log.info("✅ Đăng ký tài khoản thành công! AccountId={}, AccountNumber={}",
                savedAccount.getAccountId(), savedAccount.getAccountNumber());

        return response;
    }

    /**
     * Tạo Entity Account từ Request DTO.
     * Tách ra method riêng để code đọc dễ hơn (Clean Code).
     */
    private Account buildAccountEntity(AccountRegistrationRequest request, String accountNumber) {
        return Account.builder()
                .fullName(request.getFullName())
                .phone(request.getPhone())
                .email(request.getEmail())
                .citizenId(request.getCitizenId())
                .accountNumber(accountNumber)
                .status(AccountStatus.PENDING)
                .build();
    }

    /**
     * Chuyển đổi Entity → Response DTO.
     * Tách ra method riêng để Service method chính ngắn gọn hơn.
     */
    private AccountRegistrationResponse buildResponse(Account savedAccount) {
        return AccountRegistrationResponse.builder()
                .accountId(savedAccount.getAccountId())
                .accountNumber(savedAccount.getAccountNumber())
                .status(savedAccount.getStatus())
                .message("Đăng ký thành công! Tài khoản đang chờ xác thực eKYC.")
                .createdAt(savedAccount.getCreatedAt())
                .build();
    }

    /**
     * Sinh số tài khoản 13 chữ số đảm bảo unique.
     * Sử dụng SecureRandom thay vì Random để tăng tính bảo mật.
     *
     * @return Số tài khoản 13 chữ số (unique trong CSDL)
     */
    private String generateUniqueAccountNumber() {
        String accountNumber;
        int maxAttempts = 10; // Giới hạn số lần thử để tránh vòng lặp vô hạn
        int attempt = 0;

        do {
            accountNumber = generateAccountNumber();
            attempt++;
            if (attempt > maxAttempts) {
                log.error("🔴 Không thể sinh số tài khoản unique sau {} lần thử!", maxAttempts);
                throw new RuntimeException("Không thể sinh số tài khoản. Vui lòng thử lại sau.");
            }
        } while (accountRepository.existsByPhone(accountNumber));

        return accountNumber;
    }

    /**
     * Sinh chuỗi 13 chữ số: [3 số mã chi nhánh] + [10 số ngẫu nhiên]
     */
    private String generateAccountNumber() {
        StringBuilder sb = new StringBuilder(DEFAULT_BRANCH_CODE);
        for (int i = 0; i < 10; i++) {
            sb.append(SECURE_RANDOM.nextInt(10));
        }
        return sb.toString();
    }
}
```

---

## 6. AccountController.java (SAU Refactor)

```java
// File: src/main/java/com/abcbank/ekyc/controller/AccountController.java
// ✅ PHIÊN BẢN SAU REFACTOR – Thêm Logging, không cần try-catch (đã có GlobalExceptionHandler)

package com.abcbank.ekyc.controller;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;
import com.abcbank.ekyc.service.AccountService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

/**
 * REST Controller xử lý các API liên quan đến Tài khoản ngân hàng.
 * Exception handling được ủy quyền hoàn toàn cho {@link com.abcbank.ekyc.exception.GlobalExceptionHandler}.
 *
 * @author HoQuocKhai
 */
@RestController
@RequestMapping("/api/v1/accounts")
@RequiredArgsConstructor
@Slf4j
public class AccountController {

    private final AccountService accountService;

    /**
     * API Đăng ký mở tài khoản mới qua eKYC.
     * Endpoint: POST /api/v1/accounts/register
     *
     * @param request Body chứa thông tin đăng ký (fullName, phone, email, citizenId)
     * @return ResponseEntity chứa thông tin tài khoản vừa tạo (201 Created)
     */
    @PostMapping("/register")
    public ResponseEntity<AccountRegistrationResponse> registerAccount(
            @Valid @RequestBody AccountRegistrationRequest request) {

        // Ghi log nhận request mới (không log dữ liệu nhạy cảm)
        log.info("📨 Nhận request đăng ký tài khoản mới từ endpoint /api/v1/accounts/register");

        // Gọi Service xử lý – Mọi exception sẽ được GlobalExceptionHandler bắt
        AccountRegistrationResponse response = accountService.registerAccount(request);

        log.info("📤 Trả về response thành công: HTTP 201 Created");
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }
}
```
