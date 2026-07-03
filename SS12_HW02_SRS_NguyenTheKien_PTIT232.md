# TÀI LIỆU ĐẶC TẢ PHẦN MỀM (SRS)
## Hệ thống mở tài khoản trực tuyến eKYC — ABC Bank

**Phiên bản:** 1.0  
**Người soạn:** Nguyễn Thế Kiên — PTIT232  
**Chuẩn:** IEEE 830

---

# PHẦN 1: INTRODUCTION (Giới thiệu chung)

## 1.1 Purpose (Mục đích tài liệu)

Tài liệu này đặc tả đầy đủ các yêu cầu chức năng và phi chức năng của hệ thống mở tài khoản trực tuyến eKYC cho ABC Bank. Tài liệu là cơ sở để đội Development phát triển và đội QA kiểm thử, đảm bảo sản phẩm đáp ứng mục tiêu "Zero manual operation".

## 1.2 Scope (Phạm vi hệ thống)

Hệ thống eKYC cho phép khách hàng mở tài khoản ngân hàng hoàn toàn trực tuyến qua app di động, bao gồm: đăng ký thông tin, chụp và đọc CCCD (OCR), xác thực khuôn mặt (Liveness check), đối chiếu dữ liệu quốc gia, và cấp số tài khoản tự động. Không bao gồm các nghiệp vụ giao dịch tài chính sau khi mở tài khoản.

## 1.3 Definitions & Acronyms (Thuật ngữ)

| Thuật ngữ | Định nghĩa |
|---|---|
| **eKYC** | Electronic Know Your Customer — định danh khách hàng điện tử |
| **OCR** | Optical Character Recognition — nhận dạng ký tự quang học để đọc CCCD |
| **Liveness Check** | Kiểm tra người thật (chống ảnh, video, mặt nạ giả mạo) |
| **Face Matching** | Đối chiếu khuôn mặt live với ảnh trên CCCD |
| **CCCD** | Căn cước công dân (gắn chip) |
| **C06** | Cục Cảnh sát QLHC về TTXH — cơ sở dữ liệu quốc gia về dân cư |
| **Core Banking** | Hệ thống lõi ngân hàng, quản lý tài khoản |

---

# PHẦN 2: OVERALL DESCRIPTION (Mô tả tổng quan)

## 2.1 Product Perspective (Góc nhìn sản phẩm)

Hệ thống eKYC là một module tích hợp trong app ngân hàng số ABC Bank, kết nối với: hệ thống OCR/AI nhận diện, Core Banking (cấp tài khoản), và API C06 (đối chiếu dữ liệu quốc gia). Đây là điểm chạm đầu tiên của khách hàng với ngân hàng.

## 2.2 User Classes and Characteristics (Đặc điểm người dùng)

| Nhóm người dùng | Đặc điểm |
|---|---|
| **Khách hàng cá nhân** | Đủ 18 tuổi, có CCCD gắn chip, dùng smartphone có camera |
| **Giao dịch viên** | Nhân viên ngân hàng, chỉ review hồ sơ nghi ngờ (fallback) |
| **Quản trị viên hệ thống** | Cấu hình ngưỡng duyệt, giám sát hệ thống |

## 2.3 Constraints (Giới hạn)

- **Pháp lý:** Tuân thủ Thông tư 16/2020/TT-NHNN về eKYC và Luật An ninh mạng.
- **Công nghệ:** Phụ thuộc chất lượng camera thiết bị, kết nối mạng ổn định.
- **Tích hợp:** Bắt buộc kết nối API với cơ sở dữ liệu C06.

---

# PHẦN 3: SPECIFIC FUNCTIONAL REQUIREMENTS

## Module 1: Đăng ký tài khoản

| Mã | Yêu cầu | Input | Output |
|---|---|---|---|
| FR-01.1 | Nhập thông tin cơ bản | Họ tên, SĐT, email | Form hợp lệ |
| FR-01.2 | Xác thực OTP qua SĐT | Mã OTP 6 số | Xác thực thành công/thất bại |

## Module 2: Upload & Đọc CCCD (OCR)

| Mã | Yêu cầu | Input | Output |
|---|---|---|---|
| FR-02.1 | Chụp ảnh 2 mặt CCCD | Ảnh mặt trước + sau | Ảnh đạt chất lượng |
| FR-02.2 | OCR trích xuất thông tin | Ảnh CCCD | Số CCCD, họ tên, ngày sinh, địa chỉ |
| FR-02.3 | Xử lý lỗi ảnh mờ | Ảnh không đạt | Yêu cầu chụp lại |

## Module 3: Xác thực khuôn mặt (Liveness)

| Mã | Yêu cầu | Input | Output |
|---|---|---|---|
| FR-03.1 | Quét khuôn mặt Liveness | Video khuôn mặt | Xác nhận người thật |
| FR-03.2 | Face Matching với CCCD | Ảnh live + ảnh CCCD | Điểm tương đồng (%) |
| FR-03.3 | Chống giả mạo | Ảnh/video giả | Từ chối, cảnh báo |

## Module 4: Kích hoạt tài khoản

| Mã | Yêu cầu | Input | Output |
|---|---|---|---|
| FR-04.1 | Đối chiếu dữ liệu C06 | Thông tin CCCD | Khớp/không khớp |
| FR-04.2 | Cấp số tài khoản tự động | Hồ sơ hợp lệ | Số tài khoản mới |
| FR-04.3 | Định tuyến hồ sơ nghi ngờ | Điểm 70-85% | Chuyển giao dịch viên |
| FR-04.4 | Thông báo kết quả | Số tài khoản | Push notification + email/SMS |

---

# PHẦN 4: NON-FUNCTIONAL REQUIREMENTS

## 4.1 Security (Bảo mật)

- **NFR-SEC-01:** Mã hóa dữ liệu CCCD và sinh trắc học bằng AES-256.
- **NFR-SEC-02:** Tuân thủ chuẩn PCI-DSS cho dữ liệu ngân hàng.
- **NFR-SEC-03:** Dữ liệu sinh trắc học không lưu dạng ảnh gốc, chỉ lưu vector đặc trưng đã mã hóa.

## 4.2 Performance (Hiệu năng)

- **NFR-PERF-01:** Toàn bộ luồng eKYC hoàn thành ≤ 3 phút.
- **NFR-PERF-02:** OCR + Face Matching ≤ 10 giây.
- **NFR-PERF-03:** API response time ≤ 500ms (P95).
- **NFR-PERF-04:** Xử lý ≥ 5,000 hồ sơ đồng thời giờ cao điểm.

## 4.3 Availability (Tính sẵn sàng)

- **NFR-AVAIL-01:** Uptime ≥ 99.9%, hoạt động 24/7.
- **NFR-AVAIL-02:** Có cơ chế failover khi 1 node chết.
- **NFR-AVAIL-03:** Recovery Time Objective (RTO) ≤ 15 phút khi sự cố.

---

# PHẦN 5: VISUAL DIAGRAM (Use Case Diagram)

```mermaid
graph TB
    subgraph "Hệ thống eKYC ABC Bank"
        UC1[Đăng ký thông tin + OTP]
        UC2[Chụp & OCR CCCD]
        UC3[Xác thực khuôn mặt Liveness]
        UC4[Đối chiếu dữ liệu C06]
        UC5[Cấp số tài khoản tự động]
        UC6[Review hồ sơ nghi ngờ]
        UC7[Nhận thông báo kết quả]
    end

    Customer[Khách hàng]
    EkycSystem[Hệ thống eKYC]
    CoreBanking[Core Banking]
    C06[Cơ sở dữ liệu C06]
    Reviewer[Giao dịch viên]

    Customer --> UC1
    Customer --> UC2
    Customer --> UC3
    Customer --> UC7

    UC2 --> EkycSystem
    UC3 --> EkycSystem
    UC4 --> EkycSystem
    EkycSystem --> C06
    UC5 --> CoreBanking
    UC6 --> Reviewer
```

> **Lưu ý:** Sơ đồ Mermaid trên cần render thành ảnh (qua mermaid.live) và chèn vào tài liệu PDF/DOCX khi nộp.
