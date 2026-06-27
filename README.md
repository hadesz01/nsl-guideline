# nsl-guideline
Ninja School Local Guide line

<i> hướng dẫn bên dưới có thể chạy Ninja ở Localhost</i>

<b> Phần nội dung bên dưới phục vụ học tập </b>

## Tiền đê, ứng dụng cần thiết
- Có kiến thức cơ bản về lập trình (Không có cũng ko sao 😄. có thể hỏi AI là được).
- Các ứng dụng sử dụng ( Các công cụ này thì bạn tìm trên google nhé )
    1. Java 19 *môi trường chạy server*
    2. Netbean *công cụ chỉnh sửa và build code java server*
    3. Jbyte *chỉnh sửa trực tiếp file class*
    4. Laragon *chuyên dựng web server local. gồm MariaDB, apache server*

## I. Ý tưởng xử lý
- Sơ dồ kết nối của trò chơi 
![Sơ đồ](image/flow1.png)
- Bình thường thì **Client** là điện thoại của bạn. **Server** thì là máy chủ của nhà cung cấp.(Hoặc server custom). Nhưng ở đây thì cả **Client** và **Server** đều chạy trên PC luôn.
## II. Cài đặt cho server local
Mình lượn lở trên mạng thì có thấy bạn nsotien có share source code cho NSO nên cũng thử. (link download trong hướng dẫn này sẽ không có đâu google search!).
Chi tiết ở file [SetupServer.md](./SetupServer.md)

## III. Cài đặt cho client
Chi tiết ở file [SetupClient.md](./SetupClient.md)

## IV. Ứng dụng và phát triển
Project này để thoả mãn đam mê với trò chơi mình gắn bó với tuổi thơ (3 phần offline và phần online này).

### Ưu điểm:
Có thể chơi cùng bạn bè thành nhóm party 6 người đi hang động các kiểu được (nhớ là kết nối chung mạng wifi nhé)
Đập đồ, pk .... các loại hình của trò chơi đều có.

### Nhược điểm
Nên nhớ là local nên khi ko chung mạng thì chịu nhé.(Có thể thuê VPS rồi setting).

### Ý tưởng phát triển.
Chạy hoàn toàn trên 1 con android thông qua termux 
(Đã chạy được rồi nhưng đang gặp vấn đề về việc j2me loader và termux chạy riêng biệt địa chỉ localhost của j2me không map với termux.)
Bạn đọc tự suy nghĩ và khắc phục nhé.
