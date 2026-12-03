# Hướng dẫn chỉnh sửa

Mở toàn bộ thư mục chứa `mkdocs.yml` trong VS Code. Bắt đầu với `docs/index.md` để chỉnh trang Home. Tất cả nội dung hiển thị trên web nằm trong `docs/` và được viết bằng tiếng Anh. File hướng dẫn này nằm ngoài website.

## Xem web trên Windows

Cần có Python 3 và Python Launcher (lệnh `py`). Mở terminal trong thư mục chứa `mkdocs.yml` và chạy lần lượt:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m mkdocs serve
```

Hai lệnh đầu chỉ cần chạy lần đầu. Mở http://127.0.0.1:8000 trong trình duyệt. Lưu file Markdown để xem thay đổi. Nhấn Ctrl+C để ngừng. Dự án chạy trên máy của bạn.

## Cách cập nhật

- Đổi nội dung trang nào thì mở file Markdown tương ứng trong `docs/`. Xem danh sách ánh xạ trong `nav` của `mkdocs.yml`.
- Xuất sơ đồ draw.io ra PNG hoặc SVG trong `docs/assets/diagrams/`. Giữ bản draw.io để sửa về sau.
- Đặt waveform vào `docs/assets/waveforms/`. Chọn hình đọc được tên tín hiệu, giá trị và cạnh clock.
- Ví dụ, sau khi lưu hình `docs/assets/diagrams/top-level.png`, mở `docs/architecture.md` và bỏ dấu bao comment HTML quanh dòng chèn hình.
- Muốn thêm trang mới, tạo file Markdown trong `docs/`, sau đó thêm tên và đường dẫn vào `nav` trong `mkdocs.yml`.
- Các ghi chú bên trong dấu comment HTML chỉ xuất hiện khi mở file nguồn. Trước khi đưa mentor xem, đối chiếu nội dung với bản RTL cuối cùng và điền kết quả từ đúng lần chạy.
