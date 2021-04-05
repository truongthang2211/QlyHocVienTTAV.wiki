# QlyHocVienTTAV
Project quản lý học viên ở trung tâm anh văn
- Đề tài
    - Giáo viên: Có thể xem danh sách lớp, thông tin sinh viên, xem thời khoá biểu, nhập điểm cho SV mà giáo viên đó quản lý
        - Sinh viên được sắp xếp vào các lớp dựa vào điểm thi DGNL
        - Thông tin SV như trên
        - TKB như trên
        - Điểm như trên
    - Quản lý: Có thể quản lý các lớp, TKB , quản lý SV, quản lý điểm thi , quản lý TKB, quản lý học phí trong toàn bộ trung tâm AV
        - Sinh viên được thăng lớp dựa vào điểm thi, TKB do quản lý làm,
        - Điểm thi , TKB , Học phí như trên
    - Admin: Tạo lịch thi, quyết định học phí SV, phân tích học viên
        - Lịch thi được admin cung cấp sau mỗi đợt
        - Admin được quyết định học phí của SV
        - Admin chỉ được xem database của người quản lý và giáo viên
        - Phân tích số lượng học viên đăng ký vào trung tâm, học viên nghỉ học, sự gia tăng điểm số của học viên theo từng đợt, ...

    ***Lưu ý: Giáo viên, quản lý, admin đều phải đăng nhập để thực hiện chức năng của mình***

    - Đăng nhập và tài khoản
        - Phần mềm sẽ không có chức năng đăng ký
        - Tài khoản admin, người quản lý sẽ được tạo ở database
        - Tài khoản học viên sẽ được phần mềm tự động tạo ra ngay sau khi admin hoặc người quản lý thực hiện chức năng "Thêm học viên"