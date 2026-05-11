# Môn: Phát triển ứng dụng với mã nguồn mở-TEE0421
Lớp: 58KTPM
**Bài tập 03:**  
# SỬ DỤNG WORDPRESS ĐỂ TẠO WEB SITE
## deadline : 23h59 ngày 12 tháng 5 năm 2026.
   
1. SỬ DỤNG DOCKER TRÊN UBUNTU ĐỂ TẠO docker ccompose chứa:
- Tạo thư mục chứa dự án:
  <img width="651" height="38" alt="image" src="https://github.com/user-attachments/assets/7c3ed087-c9bf-48e2-902b-db85bf8c7094" />
- Sau đó mới tạo file docker-compose.yml: nano docker-compose.yml
  <img width="1102" height="622" alt="image" src="https://github.com/user-attachments/assets/8e64b732-4b43-4e1b-808c-dc8e8787fcf5" />

- Khởi chạy các dịch vụ: docker compose up -d
  <img width="1093" height="115" alt="image" src="https://github.com/user-attachments/assets/f56df6f9-a7b2-4a2c-ad69-ab18f51fcd2e" />
<img width="1215" height="977" alt="image" src="https://github.com/user-attachments/assets/ad3b1fd6-d6ca-4326-97d9-d7921e150d9d" />
<img width="1359" height="769" alt="image" src="https://github.com/user-attachments/assets/df45e510-2ca0-4546-b47c-3304050abb58" />
- Sử dụng cloudflare tunnel để public web này lên 1 sub-domain: wp.phamtrunghieuktp.id.vn ( chạy lần lượt các lệnh trên cmd):
+ curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb -o cloudflared.deb
+ sudo dpkg -i cloudflared.deb
+ cloudflared tunnel login ( Trình duyệt sẽ mở ra, Chọn domain wp.phamtrunghieuktp.id.vn, Nhấn Authorize)
+ cloudflared tunnel create wordpress-tunnel
+ mkdir -p ~/.cloudflared
+ nano ~/.cloudflared/config.yml
  <img width="1011" height="438" alt="image" src="https://github.com/user-attachments/assets/96548bdd-7e66-4d8e-b51a-5ac52d11c39c" />
 + cloudflared tunnel route dns wordpress-tunnel wp.phamtrunghieuktp.id.vn
 + Truy cập domain wp.phamtrunghieuktp.id.vn trên máy khách:
     <img width="1661" height="960" alt="image" src="https://github.com/user-attachments/assets/6cbd37af-7d3a-4341-b4e8-ff3a08f5021b" />
- Tạo 1 bài viết trong wordpress giới thiệu về bản thân sinh viên: thông tin cá nhân, sở thích, ... bài viết có thể chứa hình ảnh, âm thanh, video, ...
  <img width="1125" height="2436" alt="image" src="https://github.com/user-attachments/assets/79027efb-e666-43f3-b83f-f95ab21324c2" />

- Tạo 1 bài viết trong wordpress giới thiệu về ngành học mà em yêu thích trong trường TNUT. bài viết phải chứa hình ảnh, video, ...
  <img width="1125" height="2436" alt="image" src="https://github.com/user-attachments/assets/8987d02d-9675-4c79-a148-1a8bce8da8f2" />

- Nhận xét việc sử dụng mã nguồn mở wordpress để tạo website (tốn công sức thế nào, dễ/khó dùng ra sao, tốn kém tài nguyên(ssh/ram) của máy chủ ra sao,....): WordPress là một mã nguồn mở khá dễ sử dụng để tạo website nhờ giao diện trực quan, hỗ trợ nhiều plugin và theme miễn phí nên người dùng không cần biết quá nhiều về lập trình vẫn có thể xây dựng website hoàn chỉnh. Tuy nhiên khi tự triển khai bằng Docker trên Ubuntu thì cần có kiến thức cơ bản về Linux, Docker, domain và mạng. Trong quá trình sử dụng, WordPress không tiêu tốn quá nhiều tài nguyên máy chủ, một website nhỏ thường chỉ cần khoảng 500MB–1GB RAM để chạy MariaDB, WordPress và phpMyAdmin. Nhìn chung, WordPress phù hợp cho học tập và triển khai thực tế vì cài đặt nhanh, dễ quản lý và có cộng đồng hỗ trợ rất lớn.
