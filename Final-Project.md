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
Ứng dụng sẽ được lưu trữ dữ liệu trên DataBase


```

# 1. Sơ đồ khối yêu cầu

## 1.1 DataBase Diagram
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20130047.png)
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-16%20230905.png)
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-16%20223406.png)

## 1.2 UML Class Diagram
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20111433.png)

## 1.3 UML Sequence Diagram

#Chức Năng Login:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20095700.png)

#Chức Năng Load Data:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20110129.png)

#Tìm Phòng:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20113934.png)

#Sửa Phòng:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20113224.png)

#Xóa Phòng:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20104600.png)

#Thêm Phòng:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20101042.png)

#Cancel Booking:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20103826.png)

#Sửa thông tin khách hàng:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20113102.png)

#Confirm Booking:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20104056.png)

#Make Payment:
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20111717.png)

#Booking
![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-17%20102544.png)


# Giao diện đầu tiên

# Cửa sổ đăng nhập:

![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-16%20220508.png)

#Cửa sổ chính:

![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-16%20220709.png)

#Cửa sổ liệt kê hóa đơn:

![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-16%20220833.png)

#Cửa sổ liệt kê danh sách khách hàng:

![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-16%20220738.png)

#Cửa sổ liệt kê danh sách đặt phòng:

![](https://github.com/nguyenLong12345/oop_group10_1_1_24_n02/blob/finalProject/img/%E1%BA%A2nh%20ch%E1%BB%A5p%20m%C3%A0n%20h%C3%ACnh%202024-10-16%20220805.png)