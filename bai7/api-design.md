# Nhiệm vụ 2 - Đặc tả API cho IAM Portal (RBAC)

Backend: `https://api.iam.example.edu.vn`. Frontend admin: `https://admin.example.edu.vn`.

## 1. Tài nguyên và sơ đồ quan hệ

### Tài nguyên

| Tài nguyên | URI gốc | Mô tả |
|---|---|---|
| User | `/users` | Tài khoản người dùng |
| Role | `/roles` | Vai trò |
| Permission | `/permissions` | Quyền (danh mục cố định, read-only) |
| User-Role | `/users/{id}/roles` | Quan hệ nhiều-nhiều user - role |
| Role-Permission | `/roles/{id}/permissions` | Quan hệ nhiều-nhiều role - permission |
| Audit log | `/audit-logs` | Nhật ký kiểm toán (read-only) |
| Session | `/auth/*` | Đăng nhập, làm mới token, đăng xuất |
| Profile | `/me` | Hồ sơ của chính người gọi |

### Sơ đồ quan hệ

```mermaid
erDiagram
    USER ||--o{ USER_ROLE : co
    ROLE ||--o{ USER_ROLE : duoc_gan
    ROLE ||--o{ ROLE_PERMISSION : chua
    PERMISSION ||--o{ ROLE_PERMISSION : thuoc
    USER ||--o{ AUDIT_LOG : thuc_hien

    USER { int id PK string userName string email string fullName string phone bool isActive datetime createdAt datetime deletedAt }
    ROLE { int id PK string code UK string name string description bool isSystem datetime createdAt }
    PERMISSION { string code PK string name string group }
    USER_ROLE { int userId FK int roleId FK datetime assignedAt int assignedBy FK }
    ROLE_PERMISSION { int roleId FK string permissionCode FK }
    AUDIT_LOG { int id PK int actorId FK string action string targetType string targetId datetime at json detail }
```

- user : role = nhiều-nhiều (bảng `user_role`).
- role : permission = nhiều-nhiều (bảng `role_permission`).
- permission là danh mục cố định, không tạo/xóa qua API (FR-08), chỉ read.
- Quyền hiệu lực của user = hợp (union) quyền của mọi vai trò user đang giữ.

## 2. Quy ước chung

### 2.1 URI

- Danh từ số nhiều, chữ thường, kebab-case: `/users`, `/roles`, `/audit-logs`.
- Path định danh tài nguyên: `/users/{id}`; quan hệ phân cấp: `/users/{id}/roles`, `/roles/{id}/permissions`, `/roles/{id}/users`.
- Query chỉ dùng cho lọc, sắp xếp, phân trang: `/users?q=an&status=active&page=2&limit=20&sort=-createdAt`.
- Không dùng động từ trong URI; hành động nằm ở HTTP method, trừ các thao tác trạng thái đặc thù (`/users/{id}:lock` dùng `POST /users/{id}/lock` vì "khóa" là hành động nghiệp vụ, không phải cập nhật trường).

### 2.2 Method và tính idempotent

| Method | Ý nghĩa | Idempotent | Ví dụ |
|---|---|---|---|
| GET | Đọc, không thay đổi trạng thái (safe) | Có | `GET /users/5` |
| POST | Tạo mới hoặc hành động | Không | `POST /users` |
| PUT | Thay thế toàn bộ biểu diễn | Có | `PUT /roles/3` (đầy đủ các trường bắt buộc) |
| PATCH | Cập nhật một phần | Không (nhưng thiết kế để an toàn) | `PATCH /users/5` `{phone}` |
| DELETE | Xóa | Có | `DELETE /users/5` |

Phân biệt PUT/PATCH: PUT client gửi **toàn bộ** biểu diễn hợp lệ, server thay thế; PATCH client gửi **chỉ trường cần đổi**, server hợp nhất. Đọc hồ sơ dùng `GET /users/5`, sửa một phần dùng `PATCH`.

### 2.3 Định dạng JSON

- Request/response: `Content-Type: application/json; charset=utf-8`.
- Thời gian: ISO 8601 UTC, ví dụ `2026-12-01T09:30:00Z`.
- Tên trường: camelCase. Trạng thái: boolean. Không bao giờ trả `passwordHash`, `salt`.
- Id luôn là số nguyên dương; mã tài nguyên: `{"id": 5}`.

### 2.4 Cấu trúc lỗi thống nhất

Mọi lỗi (4xx, 5xx) trả cùng một shape:

```json
{
  "error": {
    "code": "EMAIL_TAKEN",
    "message": "Email đã được sử dụng bởi tài khoản khác.",
    "details": [
      {"field": "email", "issue": "already_exists"}
    ],
    "requestId": "b7d1f0e2-3c4a-4e5f-8a9b-0c1d2e3f4a5b"
  }
}
```

- `code`: mã lỗi ổn định để frontend xử lý (SCREAMING_SNAKE).
- `message`: tiếng Việt, an toàn hiển thị cho người dùng.
- `details`: mảng lỗi từng trường cho lỗi validate (tùy chọn).
- `requestId`: để đối chiếu log server; lỗi 5xx chỉ trả "Lỗi hệ thống, thử lại sau" kèm requestId, không trả stack/SQL.

### 2.5 Phân trang

- Request: `page` (mặc định 1), `limit` (mặc định 20, tối đa 100).
- Response list luôn kèm `meta`:

```json
{
  "data": [ ... ],
  "meta": {"page": 2, "limit": 20, "total": 53412, "totalPages": 2671}
}
```

- Sắp xếp: `sort=createdAt` tăng dần, `sort=-createdAt` giảm dần.
- Audit log (triệu dòng): mặc định keyset pagination `?after=<id>&limit=100` khi quét tuần tự; vẫn hỗ trợ `page/limit` cho giao diện admin.

### 2.6 Header

| Header | Bắt buộc | Ý nghĩa |
|---|---|---|
| `Authorization: Bearer <access_token>` | Có (trừ login, refresh) | Xác thực |
| `Content-Type: application/json` | Với request có body | Định dạng |
| `Accept-Language` | Không | Ngôn ngữ thông điệp lỗi |
| `X-Request-Id` | Không | Trace xuyên hệ thống |

Response thêm: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `Retry-After` (khi 429).

## 3. Danh mục quyền và ma trận vai trò - quyền

### 3.1 Danh mục quyền (cố định, FR-08)

| Quyền | Mô tả |
|---|---|
| `user:read` | Xem danh sách và chi tiết người dùng |
| `user:create` | Tạo người dùng |
| `user:update` | Sửa người dùng khác (fullName, phone, trạng thái) |
| `user:delete` | Xóa người dùng |
| `user:lock` | Khóa / mở khóa người dùng |
| `user:assign_role` | Gán / gỡ vai trò cho người dùng |
| `user:read_effective` | Xem quyền hiệu lực của một người dùng |
| `role:read` | Xem vai trò và tập quyền của vai trò |
| `role:manage` | Tạo / sửa / xóa vai trò, cập nhật tập quyền |
| `role:read_users` | Xem danh sách người dùng đang mang một vai trò |
| `audit:read` | Xem nhật ký kiểm toán |
| `profile:manage` | Sửa hồ sơ của chính mình, đổi mật khẩu |

### 3.2 Ma trận vai trò - quyền mặc định

| Quyền | Quản trị viên (Admin) | Quản lý người dùng (Manager) | Kiểm toán viên (Auditor) | Thành viên (Member) |
|---|:-:|:-:|:-:|:-:|
| `user:read` | x | x | x | |
| `user:create` | x | x | | |
| `user:update` | x | x | | |
| `user:delete` | x | | | |
| `user:lock` | x | x | | |
| `user:assign_role` | x | x (*) | | |
| `user:read_effective` | x | x | x | |
| `role:read` | x | x | x | |
| `role:manage` | x | | | |
| `role:read_users` | x | x | x | |
| `audit:read` | x | | x | |
| `profile:manage` | x | x | x | x |

(*) Manager chỉ được gán/gỡ những vai trò có tập quyền là tập con của quyền hiệu lực của chính mình (BR-02), và không gán/gỡ được vai trò Admin.

4 vai trò này là role hệ thống (`isSystem: true`), không xóa và không sửa tập quyền được (BR-05).

### 3.3 Các quy tắc áp dụng trên mọi endpoint ghi

- BR-02: tập quyền cấp cho người khác / cấp cho role phải là tập con của quyền hiệu lực của người thực hiện.
- BR-03: chặn tự xóa, tự khóa, tự gỡ vai trò cuối cùng của chính mình. Lỗi 409.
- BR-04: chặn hành động làm hệ thống mất admin tối cao đang hoạt động cuối cùng. Lỗi 409.
- BR-05: role hệ thống không xóa, không sửa tập quyền. Lỗi 403.
- BR-07: mọi thay đổi vai trò/quyền làm tăng `perms_version` toàn cục; middleware verify JWT so sánh, khác thì trả 401 kèm hướng dẫn refresh, token mới nạp quyền mới. Hiệu lực ngay.
- BR-08: mọi thao tác ghi thành công và mọi đăng nhập thất bại ghi `audit_logs` (actor, action, target, thời gian, chi tiết).

## 4. Bảng tổng hợp endpoint

### Xác thực

| Method | URI | Mô tả | Quyền yêu cầu | Thành công |
|---|---|---|---|---|
| POST | `/auth/login` | Đăng nhập, nhận access + refresh token | công khai | 200 |
| POST | `/auth/refresh` | Làm mới access token | refresh token hợp lệ | 200 |
| POST | `/auth/logout` | Đăng xuất, thu hồi refresh token | đã đăng nhập | 204 |

### Hồ sơ cá nhân

| Method | URI | Mô tả | Quyền yêu cầu | Thành công |
|---|---|---|---|---|
| GET | `/me` | Xem hồ sơ của mình kèm vai trò và quyền hiệu lực | đã đăng nhập | 200 |
| PATCH | `/me` | Sửa họ tên, số điện thoại của mình | `profile:manage` | 200 |
| POST | `/me/password` | Đổi mật khẩu của mình | đã đăng nhập | 204 |

### Người dùng

| Method | URI | Mô tả | Quyền yêu cầu | Thành công |
|---|---|---|---|---|
| GET | `/users` | Danh sách: tìm theo tên/email, lọc trạng thái/vai trò/ngày tạo, sắp xếp, phân trang | `user:read` | 200 |
| POST | `/users` | Tạo người dùng | `user:create` | 201 |
| GET | `/users/{id}` | Chi tiết người dùng | `user:read` | 200 |
| PATCH | `/users/{id}` | Cập nhật một phần | `user:update` | 200 |
| DELETE | `/users/{id}` | Xóa người dùng | `user:delete` | 204 |
| POST | `/users/{id}/lock` | Khóa tài khoản | `user:lock` | 200 |
| DELETE | `/users/{id}/lock` | Mở khóa tài khoản | `user:lock` | 200 |

### Vai trò của người dùng

| Method | URI | Mô tả | Quyền yêu cầu | Thành công |
|---|---|---|---|---|
| GET | `/users/{id}/roles` | Vai trò của một người dùng | `user:read` | 200 |
| POST | `/users/{id}/roles` | Gán vai trò | `user:assign_role` | 201 |
| DELETE | `/users/{id}/roles/{roleId}` | Gỡ vai trò | `user:assign_role` | 204 |
| GET | `/users/{id}/effective-permissions` | Quyền hiệu lực | `user:read_effective` | 200 |

### Vai trò

| Method | URI | Mô tả | Quyền yêu cầu | Thành công |
|---|---|---|---|---|
| GET | `/roles` | Danh sách vai trò | `role:read` | 200 |
| POST | `/roles` | Tạo vai trò | `role:manage` | 201 |
| GET | `/roles/{id}` | Chi tiết vai trò kèm quyền | `role:read` | 200 |
| PUT | `/roles/{id}` | Sửa vai trò (thay thế biểu diễn) | `role:manage` | 200 |
| DELETE | `/roles/{id}` | Xóa vai trò | `role:manage` | 204 |
| GET | `/roles/{id}/permissions` | Tập quyền của vai trò | `role:read` | 200 |
| PUT | `/roles/{id}/permissions` | Cập nhật tập quyền | `role:manage` | 200 |
| GET | `/roles/{id}/users` | Người dùng đang mang vai trò | `role:read_users` | 200 |

### Quyền, nhật ký

| Method | URI | Mô tả | Quyền yêu cầu | Thành công |
|---|---|---|---|---|
| GET | `/permissions` | Danh mục quyền | `role:read` | 200 |
| GET | `/audit-logs` | Nhật ký kiểm toán, lọc + phân trang | `audit:read` | 200 |

## 5. Đặc tả chi tiết 10 endpoint

### E1. Đăng nhập `POST /auth/login`

Đăng nhập bằng email + mật khẩu, trả access token (JWT, 15 phút) và refresh token (30 ngày, có thể thu hồi). Sai quá 5 lần trong 15 phút bị chặn (BR-09).

**Request**

```http
POST /auth/login HTTP/1.1
Host: api.iam.example.edu.vn
Content-Type: application/json

{"email": "an.nguyen@example.edu.vn", "password": "S3cure!Passw0rd"}
```

**Response 200 (thành công)**

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiJ9...eyJzdWIiOiI1IiwicGVybXNWZXIiOjQyfQ",
  "refreshToken": "rt_9f8e7d6c5b4a",
  "expiresIn": 900,
  "user": {
    "id": 5,
    "userName": "an.nguyen",
    "email": "an.nguyen@example.edu.vn",
    "fullName": "Nguyễn Văn An",
    "roles": [{"id": 2, "code": "manager", "name": "Quản lý người dùng"}]
  }
}
```

**Tất cả lỗi có thể xảy ra**

| Mã | HTTP | error.code | Khi nào |
|---|---|---|---|
| 1 | 400 | `VALIDATION_FAILED` | Thiếu email/password, sai định dạng email |
| 2 | 401 | `INVALID_CREDENTIALS` | Sai email hoặc sai mật khẩu (thông báo chung, không phân biệt, chống user enumeration) |
| 3 | 401 | `ACCOUNT_LOCKED` | Tài khoản bị khóa (`isActive = false`, BR-09) |
| 4 | 429 | `LOGIN_RATE_LIMITED` | Sai quá 5 lần trong 15 phút; kèm `Retry-After: <giây còn lại>` |
| 5 | 429 | `RATE_LIMITED` | Quá 20 request/phút/IP trên endpoint này |
| 6 | 500 | `INTERNAL_ERROR` | Lỗi hệ thống; body chỉ có `requestId` |

Mọi đăng nhập thất bại đều ghi audit log `AUTH_LOGIN_FAILED` (BR-08); thành công ghi `AUTH_LOGIN`.

### E2. Danh sách người dùng, lọc + phân trang `GET /users`

**Request**

```http
GET /users?q=an&status=active&roleId=2&createdFrom=2026-09-01&createdTo=2026-12-01&sort=-createdAt&page=2&limit=20 HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

- `q`: tìm theo tên hoặc email (LIKE, không phân biệt hoa thường).
- `status`: `active` | `locked`. `roleId`: lọc theo vai trò. `createdFrom/createdTo`: ISO date.
- `sort`: trường bất kỳ trong `{userName, email, fullName, createdAt, lastLoginAt}`, prefix `-` là giảm dần.

**Response 200**

```json
{
  "data": [
    {"id": 5, "userName": "an.nguyen", "email": "an.nguyen@example.edu.vn",
     "fullName": "Nguyễn Văn An", "isActive": true,
     "roles": [{"id": 2, "code": "manager"}],
     "createdAt": "2026-10-21T08:07:00Z"}
  ],
  "meta": {"page": 2, "limit": 20, "total": 53412, "totalPages": 2671}
}
```

**Tất cả lỗi**

| HTTP | error.code | Khi nào |
|---|---|---|
| 401 | `UNAUTHENTICATED` | Thiếu/không hợp lệ/hết hạn token |
| 403 | `FORBIDDEN` | Không có `user:read` |
| 400 | `VALIDATION_FAILED` | `status` không hợp lệ, `roleId` không phải số, `limit > 100`, `createdFrom > createdTo` |
| 429 | `RATE_LIMITED` | Quá hạn mức chung, kèm `Retry-After` |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống |

### E3. Tạo người dùng `POST /users`

**Request**

```http
POST /users HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Content-Type: application/json

{
  "userName": "cuong.le",
  "email": "cuong.le@example.edu.vn",
  "password": "MatKhau!Manh2026",
  "fullName": "Lê Văn Cường",
  "phone": "0901234567",
  "roleIds": [4]
}
```

- Server validate: email duy nhất (BR-01), mật khẩu tối thiểu 12 ký tự có chữ hoa/ch thường/số, `roleIds` phải tồn tại và người tạo chỉ gán được vai trò thỏa BR-02.
- Mật khẩu được băm bcrypt trước khi lưu; không bao giờ lưu/gửi lại dạng gốc.

**Response 201** + header `Location: /users/101`

```json
{
  "id": 101,
  "userName": "cuong.le",
  "email": "cuong.le@example.edu.vn",
  "fullName": "Lê Văn Cường",
  "phone": "0901234567",
  "isActive": true,
  "roles": [{"id": 4, "code": "member"}],
  "createdAt": "2026-12-01T09:30:00Z"
}
```

**Tất cả lỗi**

| HTTP | error.code | Khi nào |
|---|---|---|
| 400 | `VALIDATION_FAILED` | Thiếu trường bắt buộc, email sai định dạng, mật khẩu yếu, `userName` rỗng |
| 401 | `UNAUTHENTICATED` | Token thiếu/hết hạn |
| 403 | `FORBIDDEN` | Không có `user:create` |
| 403 | `ROLE_ASSIGNMENT_FORBIDDEN` | `roleIds` chứa vai trò có quyền không thuộc tập quyền của người tạo (BR-02) |
| 409 | `EMAIL_TAKEN` | Email đã tồn tại (BR-01) |
| 409 | `USERNAME_TAKEN` | `userName` đã tồn tại |
| 429 | `RATE_LIMITED` | Quá hạn mức |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống |

Ghi audit log `USER_CREATED` (BR-08).

### E4. Gán vai trò cho người dùng `POST /users/{id}/roles`

**Request**

```http
POST /users/5/roles HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Content-Type: application/json

{"roleId": 3}
```

**Response 201**

```json
{
  "userId": 5,
  "roleId": 3,
  "role": {"id": 3, "code": "auditor", "name": "Kiểm toán viên"},
  "assignedBy": 5,
  "assignedAt": "2026-12-01T09:31:00Z"
}
```

**Tất cả lỗi**

| HTTP | error.code | Khi nào |
|---|---|---|
| 400 | `VALIDATION_FAILED` | Thiếu `roleId`, không phải số nguyên |
| 401 | `UNAUTHENTICATED` | Token thiếu/hết hạn |
| 403 | `FORBIDDEN` | Không có `user:assign_role` |
| 403 | `ROLE_ASSIGNMENT_FORBIDDEN` | Gán vai trò Admin (chỉ Admin được gán), hoặc tập quyền vai trò không phải tập con quyền của người gán (BR-02) |
| 404 | `USER_NOT_FOUND` | Không có user `{id}` |
| 404 | `ROLE_NOT_FOUND` | Không có role `roleId` |
| 409 | `ROLE_ALREADY_ASSIGNED` | User đã có vai trò này |
| 429 | `RATE_LIMITED` | Quá hạn mức |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống |

Ghi audit log `ROLE_ASSIGNED`; tăng `perms_version` (BR-07) để user nhận quyền ngay lần verify sau.

### E5. Cập nhật quyền của vai trò `PUT /roles/{id}/permissions`

Thay thế toàn bộ tập quyền của vai trò (PUT = thay thế biểu diễn; tập quyền là một biểu diễn đầy đủ). Vai trò hệ thống bị chặn (BR-05). Người thực hiện chỉ có thể cấp quyền mình đang có (BR-02).

**Request**

```http
PUT /roles/3/permissions HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Content-Type: application/json

{"permissions": ["user:read", "audit:read"]}
```

**Response 200**

```json
{
  "roleId": 3,
  "code": "auditor",
  "isSystem": true,
  "permissions": ["user:read", "audit:read"],
  "updatedBy": 1,
  "updatedAt": "2026-12-01T09:32:00Z"
}
```

**Tất cả lỗi**

| HTTP | error.code | Khi nào |
|---|---|---|
| 400 | `VALIDATION_FAILED` | Thiếu `permissions`, phần tử không phải chuỗi, không nằm trong danh mục quyền |
| 401 | `UNAUTHENTICATED` | Token thiếu/hết hạn |
| 403 | `FORBIDDEN` | Không có `role:manage` |
| 403 | `SYSTEM_ROLE_IMMUTABLE` | Vai trò là role hệ thống (BR-05) |
| 403 | `PERMISSION_ESCALATION` | Cấp quyền mà bản thân người thực hiện không có (BR-02) |
| 404 | `ROLE_NOT_FOUND` | Không có vai trò `{id}` |
| 409 | `LAST_SUPER_ADMIN` | Thay đổi làm mất quyền của admin tối cao đang hoạt động cuối cùng (BR-04) |
| 429 | `RATE_LIMITED` | Quá hạn mức |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống |

Ghi audit log `ROLE_PERMISSIONS_UPDATED`; tăng `perms_version` (BR-07).

### E6. Xóa vai trò `DELETE /roles/{id}`

**Request**

```http
DELETE /roles/3 HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

**Response 204** (không có body)

**Tất cả lỗi**

| HTTP | error.code | Khi nào |
|---|---|---|
| 401 | `UNAUTHENTICATED` | Token thiếu/hết hạn |
| 403 | `FORBIDDEN` | Không có `role:manage` |
| 403 | `SYSTEM_ROLE_IMMUTABLE` | Vai trò hệ thống không xóa được (BR-05) |
| 404 | `ROLE_NOT_FOUND` | Không có vai trò `{id}` |
| 409 | `ROLE_IN_USE` | Vai trò đang được gán cho ít nhất một người dùng (BR-06); details kèm số user |
| 409 | `LAST_SUPER_ADMIN` | Xóa vai trò làm mất admin tối cao đang hoạt động cuối cùng (BR-04) |
| 429 | `RATE_LIMITED` | Quá hạn mức |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống |

Xóa thành công ghi audit log `ROLE_DELETED`; role bị xóa không được hard-delete khỏi `audit_logs`, log giữ `targetId` + snapshot tên role.

### E7. Cập nhật một phần người dùng `PATCH /users/{id}`

**Request** (chỉ gửi trường cần đổi)

```http
PATCH /users/5 HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Content-Type: application/json

{"fullName": "Nguyễn Văn An (mới)", "phone": "0987654321"}
```

- Chỉ nhận whitelist: `fullName`, `phone`, `isActive`, `email`. Người có `user:update` sửa được `isActive`, `email`; đổi `password` phải qua endpoint riêng, không nhận qua PATCH.
- Trường không gửi giữ nguyên, không null hóa.

**Response 200**

```json
{
  "id": 5, "userName": "an.nguyen", "email": "an.nguyen@example.edu.vn",
  "fullName": "Nguyễn Văn An (mới)", "phone": "0987654321",
  "isActive": true, "createdAt": "2026-10-21T08:07:00Z"
}
```

**Tất cả lỗi**

| HTTP | error.code | Khi nào |
|---|---|---|
| 400 | `VALIDATION_FAILED` | Trường không nằm trong whitelist, `phone` sai định dạng, body rỗng |
| 401 | `UNAUTHENTICATED` | Token thiếu/hết hạn |
| 403 | `FORBIDDEN` | Không có `user:update` |
| 404 | `USER_NOT_FOUND` | Không có user `{id}` |
| 409 | `EMAIL_TAKEN` | Đổi `email` sang email đã tồn tại (BR-01) |
| 409 | `LAST_SUPER_ADMIN` | `isActive: false` lên chính mình hoặc admin hoạt động cuối (BR-03/BR-04) |
| 429 | `RATE_LIMITED` | Quá hạn mức |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống |

Ghi audit log `USER_UPDATED` kèm danh sách trường thay đổi (giá trị cũ/mới, trừ mật khẩu).

### E8. Xóa người dùng `DELETE /users/{id}`

**Request**

```http
DELETE /users/101 HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

**Response 204** (không có body)

**Tất cả lỗi**

| HTTP | error.code | Khi nào |
|---|---|---|
| 401 | `UNAUTHENTICATED` | Token thiếu/hết hạn |
| 403 | `FORBIDDEN` | Không có `user:delete` |
| 404 | `USER_NOT_FOUND` | Không có user `{id}` (hoặc đã xóa trước đó) |
| 409 | `SELF_DELETE_FORBIDDEN` | Xóa chính mình (BR-03) |
| 409 | `LAST_SUPER_ADMIN` | Xóa admin tối cao đang hoạt động cuối cùng (BR-04) |
| 429 | `RATE_LIMITED` | Quá hạn mức |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống |

Xóa là soft delete (`deletedAt`), token của user bị thu hồi ngay (BR-07); ghi audit log `USER_DELETED`.

### E9. Khóa / mở khóa người dùng `POST /users/{id}/lock` và `DELETE /users/{id}/lock`

**Request (khóa)**

```http
POST /users/101/lock HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Content-Type: application/json

{"reason": "Rời tổ chức"}
```

**Response 200**

```json
{"id": 101, "isActive": false, "lockedBy": 5, "lockedAt": "2026-12-01T09:33:00Z", "reason": "Rời tổ chức"}
```

**Request (mở khóa)**

```http
DELETE /users/101/lock HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

**Response 200**

```json
{"id": 101, "isActive": true, "unlockedBy": 5, "unlockedAt": "2026-12-01T09:35:00Z"}
```

**Tất cả lỗi (áp dụng cho cả hai)**

| HTTP | error.code | Khi nào |
|---|---|---|
| 400 | `VALIDATION_FAILED` | `reason` quá dài (>500 ký tự) |
| 401 | `UNAUTHENTICATED` | Token thiếu/hết hạn |
| 403 | `FORBIDDEN` | Không có `user:lock` |
| 404 | `USER_NOT_FOUND` | Không có user `{id}` |
| 409 | `SELF_LOCK_FORBIDDEN` | Tự khóa chính mình (BR-03) |
| 409 | `LAST_SUPER_ADMIN` | Khóa admin tối cao đang hoạt động cuối cùng (BR-04) |
| 409 | `ALREADY_IN_STATE` | Khóa khi đã khóa / mở khi đang hoạt động |
| 429 | `RATE_LIMITED` | Quá hạn mức |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống |

Khóa thành công thu hồi ngay access + refresh token của user đó (BR-07, BR-09); ghi audit log `USER_LOCKED` / `USER_UNLOCKED`.

### E10. Xem nhật ký kiểm toán `GET /audit-logs`

**Request**

```http
GET /audit-logs?actorId=5&action=USER_UPDATED&from=2026-11-01T00:00:00Z&to=2026-12-01T00:00:00Z&sort=-at&page=1&limit=50 HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

**Response 200**

```json
{
  "data": [
    {"id": 812345, "actor": {"id": 5, "userName": "an.nguyen"},
     "action": "USER_UPDATED", "targetType": "user", "targetId": "101",
     "detail": {"changed": ["fullName", "phone"]},
     "at": "2026-12-01T09:32:10Z"}
  ],
  "meta": {"page": 1, "limit": 50, "total": 2013882, "totalPages": 40278}
}
```

**Tất cả lỗi**

| HTTP | error.code | Khi nào |
|---|---|---|
| 400 | `VALIDATION_FAILED` | `action` không nằm trong danh mục hành động, khoảng thời gian không hợp lệ, `limit > 100` |
| 401 | `UNAUTHENTICATED` | Token thiếu/hết hạn |
| 403 | `FORBIDDEN` | Không có `audit:read` (Manager và Member không xem được) |
| 429 | `RATE_LIMITED` | Quá hạn mức (endpoint này giới hạn chặt: 60 request/phút) |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống |

Read-only, không ghi log cho việc đọc log (tránh vòng lặp log); dữ liệu cũ có thể chỉ truy vấn được qua keyset (`?after=<id>`) theo mục 2.5.

## 6. CORS, giới hạn tần suất, cache

### 6.1 CORS

Chỉ origin `https://admin.example.edu.vn` được gọi. Preflight được cache 1 giờ.

**Preflight request**

```http
OPTIONS /users/101 HTTP/1.1
Host: api.iam.example.edu.vn
Origin: https://admin.example.edu.vn
Access-Control-Request-Method: DELETE
Access-Control-Request-Headers: authorization, content-type
```

**Preflight response**

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://admin.example.edu.vn
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS
Access-Control-Allow-Headers: Authorization, Content-Type, X-Request-Id
Access-Control-Max-Age: 3600
Vary: Origin
```

- Không dùng `Access-Control-Allow-Origin: *` vì API dùng Bearer token trong header và có thể thêm credentials sau này.
- Request thật kèm header `Origin`; server echo lại đúng origin nếu nằm trong allowlist, ngược lại không gắn header CORS nào (trình duyệt tự chặn).
- Method PUT/PATCH/DELETE được khai báo đầy đủ, khắc phục lỗi "chuyển sang GET/POST để né CORS" của nhóm 7.

### 6.2 Giới hạn tần suất

| Phạm vi | Hạn mức | Khi vượt |
|---|---|---|
| `POST /auth/login` | 20 req/phút/IP, 5 lần sai/15 phút/(email, IP) | 429 + `Retry-After` |
| `POST /auth/refresh` | 30 req/phút/token | 429 + `Retry-After` |
| API đọc chung | 300 req/phút/user | 429 |
| API ghi | 60 req/phút/user | 429 |
| `GET /audit-logs` | 60 req/phút/user | 429 |

Response 429:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 42
X-RateLimit-Limit: 300
X-RateLimit-Remaining: 0

{"error": {"code": "RATE_LIMITED", "message": "Bạn đã gửi quá nhiều yêu cầu. Thử lại sau 42 giây.", "requestId": "..."}}
```

Frontend đọc `Retry-After` để chờ rồi thử lại, hiện toast chờ thay vì báo lỗi cứng.

### 6.3 Cache

- Response GET kèm header cache: `Cache-Control: private, max-age=60` cho danh mục ít đổi (`GET /permissions`), `private, no-store` cho dữ liệu người dùng và audit log (nhạy cảm, thay đổi liên tục).
- ETag cho `GET /users/{id}`, `GET /roles/{id}`: client gửi `If-None-Match`, không đổi trả `304` để tiết kiệm băng thông.
- Danh sách có phân trang chỉ cache ở client trong một khoảng ngắn; `no-store` trên CDN vì dữ liệu cá nhân (dùng `private`).
- Mọi response xác thực (`Authorization` header) mặc định không được cache chia sẻ: `Cache-Control: private`.
