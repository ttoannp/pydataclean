# Hướng dẫn đóng góp cho PyDataClean

Cảm ơn bạn đã quan tâm đóng góp! 🎉

## 1. Thiết lập môi trường local

```bash
git clone https://github.com/<username>/pydataclean.git
cd pydataclean
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
```

## 2. Quy chuẩn commit (Conventional Commits)

Định dạng: `<type>: <mô tả ngắn>`

| Type | Ý nghĩa | Ví dụ |
|------|---------|-------|
| `feat:` | Thêm tính năng | `feat: add IQR outlier detection` |
| `fix:` | Sửa lỗi | `fix: memory leak with large CSV` |
| `docs:` | Thay đổi tài liệu | `docs: update README quickstart` |

## 3. Kiểm thử trước khi gửi Pull Request

```bash
pytest
```

Chỉ gửi PR khi tất cả test đều pass. PR đổi hành vi hoặc tên tham số phải cập nhật cả tài liệu.
