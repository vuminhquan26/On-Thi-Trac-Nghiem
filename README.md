# Personal Quiz App – Phần mềm Ôn Thi Trắc Nghiệm

<p align="center">
  <i>Ứng dụng Desktop hỗ trợ ôn tập và làm bài thi trắc nghiệm offline, được thiết kế dành cho sinh viên với giao diện trực quan, thao tác đơn giản và khả năng lưu trữ dữ liệu trực tiếp trên máy tính cá nhân.</i>
</p>

---

## Mục lục

- [Giới thiệu](#-giới-thiệu)
- [Tải xuống và cài đặt](#-tải-xuống-và-cài-đặt)
- [Tính năng chính](#-tính-năng-chính)
- [Hướng dẫn sử dụng](#-hướng-dẫn-sử-dụng)
- [Video hướng dẫn và Demo](#-video-hướng-dẫn-và-demo)
- [Công nghệ sử dụng](#-công-nghệ-sử-dụng)
- [Cấu trúc dữ liệu](#-cấu-trúc-dữ-liệu)
- [Dành cho nhà phát triển](#-dành-cho-nhà-phát-triển)
- [Tác giả](#-tác-giả)

---

## Giới thiệu

**Personal Quiz App** là phần mềm Desktop hỗ trợ quản lý ngân hàng câu hỏi và tổ chức các phiên ôn thi trắc nghiệm trên máy tính cá nhân.

Ứng dụng được phát triển nhằm giúp sinh viên chủ động xây dựng bộ câu hỏi, luyện tập kiến thức và đánh giá kết quả học tập mà không cần phụ thuộc vào kết nối Internet.

**Mục tiêu của dự án:**

- Tạo và quản lý ngân hàng câu hỏi theo từng môn học.
- Tổ chức câu hỏi thành các bộ đề riêng biệt.
- Mô phỏng quá trình làm bài thi trắc nghiệm.
- Tự động chấm điểm và lưu trữ kết quả.
- Sao lưu và phục hồi dữ liệu thuận tiện.

---

## Tải xuống và cài đặt

<badge color="success">Stable Release</badge> **Phiên bản hiện tại: v1.0.0**

<row align="center" gap={2}>
  <icon name="monitor" size="xl"/>
  **Nền tảng:** Windows
</row>

<box border radius="lg" padding={3} gap={2}>
  <row align="center">
    <icon name="download" size="2xl"/>
    **Personal Quiz App Setup 1.0.0**
    <spacer/>
    <badge color="success">v1.0.0</badge>
  </row>
  Tải bộ cài đặt ứng dụng dành cho Windows.

  [Tải xuống Personal Quiz App Setup 1.0.0.exe](https://github.com/vuminhquan26/On-Thi-Trac-Nghiem/releases/download/v1.0.0/On.Thi.Trac.Nghiem.Setup.1.0.0.exe)
</box>

### Các bước cài đặt

1. Tải file cài đặt từ liên kết phía trên.
2. Nhấn đúp chuột vào file `.exe` vừa tải.
3. Thực hiện các bước cài đặt theo hướng dẫn.
4. Sau khi hoàn tất, khởi chạy ứng dụng từ biểu tượng Desktop hoặc Start Menu.

---

## Tính năng chính

### 1. Hoạt động Offline

- Không yêu cầu kết nối Internet trong quá trình sử dụng các chức năng cốt lõi.
- Lưu trữ câu hỏi, đáp án và dữ liệu làm bài trực tiếp trên máy tính.
- Sử dụng IndexedDB thông qua thư viện Dexie.js.
- Không cần máy chủ Backend riêng để vận hành ứng dụng.

### 2. Quản lý môn học và ngân hàng câu hỏi

Tổ chức dữ liệu theo cấu trúc phân cấp:

**Môn học → Bộ câu hỏi → Câu hỏi → Đáp án**

- Tạo và quản lý nhiều môn học.
- Hỗ trợ thêm mô tả cho từng môn học.
- Tạo nhiều bộ câu hỏi trong cùng một môn.
- Biên soạn nội dung câu hỏi và các phương án trả lời.
- Đánh dấu đáp án chính xác cho từng câu hỏi.

### 3. Trộn đề thi ngẫu nhiên

- Tự động xáo trộn thứ tự câu hỏi khi bắt đầu phiên thi.
- Xáo trộn thứ tự các phương án trả lời A, B, C, D.
- Tạo thứ tự câu hỏi và đáp án khác nhau giữa các phiên làm bài.

### 4. Chấm điểm tự động

- Tự động đối chiếu câu trả lời với đáp án chính xác.
- Tính toán kết quả sau khi nộp bài.
- Hiển thị kết quả làm bài ngay sau khi hoàn thành phiên thi.

### 5. Sao lưu và phục hồi dữ liệu

Hỗ trợ xuất và nhập dữ liệu thông qua định dạng JSON.

**Backup (Xuất dữ liệu):**
- Xuất dữ liệu ứng dụng thành file `.json`.
- Hỗ trợ lưu trữ bản sao dữ liệu trên máy tính hoặc dịch vụ lưu trữ đám mây.

**Restore (Phục hồi dữ liệu):**
- Nhập dữ liệu từ file JSON đã sao lưu.
- Khôi phục dữ liệu khi cài đặt lại ứng dụng hoặc chuyển sang máy tính khác.

---

## Hướng dẫn sử dụng

### 1. Thêm môn học

1. Mở ứng dụng và truy cập giao diện trang chủ.
2. Nhập tên môn học.
3. Nhập mô tả môn học nếu cần.
4. Nhấn **Thêm** để tạo môn học mới.
5. Nhấn **Vào xem** để truy cập nội dung môn học.

### 2. Tạo bộ câu hỏi

1. Truy cập môn học cần quản lý.
2. Tạo bộ câu hỏi mới, ví dụ:
   - Đề thi giữa kỳ.
   - Đề thi cuối kỳ.
   - Bộ câu hỏi ôn tập chương 1.
3. Truy cập bộ câu hỏi vừa tạo.
4. Nhập nội dung câu hỏi và các phương án trả lời.
5. Đánh dấu đáp án đúng và lưu lại.

### 3. Bắt đầu làm bài thi

1. Chọn môn học cần ôn tập.
2. Chọn bộ câu hỏi muốn làm.
3. Nhấn **Bắt đầu thi**.
4. Hệ thống tạo phiên làm bài mới và tự động trộn thứ tự câu hỏi, đáp án.
5. Hoàn thành bài thi và nộp bài để xem kết quả.

### 4. Sao lưu dữ liệu (Backup)

1. Truy cập giao diện trang chủ.
2. Nhấn **Backup (Xuất JSON)**.
3. Chọn vị trí lưu file sao lưu.
4. Lưu trữ file JSON tại nơi an toàn.

**Khuyến nghị:** Nên sao lưu dữ liệu định kỳ và lưu thêm một bản trên Google Drive hoặc thiết bị lưu trữ khác.

### 5. Phục hồi dữ liệu (Restore)

1. Mở ứng dụng.
2. Chọn **Phục hồi (Nhập file)**.
3. Chọn file JSON đã sao lưu trước đó.
4. Thực hiện thao tác nhập dữ liệu theo hướng dẫn của ứng dụng.
5. Kiểm tra lại dữ liệu sau khi phục hồi.

---

## Video hướng dẫn và Demo

### 1. Video hướng dẫn 1

[![Personal Quiz App - Video hướng dẫn 1](https://img.youtube.com/vi/Kj4ZcLJS--4/maxresdefault.jpg)](https://youtu.be/Kj4ZcLJS--4)

[ Xem video trên YouTube](https://youtu.be/Kj4ZcLJS--4)

### 2. Video hướng dẫn 2

[![Personal Quiz App - Video hướng dẫn 2](https://img.youtube.com/vi/TGQEaa2GGm8/maxresdefault.jpg)](https://youtu.be/TGQEaa2GGm8)

[ Xem video trên YouTube](https://youtu.be/TGQEaa2GGm8)

---

## Công nghệ sử dụng

Ứng dụng được xây dựng bằng các công nghệ Web hiện đại và đóng gói thành Desktop Application thông qua Electron.

| Thành phần | Công nghệ |
|---|---|
| Framework Frontend | Vue 3 |
| API phát triển giao diện | Composition API |
| Ngôn ngữ | TypeScript |
| Build Tool | Vite |
| CSS Framework | Tailwind CSS |
| UI Component Library | Ant Design Vue |
| Icon Library | Heroicons |
| Database | IndexedDB |
| Database Wrapper | Dexie.js |
| Desktop Framework | Electron |
| Application Packaging | electron-builder |

### Kiến trúc tổng quan

- **Frontend:** Vue 3 chịu trách nhiệm giao diện và logic tương tác.
- **Data Layer:** Dexie.js cung cấp API thao tác với IndexedDB.
- **Local Storage:** IndexedDB lưu trữ dữ liệu trực tiếp trên thiết bị.
- **Desktop Runtime:** Electron cung cấp môi trường chạy ứng dụng trên Windows.
- **Build & Packaging:** Vite và electron-builder phục vụ quá trình build và đóng gói ứng dụng.

---

## Cấu trúc dữ liệu

Dữ liệu được tổ chức theo mô hình phân cấp:

```text
Personal Quiz App
│
├── Subjects
│   ├── Subject 1
│   │   ├── Quiz Sets
│   │   │   ├── Quiz Set 1
│   │   │   │   ├── Question 1
│   │   │   │   │   ├── Answer A
│   │   │   │   │   ├── Answer B
│   │   │   │   │   ├── Answer C
│   │   │   │   │   └── Answer D
│   │   │   │   │
│   │   │   │   └── Question 2
│   │   │   │
│   │   │   └── Quiz Set 2
│   │   │
│   │   └── Subject Description
│   │
│   └── Subject 2
│
└── Quiz Sessions
    ├── Session 1
    ├── Session 2
    └── Session 3
```

*Lưu ý: Đây là mô hình tổ chức dữ liệu ở mức khái quát, không nhất thiết phản ánh chính xác schema IndexedDB trong source code.*

---

## Dành cho nhà phát triển

### 1. Yêu cầu môi trường

Trước khi chạy source code, cần chuẩn bị:

- Node.js (phiên bản tương thích với dự án).
- npm.
- Git.
- Visual Studio Code hoặc IDE tương đương.
- Windows để chạy và kiểm thử các chức năng đóng gói Electron dành cho Windows.

### 2. Clone repository

```bash
git clone https://github.com/vuminhquan/personal-quiz-app.git
```

### 3. Cài đặt dependencies

```bash
npm install
```

### 4. Chạy môi trường phát triển

```bash
npm run dev
```

Lệnh trên khởi chạy môi trường phát triển giao diện theo cấu hình Vite.

### 5. Build ứng dụng Desktop

```bash
npm run build:exe
```

Lệnh trên thực hiện quy trình đóng gói ứng dụng thành file cài đặt `.exe` theo cấu hình electron-builder của dự án.

> Lưu ý: Các script cần được khai báo tương ứng trong `package.json`. Quy trình chạy Electron ở chế độ phát triển và đóng gói có thể phụ thuộc vào cấu hình thực tế của repository.

---

## Đóng góp

Mọi đóng góp nhằm cải thiện ứng dụng và bổ sung tính năng mới đều được hoan nghênh.

Nếu phát hiện lỗi hoặc có ý tưởng cải tiến:

1. Tạo Issue để mô tả vấn đề.
2. Fork repository.
3. Tạo branch riêng cho tính năng hoặc bản sửa lỗi.
4. Commit và push thay đổi.
5. Tạo Pull Request để đề xuất tích hợp.

Repository: [personal-quiz-app](https://github.com/vuminhquan/personal-quiz-app)

---

## Tác giả

**Vũ Minh Quân**

Sinh viên – Đại học Xây dựng Hà Nội (HUCE).

- GitHub: [@vuminhquan26](https://github.com/vuminhquan26)
- Repository: [Personal Quiz App](https://github.com/vuminhquan/personal-quiz-app)

---

<p align="center">
  <strong>Personal Quiz App</strong><br>
  <i>Chủ động ôn tập – Luyện tập hiệu quả – Kiểm tra kiến thức mọi lúc.</i>
</p>
