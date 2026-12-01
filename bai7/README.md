# Bài tập Web API: RBAC (Hệ thống Quản lý Người dùng và Phân quyền theo vai trò)

Sinh viên: loegaire, tqt27072006@gmail.com - IT4409 CN Web & DV trực tuyến, HK1 2026-2027

- Nhiệm vụ 1: [review.md](review.md) - Review bản thiết kế có lỗi của nhóm 7
- Nhiệm vụ 2: [api-design.md](api-design.md) - Đặc tả API thiết kế lại

Bài tập tình huống từ tài liệu "Ex. Web API RBAC.pdf": thiết kế Web API cho IAM Portal của Trường Đại học X, phân quyền theo mô hình RBAC với 4 đối tượng sử dụng (Quản trị viên, Quản lý người dùng, Kiểm toán viên, Thành viên).

## Tóm tắt kết quả

Nhiệm vụ 1 tìm ra 22 lỗi thiết kế API trong bản spec của nhóm 7, gồm 8 lỗi Nghiêm trọng, 7 lỗi Cao, 5 lỗi Trung bình, 2 lỗi Thấp. Các lỗi nghiêm trọng nhất: tin tưởng header `X-User-Role` do client gửi, GET mang mật khẩu trên URL, trả mật khẩu băm và salt trong response, mass assignment cho phép sửa `role`/`password`, gán role Admin không kiểm soát.

Nhiệm vụ 2 đặc tả lại toàn bộ API theo đúng REST: danh từ số nhiều, JWT Bearer stateless, mã trạng thái chuẩn (201/204/400/401/403/404/409/429), phân trang, CORS allowlist origin, rate limit, danh mục quyền và ma trận vai trò - quyền mặc định, đặc tả chi tiết 10 endpoint bắt buộc với đầy đủ lỗi.
