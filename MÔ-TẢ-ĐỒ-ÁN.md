
	Yêu cầu:
Xây dựng một Webservice bằng WCF cung cấp các dịch vụ về bán bánh kem. Sử dụng mô hình SOAP (why.?)
-	Xây dựng một WenClient bằng ASP.NET MVC dựa vào Webservice(why.?)
-	Xây dựng một Windows Form quản lý thông tin dựa vào Webservice.

	Chức năng:
-	Các chức năng cần có của Webservice:
1.	Xây dựng các chức năng theo yêu cầu trên bảng sản phẩm
2.	Xây dựng các chức năng theo yêu cầu trên bảng phân loại sản phẩm
3.	Xây dựng các chức năng theo yêu cầu trên bảng khách hàng
4.	Xây dựng các chức năng theo yêu cầu trên bảng đơn hàng
5.	Xây dựng các chức năng theo yêu cầu trên bảng chi tiết đơn hàng
-	Các chức năng của ứng dụng WebClient
1.	Hiển thị toàn bộ sản phẩm
2.	Hiển thị sản phẩm mới
3.	Hiển thị sản phẩm theo phân loại
4.	Hiển thị theo giá
5.	Xem chỉ tiết sản phẩm
6.	Đăng nhập người dùng
7.	Đăng ký người dùng
8.	Đăng xuất
9.	Quản lý tài khoản người dùng
10.	Xem đơn hàng của người dùng
11.	Quản lý giỏ hàng

-	Các chức năng của form nhập liệu:
1.	Quản lý sản phẩm
2.	Quản lý người dùng
3.	Quản lý nhân viên
4.	Quản lý đơn hàng

Các bước thực hiện:
1.	Xây dựng CSDL cho Webservice quản lý bán hàng điện thoại
a.	Phân tích csdl
b.	Xây dựng csdl trên sql server
 
2.	Xây dựng Webservice ứng dụng CSDL đã tạo
a.	Tạo lớp dịch vụ quản lý Sản phẩm
b.	Tạo lớp dịch vụ quản lý Nhân viên
c.	Tạo lớp dịch vụ quản lý Khách hàng
d.	Tạo lớp dịch vụ quản lý Đơn hàng

3.	Xây dựng WebClient ứng dụng Webservice đã tạo
a.	Xây dựng layout cho WebClient
b.	Xây dựng DAL để thao tác với dữ liệu
c.	Xây dựng controller quản lý sản phẩm
d.	Xây dựng controller quản lý tài khoản
e.	Xây dựng controller quản lý giỏ hàng

4.	Xây dựng Windows Form quản lý ứng dụng Webservice đã tạo
a.	Tạo DAL để thao tác với dữ liệu
b.	Thiết kế form chính
c.	Tạo form quản lý sản phẩm
d.	Tạo form quản lý thông tin nhân viên
e.	Tạo form quản lý thông tin đơn hàng
f.	Tạo form quản lý thông tin khách hàng
