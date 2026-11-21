# Mẫu chủ đề cho 2FA

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · **[Tiếng Việt](README.md)** · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

Mẫu chủ đề v2 (`themeApiVersion: 2`, `kind: "app"`, SDK API 1) này giúp bạn tùy chỉnh toàn bộ giao diện [2FA](https://github.com/wuzf/2fa) từ phiên bản 2.0.0. Bạn có thể cài đặt ngay. Mẫu có danh sách tài khoản theo nhóm hoặc dạng phẳng, tìm kiếm, sắp xếp, lọc theo dịch vụ, sao chép mã hiện tại và mã tiếp theo, đếm ngược, bộ đếm HOTP và xử lý lỗi, menu tài khoản, trang **Quản lý**, thông báo trạng thái, phiên bản và liên kết dự án. Mẫu hỗ trợ 15 ngôn ngữ, chế độ sáng và tối, thao tác bằng bàn phím. Thiết kế đơn giản để bạn dễ tùy chỉnh.

## 1. Yêu cầu

- [Node.js](https://nodejs.org/) 20 trở lên
- [git](https://git-scm.com/)

## 2. Tạo kho riêng

Trên GitHub, chọn **Use this template → Create a new repository** hoặc sao chép kho mẫu bằng lệnh sau.

```sh
git clone https://github.com/wuzf/2fa-theme-template my-2fa-theme
cd my-2fa-theme
```

Trong `LICENSE`, thay tên chủ sở hữu bản quyền ở dòng `Copyright (c) 2026 2FA Theme Contributors` bằng tên của bạn.

## 3. Cài đặt các phần phụ thuộc

```sh
npm ci
```

## 4. Mở môi trường phát triển

```sh
npm run dev
```

Mở <http://127.0.0.1:4201>. Nếu cổng đang được sử dụng, hãy dùng `PORT=4300 npm run dev`. Môi trường này dùng tài khoản mẫu và đồng hồ mô phỏng. Các lệnh gọi chỉ được ghi nhật ký, không thực sự sao chép hay lưu dữ liệu. Văn bản của ứng dụng chính chỉ có tiếng Anh. Sau khi chỉnh bố cục, hãy thử trên hệ thống thật ở bước 10.

Dùng các liên kết ở đầu trang để chuyển sang chế độ tối, tiếng Trung hoặc giao diện thu gọn. Bạn có thể mô phỏng trạng thái đang tải, danh sách trống, lỗi đọc, đã đăng xuất, đăng nhập chưa xác nhận, chờ đồng bộ khi ngoại tuyến, tài khoản ẩn và HOTP cần kiểm tra. Bạn cũng có thể thêm `?state=offline&scheme=dark&lang=zh-CN` vào URL.

## 5. Cấu trúc và những thay đổi đầu tiên

| Đường dẫn               | Chức năng                                                                                                   |
| ----------------------- | ----------------------------------------------------------------------------------------------------------- |
| `theme.config.js`       | **Bắt đầu tại đây.** Tệp kê khai gồm ID, tên, phiên bản, tác giả, mô tả, tệp kiểu và cài đặt.               |
| `src/theme.js`          | Cấu trúc trang, thẻ tài khoản, thông báo và sự kiện. Tìm dấu `Customise:`.                                  |
| `src/menu.js`           | Các nhóm, chức năng của ứng dụng và thứ tự trên trang **Quản lý**.                                          |
| `src/i18n.js`           | Văn bản chủ đề bằng 15 ngôn ngữ, khóa văn bản của ứng dụng và bản tiếng Anh dự phòng.                       |
| `src/hostAppearance.js` | Màu sắc, góc bo và phông chữ của hộp thoại, menu và thông báo của ứng dụng. Giữ nhất quán với `tokens.css`. |
| `src/styles/tokens.css` | Biến màu, phông chữ và khoảng cách riêng cho chế độ sáng và tối.                                            |
| `src/styles/theme.css`  | Bố cục và kiểu thành phần.                                                                                  |
| `dev/`                  | Môi trường phát triển, không đưa vào gói.                                                                   |
| `scripts/`              | Tập lệnh dựng gói, máy chủ phát triển, xác thực và kiểm thử.                                                |
| `tests/`                | Các bài kiểm thử.                                                                                           |

1. Sửa `id`, `name`, `author`, `description` trong `theme.config.js` và đặt `version` ban đầu là `0.1.0`. Giữ nguyên `id` sau khi phát hành để nhận diện các phiên bản cùng chủ đề.
2. Thay `#/theme/my-2fa-theme/` bằng `#/theme/<id>/` trong `src/theme.js` và sửa `name` trong `package.json`.
3. Đồng bộ màu ở cả hai tệp (`src/styles/tokens.css` + `src/hostAppearance.js`). Có bài kiểm thử so sánh hai nơi này.
4. Nếu đổi tiền tố lớp `tpl-`, hãy sửa đồng thời trong JS, CSS và bài kiểm thử.

## 6. Quy tắc để chủ đề vượt qua kiểm tra và hoạt động đúng

- **Không tự tính mã.** Chỉ hiển thị `otp.current` / `otp.next` từ ảnh chụp trạng thái. Trong cùng một lần nhấp, gọi `sdk.otp.readCopyTarget()` → `sdk.otp.copy()` mà không chèn `await` ở giữa. Trả lại nguyên vẹn phiếu đã nhận, không lưu đệm, sao chép hay tự tạo phiếu.
- Dùng `sdk.host.open()` để mở hộp thoại của ứng dụng khi thêm, sửa, xóa, nhập, xuất, cài đặt, đăng nhập hoặc đăng xuất. Không gọi trực tiếp `/api/`.
- **Không tự động thử lại HOTP.** Khi kết quả chưa rõ hoặc cần kiểm tra, hãy hiển thị trạng thái và để người dùng nhấn **Kiểm tra bộ đếm** (`sdk.otp.reconcile()`).
- Đóng gói mọi phần phụ thuộc. Không dùng CDN hay tải phông chữ, hình ảnh, CSS hoặc JS từ xa. Chỉ cho phép JS, CSS, JSON, PNG, JPEG, WebP, GIF, WOFF2 và TXT trong `licenses/`. Loại bỏ HTML, SVG và bản đồ mã nguồn.
- Mọi tệp trong gói đều công khai sau khi phát hành. Không đưa khóa, mã thông báo hoặc dữ liệu cá nhân vào gói.
- Giới hạn kiểu trong `.tpl-theme` để tránh ảnh hưởng đến hộp thoại của ứng dụng. Chỉ dùng `:hover` trong `@media (hover: hover)` và thêm `:active` cho cùng bộ chọn trong `@media (hover: none)`. Giữ `[hidden] { display: none !important }` và kiểu `:focus-visible` dễ nhận thấy.
- Cung cấp văn bản chủ đề bằng đủ 15 ngôn ngữ. Lấy tên chức năng của ứng dụng qua `sdk.i18n.t(key)`.
- Mỗi cài đặt v2 chỉ có một nhãn cố định. Viết cả tiếng Trung và tiếng Anh như `"信息密度 / Density"`.
- Chỉ dùng đường dẫn `#/theme/<id>/...`. Không đăng ký Service Worker hoặc xóa bộ nhớ đệm. Khi cần tải lại, gọi `sdk.lifecycle.requestReload()` thay cho `location.reload()`.
- Hiển thị đúng lối vào đăng nhập khi đã đăng xuất hoặc chưa xác nhận đăng nhập. Không dùng dữ liệu mẫu để giả lập trạng thái thật.

## 7. Kiểm thử

```sh
npm test
```

`npm test` chạy lần lượt từng tệp trong `tests/` ở tiến trình riêng, mỗi tiến trình giới hạn 512 MB và 180 giây. Tránh chạy `node --test tests/`. Nếu so sánh DOM thất bại, Node in toàn bộ đồ thị đối tượng của happy-dom và có thể làm cạn bộ nhớ. Lệnh sau lọc theo tên tệp với cùng giới hạn.

```sh
npm test -- menu-order
```

Khi chạy một tệp riêng, hãy giữ giới hạn bộ nhớ.

```sh
node --max-old-space-size=512 --test tests/menu-order.test.js
```

So sánh phần tử DOM bằng `assert.ok(a === b)` và tránh `assert.equal(a, b)`. Nếu chưa đặt `HOST_ROOT`, các bài kiểm thử cần dự án chính sẽ bị bỏ qua (bước 9). Kiểm tra định dạng bằng `npm run format:check` và sửa bằng `npm run format`.

## 8. Đóng gói

```sh
npm run build
```

Gói chủ đề, mã kiểm tra và tệp kê khai lần lượt là `dist/2fa-theme.zip`, `dist/2fa-theme.zip.sha256`, `dist/2fa-theme.json`. Quá trình đóng gói lập danh sách tệp, tính kích thước và SHA-256 từ các byte thực tế. Cùng mã nguồn sẽ tạo cùng tệp ZIP. Toàn bộ `src/` được đóng gói. Đặt phông chữ và hình ảnh trong `assets/`, giấy phép trong `licenses/`. Tệp `LICENSE` được đưa vào dưới tên `licenses/LICENSE.txt`.

## 9. Kiểm tra với dự án chính

Sao chép kho 2FA vào thư mục cùng cấp với mẫu và cài các phần phụ thuộc.

```sh
git clone https://github.com/wuzf/2fa ../2fa
npm ci --prefix ../2fa
```

Kiểm tra gói bằng trình nhập thật của ứng dụng và chạy kiểm thử với tập lệnh của ứng dụng.

```sh
HOST_ROOT=../2fa npm run test:host
HOST_ROOT=../2fa npm test
```

Windows PowerShell

```powershell
$env:HOST_ROOT = '../2fa'
npm run test:host
npm test
```

Khi thành công, `test:host` hiển thị ID chủ đề và `packageId` (giá trị băm của nội dung gói).

## 10. Dùng thử trên hệ thống của bạn

Trên hệ thống của bạn, mở **Giao diện và chủ đề → Nhập chủ đề** và chọn `dist/2fa-theme.zip`. Sau khi cài, xem trước bằng dữ liệu mẫu (có hiệu lực năm phút), nhấn **Áp dụng giao diện** rồi kiểm tra các mục sau.

- Chiều rộng 320 / 390 / 768 / 1440, chế độ sáng và tối, tên dài và nhiều ngôn ngữ.
- Danh sách theo nhóm và dạng phẳng, mọi thứ tự sắp xếp, tìm kiếm và lọc theo dịch vụ.
- Sao chép mã hiện tại và mã tiếp theo, sao chép HOTP và kiểm tra bộ đếm.
- Menu tài khoản, mọi mục trong **Quản lý**, bàn phím và việc trả tiêu điểm về vị trí cũ khi đóng hộp thoại.
- Lưu chỉnh sửa, thông báo chờ đồng bộ khi ngoại tuyến, đăng xuất và đăng nhập lại.
- Nếu gặp lỗi, mở `https://your-domain/?safeMode=1` để tạm tắt chủ đề.

## 11. Phát hành

- **Danh mục riêng.** Trong kho GitHub công khai, đặt `catalog.json` ở thư mục gốc của nhánh `main` và gói tại `themes/<id>/2fa-theme.zip`. Dùng `npm run catalog` từ danh mục chính thức để tạo chỉ mục. Người dùng thêm `owner/repository` trong **Giao diện và chủ đề → Danh mục chủ đề** để cài đặt.
- **Danh mục cộng đồng chính thức.** Làm theo `CONTRIBUTING.md` của [wuzf/2fa-theme-mytheme](https://github.com/wuzf/2fa-theme-mytheme) và gửi PR chứa `2fa-theme.zip`, `theme.json`, `LICENSE` trong `themes/<id>/`.

## 12. Cập nhật chủ đề

Giữ nguyên `id`, tăng `version` trong `theme.config.js` (SemVer, `0.1.0` → `0.2.0`), đóng gói lại rồi nhập lại hoặc cập nhật gói trong danh mục. Gói cùng ID sẽ thay thế bản đã cài. Giữ `key` và kiểu của từng cài đặt để bảo toàn tùy chọn. Thêm `capabilities` sẽ dừng cập nhật tự động cho chủ đề.

## 13. Tài liệu tham khảo

- [THEME_APP_SDK.md](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) mô tả giao diện gắn chủ đề, định dạng gói, ảnh chụp trạng thái và phương thức SDK, các điểm truy cập ứng dụng và danh sách kiểm tra trước phát hành.
- [THEMES.md](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) hướng dẫn cài đặt, danh mục, cập nhật tự động và chế độ an toàn.

## Giấy phép

Mẫu sử dụng giấy phép [MIT](../../LICENSE). Ghi tên bạn vào `LICENSE` và đặt giấy phép của phông chữ, hình ảnh và tài nguyên bên thứ ba trong `licenses/`.
