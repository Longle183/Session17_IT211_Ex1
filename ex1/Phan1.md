# PHẦN 1 - PHÂN TÍCH LOGIC JWT

## Nguyên nhân JWT không hợp lệ

JWT được tạo ra bằng Secret Key `key`:

```java
Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256);
```

Trong quá trình xác thực, chương trình lại sử dụng một Secret Key hoàn toàn mới:

```java
Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256);
```

Do đó khi thực hiện:

```java
Jwts.parserBuilder()
    .setSigningKey(differentKey)
    .build()
    .parseClaimsJws(jwtToken);
```

thư viện JJWT sẽ kiểm tra chữ ký (signature) của JWT bằng `differentKey`.

Tuy nhiên chữ ký trong JWT đã được tạo bằng `key` ban đầu nên việc xác minh bằng `differentKey` sẽ thất bại.

## Liên hệ với quy trình JWT

Quy trình JWT gồm hai bước chính:

### 1. Ký JWT (Signing)

Server tạo JWT và sử dụng Secret Key để sinh chữ ký số.

```java
.signWith(key, SignatureAlgorithm.HS256)
```

### 2. Xác minh JWT (Verification)

Khi nhận JWT từ client, server phải dùng chính Secret Key đã dùng để ký để xác minh chữ ký.

```java
.setSigningKey(key)
```

Nếu Secret Key dùng để xác minh khác với Secret Key dùng để ký:

* Chữ ký không khớp.
* JWT bị xem là không hợp lệ.
* Hệ thống không thể đọc payload.
* Người dùng không được xác thực.

## Kết luận

Lỗi xảy ra vì chương trình tạo JWT bằng `key` nhưng lại xác minh bằng `differentKey`.

Để JWT hợp lệ, quá trình tạo và xác minh phải sử dụng cùng một Secret Key.
