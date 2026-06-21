Mã nguồn

import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.SignatureAlgorithm;
import io.jsonwebtoken.security.Keys;
import java.security.Key;
import java.util.Date;
import java.util.HashMap;
import java.util.Map;

public class MovieTicketJwtExample {

    public static void main(String[] args) {
        // (1) Tạo ra Secret Key
        Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256);

        // (2) Định nghĩa claims
        Map<String, Object> claims = new HashMap<>();
        claims.put("userId", 123L);
        claims.put("roles", "USER");

        // (3) Thiết lập thời gian phát hành và hết hạn
        Date now = new Date();
        Date expiration = new Date(now.getTime() + 3600 * 1000); // 1 giờ

        // (4) Xây dựng và ký JWT
        String jwtToken = Jwts.builder()
                .setClaims(claims)
                .setSubject("user@movieticket.com")
                .setIssuedAt(now)
                .setExpiration(expiration)
                .signWith(key, SignatureAlgorithm.HS256)
                .compact();

        System.out.println("Generated JWT: " + jwtToken);

        // --- Lỗi ở đây: Sử dụng một key MỚI để giải mã --- (Lỗi logic cố ý)
        Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256); 

        try {
            Jwts.parserBuilder()
                    .setSigningKey(differentKey) 
                    .build()
                    .parseClaimsJws(jwtToken);
            System.out.println("JWT is valid and verified!");

            String subject = Jwts.parserBuilder().setSigningKey(key).build().parseClaimsJws(jwtToken).getBody().getSubject();
            Long userId = (Long) Jwts.parserBuilder().setSigningKey(key).build().parseClaimsJws(jwtToken).getBody().get("userId");
            String roles = (String) Jwts.parserBuilder().setSigningKey(key).build().parseClaimsJws(jwtToken).getBody().get("roles");

            System.out.println("Subject: " + subject);
            System.out.println("User ID: " + userId);
            System.out.println("Roles: " + roles);
        } catch (Exception e) {
            System.err.println("Invalid JWT: " + e.getMessage());
        }
    }
}
Yêu cầu nộp bài

Phần 1 - Phân tích logic: Dựa vào thông báo lỗi 'Invalid JWT' khi chạy 'MovieTicketJwtExample',
hãy giải thích tại sao JWT lại không hợp lệ. Điều này liên quan đến quy trình tạo và xác minh 
JWT như thế nào?



---
Tại bước tạo token: Mã sử dụng một đối tượng Key được tạo ngẫu nhiên tại dòng 
Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256); để ký (sign) thông tin và tạo ra chuỗi JWT.

Tại bước xác minh: Ngay sau đó, mã lại tạo ra một đối tượng Key mới và khác biệt tại dòng Key 
differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256)


Xung đột: Khi gọi parseClaimsJws với differentKey, thư viện cố gắng giải mã và kiểm tra chữ 
ký bằng một khóa khác với khóa gốc đã ký. Vì các khóa ngẫu nhiên này khác nhau, chữ ký không 
khớp, dẫn đến lỗi xác thực SignatureException (thường bị bắt và in ra thông báo "Invalid JWT")

Kết luận: JWT không hợp lệ vì quá trình xác minh sử dụng một khóa khác với khóa đã được sử dụng 
để ký token, dẫn đến việc chữ ký không khớp và token bị coi là không hợp lệ

Mối liên hệ với quy trình JWT:
Ký (Signing): Khi tạo token, Server dùng Secret Key để tạo chữ ký số.
Xác minh (Verification): Khi nhận token, Server phải dùng chính xác cùng một Secret Key đó 
để kiểm tra tính toàn vẹn của dữ liệu.
