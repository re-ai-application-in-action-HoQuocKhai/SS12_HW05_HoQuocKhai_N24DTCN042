# BÀI TẬP 05 – FILE 02: Mã Nguồn TRƯỚC Refactor (Code Cũ)

**Họ và tên:** Hồ Quốc Khải
**Mã sinh viên:** N24DTCN042

---

## AccountServiceImpl.java (TRƯỚC Refactor)

```java
// File: src/main/java/com/abcbank/ekyc/service/impl/AccountServiceImpl.java
// ⚠️ PHIÊN BẢN CŨ – CÒN NHIỀU CODE SMELL

package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;
import com.abcbank.ekyc.entity.Account;
import com.abcbank.ekyc.enums.AccountStatus;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.AccountService;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Random;

// ❌ Vấn đề 1: Service ôm đồm cả Validation lẫn Business Logic (Vi phạm SRP)
// ❌ Vấn đề 2: Không có Logging → Không truy vết được khi lỗi xảy ra
// ❌ Vấn đề 3: Ném IllegalArgumentException trực tiếp → Client nhận lỗi 500 thay vì 400
// ❌ Vấn đề 4: Không có cấu trúc ErrorResponse thống nhất

@Service
@RequiredArgsConstructor
public class AccountServiceImpl implements AccountService {

    private final AccountRepository accountRepository;

    @Override
    @Transactional
    public AccountRegistrationResponse registerAccount(AccountRegistrationRequest request) {
        // Validation logic rải rác ngay trong Service
        if (accountRepository.existsByCitizenId(request.getCitizenId())) {
            throw new IllegalArgumentException(
                    "Số CCCD " + request.getCitizenId() + " đã được đăng ký trong hệ thống.");
        }

        if (accountRepository.existsByPhone(request.getPhone())) {
            throw new IllegalArgumentException(
                    "Số điện thoại " + request.getPhone() + " đã được đăng ký trong hệ thống.");
        }

        if (accountRepository.existsByEmail(request.getEmail())) {
            throw new IllegalArgumentException(
                    "Email " + request.getEmail() + " đã được đăng ký trong hệ thống.");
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

---

## AccountController.java (TRƯỚC Refactor)

```java
// File: src/main/java/com/abcbank/ekyc/controller/AccountController.java
// ⚠️ PHIÊN BẢN CŨ – Không có Global Exception Handler, lỗi trả về không chuẩn JSON

package com.abcbank.ekyc.controller;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;
import com.abcbank.ekyc.service.AccountService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/accounts")
@RequiredArgsConstructor
public class AccountController {

    private final AccountService accountService;

    @PostMapping("/register")
    public ResponseEntity<AccountRegistrationResponse> registerAccount(
            @Valid @RequestBody AccountRegistrationRequest request) {
        // ❌ Không có try-catch, không có logging
        // ❌ Nếu Service ném IllegalArgumentException → Spring trả HTTP 500 (Internal Server Error)
        // ❌ Response body lỗi không có cấu trúc chuẩn JSON
        AccountRegistrationResponse response = accountService.registerAccount(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }
}
```
