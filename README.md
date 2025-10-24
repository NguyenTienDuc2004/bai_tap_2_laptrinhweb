# bai_tap_2_laptrinhweb
Bài tập 02: Lập trình web.
==============================
NGÀY GIAO: 19/10/2025
==============================
DEADLINE: 26/10/2025
==============================
1. Sử dụng github để ghi lại quá trình làm, tạo repo mới, để truy cập public, edit file `readme.md`:
   chụp ảnh màn hình (CTRL+Prtsc) lúc đang làm, paste vào file `readme.md`, thêm mô tả cho ảnh.
2. NỘI DUNG BÀI TẬP:
2.1. Cài đặt Apache web server:
- Vô hiệu hoá IIS: nếu iis đang chạy thì mở cmd quyền admin để chạy lệnh: iisreset /stop
- Download apache server, giải nén ra ổ D, cấu hình các file:
  + D:\Apache24\conf\httpd.conf
  + D:Apache24\conf\extra\httpd-vhosts.conf
  để tạo website với domain: fullname.com
  code web sẽ đặt tại thư mục: `D:\Apache24\fullname` (fullname ko dấu, liền nhau)
- sử dụng file `c:\WINDOWS\SYSTEM32\Drivers\etc\hosts` để fake ip 127.0.0.1 cho domain này
  ví dụ sv tên là: `Đỗ Duy Cốp` thì tạo website với domain là fullname ko dấu, liền nhau: `doduycop.com`
- thao tác dòng lệnh trên file `D:\Apache24\bin\httpd.exe` với các tham số `-k install` và `-k start` để cài đặt và khởi động web server apache.
2.2. Cài đặt nodejs và nodered => Dùng làm backend:
- Cài đặt nodejs:
  + download file `https://nodejs.org/dist/v20.19.5/node-v20.19.5-x64.msi`  (đây ko phải bản mới nhất, nhưng ổn định)
  + cài đặt vào thư mục `D:\nodejs`
- Cài đặt nodered:
  + chạy cmd, vào thư mục `D:\nodejs`, chạy lệnh `npm install -g --unsafe-perm node-red --prefix "D:\nodejs\nodered"`
  + download file: https://nssm.cc/release/nssm-2.24.zip
    giải nén được file nssm.exe
    copy nssm.exe vào thư mục `D:\nodejs\nodered\`
  + tạo file "D:\nodejs\nodered\run-nodered.cmd" với nội dung (5 dòng sau):
@echo off
REM fix path
set PATH=D:\nodejs;%PATH%
REM Run Node-RED
node "D:\nodejs\nodered\node_modules\node-red\red.js" -u "D:\nodejs\nodered\work" %*
  + mở cmd, chuyển đến thư mục: `D:\nodejs\nodered`
  + cài đặt service `a1-nodered` bằng lệnh: nssm.exe install a1-nodered "D:\nodejs\nodered\run-nodered.cmd"
  + chạy service `a1-nodered` bằng lệnh: `nssm start a1-nodered`
2.3. Tạo csdl tuỳ ý trên mssql (sql server 2022), nhớ các thông số kết nối: ip, port, username, password, db_name, table_name
2.4. Cài đặt thư viện trên nodered:
- truy cập giao diện nodered bằng url: http://localhost:1880
- cài đặt các thư viện: node-red-contrib-mssql-plus, node-red-node-mysql, node-red-contrib-telegrambot, node-red-contrib-moment, node-red-contrib-influxdb, node-red-contrib-duckdns, node-red-contrib-cron-plus
- Sửa file `D:\nodejs\nodered\work\settings.js` : 
  tìm đến chỗ adminAuth, bỏ comment # ở đầu dòng (8 dòng), thay chuỗi mã hoá mật khẩu bằng chuỗi mới
    adminAuth: {
        type: "credentials",
        users: [{
            username: "admin",
            password: "chuỗi_mã_hoá_mật_khẩu",
            permissions: "*"
        }]
    },   
   với mã hoá mật khẩu có thể thiết lập bằng tool: https://tms.tnut.edu.vn/pw.php
- chạy lại nodered bằng cách: mở cmd, vào thư mục `D:\nodejs\nodered` và chạy lệnh `nssm restart a1-nodered`
  khi đó nodered sẽ yêu cầu nhập mật khẩu mới vào được giao diện cho admin tại: http://localhost:1880
2.5. tạo api back-end bằng nodered:
- tại flow1 trên nodered, sử dụng node `http in` và `http response` để tạo api
- thêm node `MSSQL` để truy vấn tới cơ sở dữ liệu
- logic flow sẽ gồm 4 node theo thứ tự sau (thứ tự nối dây): 
  1. http in  : dùng GET cho đơn giản, URL đặt tuỳ ý, ví dụ: /timkiem
  2. function : để tiền xử lý dữ liệu gửi đến
  3. MSSQL: để truy vấn dữ liệu tới CSDL, nhận tham số từ node tiền xử lý
  4. http response: để phản hồi dữ liệu về client: Status Code=200, Header add : Content-Type = application/json
  có thể thêm node `debug` để quan sát giá trị trung gian.
- test api thông qua trình duyệt, ví dụ: http://localhost:1880/timkiem?q=thị
2.6. Tạo giao diện front-end:
- html form gồm các file : index.html, fullname.js, fullname.css
  cả 3 file này đặt trong thư mục: `D:\Apache24\fullname`
  nhớ thay fullname là tên của bạn, viết liền, ko dấu, chữ thường, vd tên là Đỗ Duy Cốp thì fullname là `doduycop`
  khi đó 3 file sẽ là: index.html, doduycop.js và doduycop.css
- index.html và fullname.css: trang trí tuỳ ý, có dấu ấn cá nhân, có form nhập được thông tin.
- fullname.js: lấy dữ liệu trên form, gửi đến api nodered đã làm ở bước 2.5, nhận về json, dùng json trả về để tạo giao diện phù hợp với kết quả truy vấn của bạn.
2.7. Nhận xét bài làm của mình:
- đã hiểu quá trình cài đặt các phần mềm và các thư viện như nào?
- đã hiểu cách sử dụng nodered để tạo api back-end như nào?
- đã hiểu cách frond-end tương tác với back-end ra sao?

# BAI LAM 


vo hieu hoa iis
<img width="951" height="249" alt="image" src="https://github.com/user-attachments/assets/f1d5135f-544b-4843-acee-3c9e5dd523c5" />

cai Apache
<img width="938" height="536" alt="image" src="https://github.com/user-attachments/assets/327dc833-7861-4a3d-bcc1-a073ede0a95a" />

<img width="1667" height="272" alt="image" src="https://github.com/user-attachments/assets/b8bec6df-662e-4f11-b70d-40843ed36708" />

<img width="1098" height="260" alt="image" src="https://github.com/user-attachments/assets/f4dff184-1d98-4cf5-92e4-ba8cd22a5b85" />
<img width="274" height="91" alt="image" src="https://github.com/user-attachments/assets/bd858d4a-8c43-4df6-ba1e-66023bbc606f" />

<img width="1030" height="235" alt="image" src="https://github.com/user-attachments/assets/83baf1eb-59d5-49ca-8bce-8f02fa97f827" />

<img width="592" height="130" alt="image" src="https://github.com/user-attachments/assets/52b84b01-7452-4299-b5b5-62cc062563fa" />

<img width="1487" height="394" alt="image" src="https://github.com/user-attachments/assets/3d4e70ca-ef29-4e79-a5d2-8c407c96d839" />

cai node =.js nodered
<img width="1663" height="770" alt="image" src="https://github.com/user-attachments/assets/11f48744-7781-4dd7-ac83-b6901ee4a162" />

<img width="593" height="300" alt="image" src="https://github.com/user-attachments/assets/02280c72-a196-4acb-ab55-484bcbc72980" />

tai node red
<img width="1094" height="349" alt="image" src="https://github.com/user-attachments/assets/b49ba803-fb49-46b9-9217-412216f46fbd" />

chay node red
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ad3e6224-1898-4820-acf0-78dd01d51bc7" />

chay thanh cong http://127.0.0.1:1880/
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d10992ed-1051-4fb5-8b15-0727ad5de7ec" />

tai node red
<img width="730" height="777" alt="image" src="https://github.com/user-attachments/assets/5e9740bb-8f53-401a-9c7f-ddc6d43f1b06" />

database
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8d4359d2-c98d-4d1d-8f8b-fc725b417552" />

bang nodered
<img width="1195" height="494" alt="image" src="https://github.com/user-attachments/assets/76ed0649-fb56-4070-bf2a-8965ecc0a917" />

chay thanh cong http://nguyentienduc.com
<img width="1839" height="792" alt="image" src="https://github.com/user-attachments/assets/1c9dfc11-1bf9-47ab-827f-bc7ab50d63e3" />

1. Quá trình cài đặt phần mềm và thư viện như thế nào?
 Mục tiêu:

Chuẩn bị môi trường để viết, chạy và quản lý mã nguồn của bạn.

 Các bước cơ bản:

Cài phần mềm chính (Runtime + IDE):

Ví dụ:

Node.js (để chạy JavaScript, dùng Node-RED hoặc Express.js).

Python (nếu dùng Flask, Django…).

VS Code (IDE phổ biến để lập trình).

MySQL hoặc PostgreSQL (quản lý cơ sở dữ liệu).

Cài đặt thư viện (packages / modules):

Dùng trình quản lý gói:

Node.js: npm install express body-parser mysql

Python: pip install flask requests

Các thư viện này cung cấp chức năng sẵn có, giúp bạn không cần viết lại từ đầu (ví dụ: xử lý HTTP, kết nối DB, bảo mật...).

Kiểm tra môi trường:

node -v, npm -v hoặc python --version để đảm bảo đã cài thành công.

Chạy thử ứng dụng mẫu để xác nhận môi trường hoạt động tốt.

 Hiểu cách sử dụng Node-RED để tạo API back-end như thế nào?
 Node-RED là gì?

Node-RED là công cụ lập trình dạng kéo–thả (flow-based programming), giúp bạn tạo API, xử lý dữ liệu và kết nối thiết bị IoT mà không cần code quá nhiều.

🔧 Cách tạo API back-end bằng Node-RED:

Cài Node-RED:

npm install -g node-red
node-red


→ Mở trình duyệt: http://localhost:1880

Tạo flow API:

Kéo node “HTTP In” → định nghĩa đường dẫn (ví dụ /api/sinhvien).

Kéo node “Function” → viết code xử lý dữ liệu (JavaScript).

Kéo node “HTTP Response” → gửi kết quả về client.

Kết nối các node theo luồng:
HTTP In → Function → HTTP Response

Triển khai (Deploy) → Test bằng Postman hoặc trình duyệt:

GET http://localhost:1880/api/sinhvien


 3. Cách Front-end tương tác với Back-end ra sao?
 Nguyên tắc:

Front-end (HTML, CSS, JavaScript, React, Angular, v.v.)
là phần hiển thị giao diện người dùng.

Back-end (Node-RED, Express.js, Flask, v.v.)
là phần xử lý logic, truy xuất dữ liệu, trả về kết quả.

 Cách chúng “nói chuyện” với nhau:

Front-end gửi HTTP request (thường là GET, POST, PUT, DELETE) tới API của back-end, rồi nhận lại response (JSON).

🔍 Ví dụ:

Front-end gọi API để lấy danh sách sinh viên:

fetch("http://localhost:1880/api/sinhvien")
  .then(res => res.json())
  .then(data => {
    console.log(data); // Hiển thị dữ liệu sinh viên
  });


Back-end (Node-RED hoặc Express) trả dữ liệu:

[
  {"MaSV": "SV001", "HoTen": "Nguyễn Văn An", "Lop": "CNTT1"},
  {"MaSV": "SV002", "HoTen": "Trần Thị Bình", "Lop": "CNTT1"}
]


Front-end sau đó hiển thị dữ liệu lên bảng, biểu đồ hoặc danh sách.






