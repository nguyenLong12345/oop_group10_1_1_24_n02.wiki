# nhóm 10:
Thành viên : 

1. Nguyễn Công Long
  
   MSSV: 22013896

4. Nguyễn Chí Tài
  
   MSSV: 23010548

# Final Project
Nội dung: 
```
Bài tập 1. Xây dựng ứng dụng quản lý khách sạn.
Yêu cầu:
- Giao diện cửa sổ JavaSwing GUI.
- Có chức năng quản lý phòng cơ bản cho người.
+ Thêm, sửa, xóa phòng.
+ Liệt kê phòng còn trống hay không còn trống.
- Có chức năng đặt phòng, trả phòng.
+ Khi xử lý chức năng này cần có thêm thông tin khách hàng đặt phòng.
- Dữ liệu được lưu trữ xuống file nhị phân
+ Cần tạo các lớp liên quan đến “phòng” để đọc, ghi xuống file.
- Khi làm việc với dữ liệu trong bộ nhớ, dữ liệu cần được lưu trữ dưới dạng các Collection tùy chọn
như ArrayList, LinkedList, Map, ….
- Sinh viên có thể thêm các chức năng vào chương trình để ứng dụng phong phú hơn bằng cách tìm
hiểu về bài toán quản lý khách sạn (tùy chọn).

```
Ý tưởng: 
```

-Ý tưởng của chúng tôi là tạo ra một phần mềm phụ vụ cho việc quản lý khách sạn.
-Việc thực hiện và thao tác quản lý thông qua user (Manager) khi được khách hàng yêu cầu.
-Trong phần mềm sẽ có những chức năng cần thiết cho việc quảng lý như:
+ Thêm Phòng, xóa phòng, tìm phòng, chỉnh sửa phòng.
+ Đặt phòng.
+ In hóa đơn.
+ Liệt kê danh sách phòng trống, khách hàng, hóa đơn, đặt phòng.
+ Sửa khách hàng.
-Bên cạnh đó cũng có thêm phần đăng nhập vào hệ thống để đảm bảo sự bảo mật.
-Ứng dụng sẽ được lưu trữ dữ liệu trên DataBase


```

# 1. Sơ đồ khối yêu cầu

## 1.1 DataBase Diagram
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20130047.png)
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-16%20230905.png)
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-16%20223406.png)

## 1.2 UML Class Diagram
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20111433.png)

## 1.3 UML Sequence Diagram

# a)Chức Năng Login:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20095700.png)

# b)Chức Năng Load Data:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20110129.png)

# c)Tìm Phòng:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20113934.png)

# d)Sửa Phòng:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20113224.png)

# e)Xóa Phòng:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20104600.png)

# f)Thêm Phòng:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20101042.png)

# g)Cancel Booking:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20103826.png)

# h)Sửa thông tin khách hàng:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20113102.png)

# j)Confirm Booking:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20104056.png)

# k)Make Payment:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20111717.png)

# l)Booking
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20102544.png)


#2. Giao diện đầu tiên

# a)Cửa sổ đăng nhập:

![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-16%20220508.png)

# b)Cửa sổ chính:

![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-16%20220709.png)

# c)Cửa sổ liệt kê hóa đơn:

![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-16%20220833.png)

# d)Cửa sổ liệt kê danh sách khách hàng:

![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-16%20220738.png)

# c)Cửa sổ liệt kê danh sách đặt phòng:

![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-16%20220805.png)

# 3.Liên kết bài trình bày và demo

Link Youtube: https://www.youtube.com/watch?v=AIDsb8iISz8

# 4. Tổng kết phầm mềm

'''
	Đạt được:
-	Thực hiện thành công phần mềm quản lý
-	Đạt đủ theo yêu cầu ban đầu 
-	Thực hiện theo đúng ý tưởng đề ra
-	Ứng dụng có tiềm năng phát triển thêm
-	Hiểu và vận dụng được môn học 

	Những khó khăn:
-	Về mặt thời gian cần thêm để phát triển đầy đủ
-	Code chưa được gọn gàn
-	Vẫn còn vướng mắc vài kiến của thức môn học

'''
# 5.Phân công và chức vụ
'''
+ Nguyễn Công Long(mentor): Code chính, Hướng dẫn  và giám sát.(60% công việc tổng).

+ Nguyễn Chí Tài: Báo cáo, Video, Vẽ đồ thị, code phụ (40%  công việc tổng).

'''