# api-techcombank-iphone

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-iOS%20%7C%20Apple%20Shortcuts-blue.svg)](#)
[![Bank](https://img.shields.io/badge/Bank-Techcombank-red.svg)](#)

Giải pháp tự động bắt và đồng bộ biến động số dư **Techcombank** trực tiếp trên **iPhone** thông qua **Apple Shortcuts (Phím tắt)** — không cần server trung gian tốn tài nguyên, không cần treo tool giả lập 24/7, đẩy dữ liệu real-time về webhook/API của bạn chỉ trong vài giây.

---

## Mục lục

- [Giới thiệu & Bài toán](#giới-thiệu--bài-toán)
- [Điểm nổi bật](#điểm-nổi-bật)
- [Kiến trúc hoạt động](#kiến-trúc-hoạt-động)
- [Yêu cầu chuẩn bị](#yêu-cầu-chuẩn-bị)
- [Hướng dẫn thiết lập trên iPhone](#hướng-dẫn-thiết-lập-trên-iphone)
- [Định dạng dữ liệu Webhook (Payload)](#định-dạng-dữ-liệu-webhook-payload)
- [Ví dụ nhận dữ liệu phía Backend](#ví-dụ-nhận-dữ-liệu-phía-backend)
- [Lưu ý bảo mật & Vận hành ổn định](#lưu-ý-bảo-mật--vận-hành-ổn-định)
- [Giấy phép](#giấy-phép)

---
https://ibb.co/Tq7ZnTng
## Giới thiệu & Bài toán

Khi xây dựng bot bán hàng, hệ thống tự động kích hoạt dịch vụ hoặc công cụ quản lý thu chi cá nhân, nhu cầu phổ biến nhất là **nhận biết ngay lập tức khi tài khoản ngân hàng có biến động số dư**.

Các cách làm truyền thống thường gặp hạn chế:
- **Dùng cổng thanh toán / bên trung gian:** Mất phí duy trì hoặc phí theo giao dịch, phụ thuộc hạ tầng bên thứ ba.
- **Chạy script/giả lập polling liên tục:** Ngốn RAM/CPU máy tính hoặc VPS, dễ văng phiên đăng nhập và tốn công bảo trì.

**`api-techcombank-iphone`** tận dụng cơ chế **Tự động hóa theo thông báo (Notification Automation)** có sẵn trên iOS: mỗi khi app Techcombank gửi thông báo biến động số dư về iPhone, Phím tắt sẽ tự động đọc nội dung, chuẩn hóa dữ liệu và gửi `POST` request thẳng tới API đích của bạn.

---

## Điểm nổi bật

- **0 tài nguyên trung gian:** Không cần thuê thêm dịch vụ chuyển tiếp, không cần chạy worker nghe ngóng 24/7.
- **Tốc độ gần như tức thì:** Kích hoạt ngay tại thời điểm iPhone nhận push notification từ Techcombank.
- **Tự chủ hoàn toàn:** Dữ liệu đi thẳng từ thiết bị của bạn tới endpoint riêng, tự do tùy biến cấu trúc JSON và logic lọc giao dịch.
- **Dễ tích hợp:** Hoạt động tốt với mọi backend (Node.js, Python, PHP, Go), Google Apps Script, n8n, bot Zalo/Discord/Telegram...

---

## Kiến trúc hoạt động

```text
[Chuyển khoản Techcombank]
           │
           ▼
[Push Notification trên iPhone]
           │
           ▼
[Apple Shortcuts - Automation]
  ├── Đọc nội dung thông báo thô
  ├── Kiểm tra từ khóa biến động (+ / -)
  ├── Tách số tiền & nội dung chuyển khoản
  └── Gửi HTTP POST (JSON + API Key)
           │
           ▼
[Webhook / API Server của bạn]
  ├── Xác thực token / secret
  ├── Chống trùng lặp giao dịch
  └── Cập nhật đơn hàng / thông báo bot
