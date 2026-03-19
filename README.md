# kho-hsba-nextjs
# Tài Liệu Thuyết Minh Dự Án Hệ Thống Quản Lý HSBA

Dự án Nexus HSBA là một nền tảng quản lý Hồ sơ bệnh án (HSBA) hiện đại, được thiết kế để số hóa quy trình lưu trữ, mượn trả và giám định hồ sơ tại các bệnh viện.

---

## 1. Kiến Trúc & Giao Diện Tổng Thể
Hệ thống sử dụng ngôn ngữ thiết kế **Modern SaaS**, tập trung vào trải nghiệm người dùng cao cấp:
- **Dashboard Trung tâm**: Cung cấp cái nhìn toàn cảnh về tình trạng hồ sơ, các chỉ số vận hành và cảnh báo bảo mật.
- **Dark Mode & Responsive**: Hỗ trợ đầy đủ chế độ tối và hiển thị tốt trên nhiều thiết bị.
- **An toàn & Bảo mật**: Phân quyền dựa trên vai trò (RBAC), kiểm soát truy cập nghiêm ngặt.

---

## 2. Các Phân Hệ Tính Năng Chính

### A. Quản Lý Vận Hành (Dashboard & Kho)
**Sơ đồ quy trình xuất kho:**

```mermaid
graph TD
    Start((Bệnh nhân ra viện)) --> Step1[Tổng hợp dữ liệu bệnh án]
    Step1 --> Step2[Tạo file BA_2026_0001.pdf]
    Step2 --> Step3[Ký số hồ sơ PDF]
    Step3 --> Step4[Upload PDF lên FPT Cloud Storage]
    Step4 --> Step5[Tạo file BA_2026_0001.xml chứa metadata + đường dẫn PDF]
    Step5 --> Output[Hoàn tất xuất hồ sơ]

    subgraph "Hệ thống HIS / EMR"
        Step1
        Step2
        Step3
        Step5
    end

    subgraph "FPT Cloud Storage"
        Step4
    end
```

**Sơ đồ quy trình tra cứu hồ sơ lưu kho:**

```mermaid
graph TD
    Start((Tra cứu hồ sơ)) --> Step1[Tìm hồ sơ trong hệ thống]
    Step1 --> Step2[Đọc file XML]
    Step2 --> Step3[Lấy đường dẫn PDF]
    Step3 --> Step4[Truy xuất PDF từ FPT Cloud]
    Step4 --> Step5[Hiển thị hồ sơ bệnh án]
```
// Api view pdf từ backend https://server/api/document/view?id=BA_2026_0001
### B. Quy Trình Mượn Trả Hồ Sơ (Chi tiết Đơn 1, 2, 3)
Hệ thống quản lý việc mượn HSBA thông qua 3 loại phiếu chuyên biệt:
- **Đơn 1 (Mượn xem thông tin)**: Áp dụng cho bác sĩ mượn 1 bộ. Yêu cầu thời gian trả cụ thể. Chữ ký: BS mượn, Người nhận, Người giao.
- **Đơn 2 (Nghiên cứu khoa học)**: Cần ý kiến đồng ý của Trưởng khoa và Trưởng phòng KHTH. Chữ ký: Người mượn, Trưởng khoa, KHTH.
- **Đơn 3 (Mượn số lượng lớn)**: Thường dành cho Khoa Dược. Cần ý kiến đồng ý của Ban KHTH. Chữ ký: Người mượn, Ban KHTH.

**Sơ đồ quy trình Duyệt Đơn (1, 2, 3):**

```mermaid
graph TD
    Start([Bắt đầu]) --> Type{Chọn loại đơn}
    
    Type -- "Đơn 1"  --> SignD1[Người mượn ký ]
    SignD1 --> Grant1[BS mượn + Người nhận + Người giao ký]
    Grant1 --> Grant2[Cấp quyền xem HSBA]
    
    Type -- "Đơn 2" --> SignD2[Người mượn ký]
    SignD2 --> Boss[Trưởng khoa Duyệt & Ký]
    Boss --> KHTH[Ban KHTH Duyệt & Ký]
    KHTH --> Grant2[Cấp quyền xem HSBA]
    
    Type -- "Đơn 3" --> SignD3[Người mượn ký]
    SignD3 --> KHTH3[Ban KHTH Duyệt & Ký]
    KHTH3 --> Grant3[Cấp quyền xem HSBA]
    
    Grant1 --> Exp{Hết hạn?}
    Grant2 --> Exp
    Grant3 --> Exp
    Exp -- Có --> Revoke[Thu hồi quyền xem]
    Revoke --> End([Kết thúc])
```

### C. Giám Định BHXH
Phục vụ công tác thanh quyết toán với Bảo hiểm xã hội:
- **Quản lý theo đợt**: Gom nhóm hồ sơ cần giám định theo từng đợt công tác (ví dụ: Giám định quý 4).
- **Trình xem hồ sơ**: Cho phép xem trực tiếp các file tóm tắt bệnh án (PDF/Ảnh) trên trình duyệt.
- **Khóa đợt bảo mật**: Ngăn chặn thay đổi dữ liệu sau khi quá trình giám định kết thúc.

### D. Quản Trị Hệ Thống
- **Phân loại Tài khoản**: Bác sĩ/Điều dưỡng/Dược (Lập đơn), Trưởng khoa (Duyệt/Ký số), Ban KHTH (Duyệt), BHXH (Khách xem), Người dùng (Xem hồ sơ cá nhân qua CCCD).

---

## 3. Quy Trình Nghiệp Vụ Toàn Diện (Full Workflow)

Quy trình vận hành từ lúc hồ sơ được lưu kho đến khi bàn giao giám định:

```mermaid
graph TD
    Start((Bắt đầu)) --> Archive[Hồ sơ từ khoa -> Lưu kho]
    Archive --> Warehouse[Quản lý tại Kho lưu trữ]
    
    subgraph "Quy trình Mượn trả"
    Warehouse --> Borrow[Tạo phiếu mượn]
    Borrow --> Approve[Phê duyệt & Ký số]
    Approve --> Access[Cấp quyền xem HSBA]
    Access --> Return[Hoàn trả/Hết hạn]
    end
    
    subgraph "Quy trình Giám định"
    Warehouse --> Batch[Tạo đợt giám định BHXH]
    Batch --> Filter[Lọc & Gán hồ sơ vào đợt]
    Filter --> Review[Giám định viên kiểm tra]
    Review --> Lock[Khóa đợt & Xuất báo cáo]
    end
    
    Return --> End((Kết thúc))
    Lock --> End
```

---

## 4. Giao Diện & Thao Tác Hệ Thống
1.  **Chức năng Mượn hồ sơ**:
    -   *Tìm kiếm*: Theo thời gian, mã hồ sơ.
    -   *Danh sách đơn*: Hiển thị trạng thái (Đã duyệt/Chưa duyệt/Hết hạn), Nút xem, Chỉnh sửa (chưa duyệt), Xóa.
    -   *Danh sách đơn*: Hiển thị trạng thái (Đã duyệt/Chưa duyệt/Hết hạn), Nút xem, Chỉnh sửa (chỉ cho phép khi chưa duyệt), Xóa.
    -   *Tạo đơn*: Biểu mẫu tùy biến theo 3 mẫu (Đơn 1, 2, 3).
2.  **Trình xem HSBA**: Chỉ hiển thị các hồ sơ đã được duyệt và trong thời hạn mượn. Tự động ẩn khi hết hạn.
3.  **Bảng Duyệt hồ sơ (Dành cho Quản lý)**:
    -   Danh sách yêu cầu chờ duyệt với thông tin: Người làm đơn, Loại đơn, Khoa yêu cầu.
    -   Tính năng: Nhập ý kiến nhận xét và ấn nút Duyệt/Từ chối.

---

## 4. Đặc Điểm Nổi Bật
1.  **Số hóa hoàn toàn**: Loại bỏ nhu cầu vận chuyển hồ sơ giấy, giảm thiểu rủi ro thất lạc.
2.  **Ký số CA**: Tích hợp các nhà cung cấp CA (Ban Cơ yếu, Viettel CA) để xác thực tính pháp lý của hồ sơ.
3.  **Tra cứu thông minh**: Tìm kiếm hồ sơ bằng mã vạch, mã liên kết hoặc thông tin bệnh nhân chỉ trong vài giây.
4.  **Minh bạch**: Lưu vết (Audit log) mọi thao tác của người dùng trên hệ thống.

---

## 5. Định Hướng Phát Triển
- Tích hợp AI để tự động phân loại và nhận diện sai sót trong hồ sơ.
- Kết nối trực tiếp với cổng thông tin giám định quốc gia của BHXH.
- Mở rộng cổng thông tin cho bệnh nhân xem hồ sơ cá nhân qua CCCD gắn chip.
