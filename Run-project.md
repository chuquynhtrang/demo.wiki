Chạy chương trình:
1.Download https://github.com/chuquynhtrang/demo có chữ màu xanh là clown or download ở bên tay phải màn hình ấy c) kích vào download zip
2.Giải nén, vào trong folder để đổi tên demo-master -> demo
3.Cop folder demo vào trong C:/xampp/htdocs
4.Mở xampp, start 2 cái đầu tiên
5.C vào trình duyệt, gõ localhost/phpmyadmin
6.Có 1 chữ new ở bên trái màn hình, c kích vào đó, rồi nhập tên database là demo, bảng mã là utf8_general_ci
7.Tại thư mục xampp/htdocs/demo, c mở cmd lên
8.Chạy các lệnh sau:
-composer install
-npm install
-npm run dev
- php artisan migrate
9.Truy cập vào trình duyệt, gõ localhost/demo/public/
10.C vào register để đăng kí
11.Sau đó vào login và nhập tên vừa đkí
