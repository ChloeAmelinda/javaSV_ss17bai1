JWT không hợp lệ vì được **ký bằng `key`** nhưng lại **xác thực bằng `differentKey`**. Hai key này khác nhau nên chữ ký (signature) không khớp, dẫn đến lỗi xác thực.

**Cách sửa:** Dùng cùng một Secret Key để tạo và xác thực JWT.

java
Jwts.parserBuilder()
        .setSigningKey(key)
        .build()
        .parseClaimsJws(jwtToken);


Sau khi sửa, JWT được xác thực thành công và có thể lấy được các thông tin như `subject`, `userId` và `roles`.
