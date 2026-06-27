# Chỉnh sửa Client

## Cách 1: Dành cho người lười (Không phải decompile code dùng dc mấy bản mod các kiểu. kể cả x10 x20)
Nhược điểm: Bản PC làm theo cách này bị lỗi.
logic lấy thông tin Server
![](./image/client-ip.png)

Mình xem ở bản java 251 tải ở trang chủ của Ninjashcool.

1. Ứng dụng check thông tin server bằng nút cập nhật server(http://teamobi.com/srvips/NJVI.txt)
2. Lấy được thông tin thì cập nhật vào game.

-> Ý tưởng ở đây là ko cho nó lấy thông tin server này nữa, mình sẽ fake 1 cái file NJVI.txt kia khi nhận thông tin.

__Bước 1: Chuyển hướng truy cập đến (http://teamobi.com/)__
Mở file `host` ở đường dẫn `C:\WINDOWS\system32\drivers\etc`
![](/image/hosts.png)

Thêm 2 dòng vào cuối file và lưu lại.
```
127.0.0.1       teamobi.com
127.0.0.1       www.teamobi.com
```

__Bước 2: Tạo file NJVI.txt__

1. dùng `laragon` (ứng dụng tạo db ấy) có chứ năng tạo URL qua apache
2. tạo file `NJVI.txt` có nội dung 
```
Local(new):127.0.0.1:14444:0:0,Daisho:27.0.12.8:14444:0:0,Tekkan:27.0.12.108:14445:0:0,Fukiya:112.213.94.205:14444:3:0,Sensha:27.0.14.122:14444:0:0,Sanzu:112.213.94.205:14444:1:0,Tone:112.213.94.205:14444:0:0,Bokken:112.213.84.18:14444:0:0,Shuriken:27.0.14.73:14444:0:0,Tessen:27.0.14.73:14444:1:0,Kunai:112.213.94.135:14444:0:0,Katana:112.213.94.161:14444:0:0,Hirosaki:13.228.143.11:14444:0:1,Haruna (NEW):54.151.133.77:14444:0:1
```
3. Tạo folder `C:\laragon\www\srvips` paste file `NJVI.txt` vào là được
4. thử truy cập vào localhost xem có được không. 
(http://localhost/srvips/NJVI.txt)
![](/image/test-browser.png)

### Xong rồi đấy giờ mở mircoemulator lên và đăng nhập vào thôi.

*Với các bản mod thì ko dùng cách get ip như này mà fix cứng trong code.*
*Mình cũng mở file host và thêm dòng `127.0.0.1       nj1.teamobi.com` vào.*
Lúc đăng nhập thì chọn máy chủ Bokken chính là localhost.

## Cách 2: Cổ điển = Sửa code
### ưu điểm là chạy dc cả PC android java. 
### nhược điểm : code
Chỉnh sửa trực tiếp file Jar game tìm xử lý và xoá đi. Phần này các bạn có thể dùng AI hướng dẫn nhé.
*Hoặc có khi rảnh thì mình sẽ viết*

___Ý tưởng là dịch ngược code cho cả Android, java, PC rồi sửa sau đấy đóng gói lại.___