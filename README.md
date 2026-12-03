# DormHub Frontend



Giao diện của **DormHub — Hệ thống quản lý ký túc xá sinh viên**: React 19 + Vite 8, Tailwind CSS 4, shadcn/ui, dashboard biểu đồ (Recharts), chatbot AI và cấu hình deploy Vercel sẵn sàng.


---

## 1. Tính năng theo vai trò

**Khách (không cần đăng nhập)**

- Trang chủ giới thiệu ký túc xá, tra cứu danh sách phòng và xem chi tiết phòng trống

**Sinh viên (STUDENT)**

- Dashboard phòng đang ở (MyRoomDashboard), hồ sơ cá nhân
- Tìm phòng trống, đăng ký nội trú theo từng phòng (RoomFinder, RoomRegister)
- Hợp đồng của tôi + bản vẽ luồng ResidencePage; gia hạn hợp đồng, chuyển phòng, trả phòng — mỗi loại một trang yêu cầu riêng
- Hóa đơn và thanh toán: tạo mã QR, xem kết quả thanh toán (PaymentResult)
- Báo cáo sự cố bảo trì: tạo mới, xem chi tiết, theo dõi tiến xử lý
- Thông báo (đếm chưa đọc), chat trực tiếp với quản lý (ChatManager)

**Quản lý (MANAGER)**

- Dashboard tổng hợp biểu đồ (Recharts)
- Tòa nhà: danh sách + chi tiết; phòng: tạo/sửa/danh sách theo tòa
- Cư dân: danh sách sinh viên + chi tiết từng người
- Đăng ký nội trú: duyệt đơn (RegistrationList/Detail)
- Hợp đồng: danh sách dùng chung, chi tiết hợp đồng
- Tài chính: hóa đơn (tạo mới, danh sách, chi tiết), giao dịch Sepay (danh sách + chi tiết từng giao dịch)
- Bảo trì: xử lý sự cố; Thông báo: soạn gửi thông báo đến sinh viên (NotifyCreate)
- Chat với sinh viên (ChatList)

## 2. Bản đồ trang (routes thật từ `src/routes/pageMap.js`)

Guard phân quyền nằm ở `routes/`: `ProtectRoute` (chặn chưa đăng nhập), `AuthRoute` (đã đăng nhập thì khỏi vào trang login), `StudentRoomGate` (kiểm tra sinh viên đã có phòng).

### Khách & chung

| Đường dẫn | Trang |
|---|---|
| `/` | Trang chủ |
| `/rooms`, `/rooms/:id` | Danh sách phòng · Chi tiết phòng |
| `/login`, `/verify-email`, `/forgot-password`, `/reset-password` | Đăng nhập, xác thực OTP, quên/đặt lại mật khẩu |

### Sinh viên

| Đường dẫn | Trang |
|---|---|
| `/student` | Dashboard phòng của tôi |
| `/student/profile` | Hồ sơ cá nhân |
| `/student/rooms`, `/student/rooms/:id` | Tìm phòng · Chi tiết phòng |
| `/student/applications/new` | Đăng ký nội trú |
| `/student/residence`, `/student/room-contract` | Trang lưu trú / hợp đồng |
| `/student/contracts`, `/student/invoices`, `/student/invoices/:id` | Hợp đồng · Hóa đơn (dùng chung với manager) |
| `/student/contracts/:contractId/renewal` | Gửi yêu cầu gia hạn |
| `/student/room-transfer-requests/new`, `/student/checkout-requests/new` | Yêu cầu chuyển phòng · Trả phòng |
| `/student/maintenance`, `/student/maintenance/new`, `/student/maintenance/:id` | Bảo trì: danh sách · tạo · chi tiết |
| `/student/invoices/:id/payments` → `/student/payment-result` | Thanh toán QR · Kết quả |
| `/student/notifications`, `/student/chat` | Thông báo · Chat với quản lý |

### Quản lý

| Đường dẫn | Trang |
|---|---|
| `/manager` | Dashboard |
| `/manager/buildings`, `/manager/buildings/:id` | Tòa nhà: danh sách · chi tiết |
| `/manager/rooms`, `/manager/rooms/list`, `/manager/rooms/new`, `/manager/rooms/:id/edit` | Phòng: nhóm trang · danh sách · tạo · sửa |
| `/manager/residents`, `/manager/residents/:id` | Cư dân: danh sách · chi tiết |
| `/manager/applications`, `/manager/applications/:id` | Duyệt đăng ký nội trú |
| `/manager/contracts`, `/manager/contracts/list`, `/manager/contracts/:id` | Hợp đồng |
| `/manager/finance` | Nhóm trang tài chính (hóa đơn, Sepay) |
| `/manager/invoices`, `/manager/invoices/new`, `/manager/invoices/:id` | Hóa đơn: danh sách · tạo · chi tiết |
| `/manager/sepay`, `/manager/sepay/:id` | Giao dịch Sepay: danh sách · chi tiết |
| `/manager/maintenance`, `/manager/maintenance/list`, `/manager/maintenance/new` | Bảo trì |
| `/manager/notifications` → `/send-to-students` | Soạn và gửi thông báo |
| `/manager/chat` | Chat với sinh viên |

## 3. Công nghệ

| Thành phần | Công nghệ |
|---|---|
| Framework UI | React 19 + Vite 8 |
| Style | Tailwind CSS 4 (`@tailwindcss/vite`), shadcn/ui (Base UI), `tw-animate-css`, Motion (animation) |
| Điều hướng | React Router DOM 7 + guard routes (`ProtectRoute`, `AuthRoute`, `StudentRoomGate`) |
| Biểu đồ | Recharts 3 |
| UX khác | Sonner (toast), Lucide icons, Day.js, Marked (render markdown) |
| AI | Chatbot gọi API tương thích OpenAI qua proxy `/ai-proxy` |

## 4. Yêu cầu môi trường

- **Node.js ≥ 20.19** (Vite 8 yêu cầu) và npm 10+
- Backend DormHub đang chạy (mặc định `http://localhost:8080`)
## 5. Cài đặt và chạy

```bash
npm install          # cài dependencies
cp .env.example .env # tạo file môi trường (xem bảng dưới)
npm run dev          # chạy dev server tại http://localhost:5173
```

### Biến môi trường (`.env`)

| Biến | Mặc định | Ý nghĩa |
|---|---|---|
| `VITE_API_BASE_URL` | `http://localhost:8080/api/v1` | Địa chỉ REST API backend |
| `VITE_ENABLE_DEMO` | `false` | Bật dữ liệu demo trong bản production build (dev server luôn có demo) |
| `VITE_AI_BASE_URL` | `/ai-proxy/v1` | Cơ sở URL chatbot AI — đi qua proxy của Vite/Vercel để tránh CORS |
| `VITE_AI_API_KEY` | — | API key Groq (chỉ đặt trong `.env` local; **không** commit key) |
| `VITE_AI_MODEL` | `openai/gpt-oss-120b` | Model cho chatbot |

> ⚠️ Biến `VITE_*` được nhúng vào bundle JavaScript — mọi người dùng trang web đều nhìn thấy. Đừng bao giờ đặt secret thật trong biến `VITE_*`; API key AI nên chuyển sang proxy backend nếu dùng thật.

## 6. Chatbot AI qua proxy

Lượt gọi AI đi qua đường dẫn `/ai-proxy` để tránh lỗi CORS và giấu URL gốc:

- **Dev**: Vite proxy trong `vite.config.js` — `/ai-proxy` → `https://api.groq.com/openai`
- **Production (Vercel)**: rewrite trong `vercel.json` — `/ai-proxy/:path*` → `https://api.groq.com/openai/:path*`

Chỉ cần đặt `VITE_AI_API_KEY` là chatbot hoạt động; không đặt thì các tính năng khác vẫn chạy bình thường.

## 7. Scripts

| Lệnh | Công dụng |
|---|---|
| `npm run dev` | Dev server với hot-reload (cổng 5173) |
| `npm run build` | Build production vào `dist/` |
| `npm run preview` | Chạy thử bản build production |
| `npm run lint` | Kiểm tra ESLint toàn bộ mã nguồn |

## 8. Cấu trúc thư mục `src/`

```
src/
├── api/          # Định nghĩa gọi REST API (khớp bảng endpoint trong README backend)
├── assets/       # Hình ảnh, font (@fontsource-variable/geist)
├── components/   # Component dùng chung (shadcn/ui + UI riêng)
├── constants/    # Hằng số, cấu hình tĩnh
├── context/      # React Context: AuthContext, studentRoomContext
├── docs/         # Tài liệu nội bộ
├── hooks/        # Custom hooks
├── layouts/      # Bố cục trang (guest / manager / student / auth)
├── lib/          # Tiện ích thư viện (fetch client, helpers, tailwind-merge)
├── pages/        # Trang theo vai trò: Auth/, Guest/, Manager/, Student/, shared/
├── routes/       # AppRoutes, ProtectRoute, AuthRoute, StudentRoomGate, pageMap
├── services/     # Logic gọi dữ liệu và chuyển đổi
├── utils/        # Hàm tiện ích
├── App.jsx       # Khớp route gốc
└── main.jsx      # Điểm khởi động
```

Các trang dùng chung (`pages/shared/`): hợp đồng, hóa đơn, bảo trì — cả hai vai trò dùng chung component, phân biệt theo quyền backend trả về.




Đồ án môn học **Lập trình WWW (Java)**. 
Link demo: [https://dorm-hub-s8y9.vercel.app/](https://dormhub-production-dbc6321f.up.railway.app/)
