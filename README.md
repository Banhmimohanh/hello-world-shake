# Hello World (giật giật)

Trang `Hello World` một file duy nhất, chữ rung lắc liên tục bằng CSS keyframes và gradient chuyển động.

## Chạy

Mở trực tiếp `index.html` trong trình duyệt, hoặc:

```bash
npx serve .
```

## Tùy chỉnh

- Tốc độ rung: đổi `0.4s` trong `animation: shake 0.4s infinite, flow 6s linear infinite;` ở `index.html`.
- Tốc độ chuyển màu của gradient: đổi `6s` trong animation `flow`.
- Tắt rung khi người dùng bật giảm chuyển động: khối `@media (prefers-reduced-motion: reduce)` giữ lại hiệu ứng chuyển màu.

## Cấu trúc

- `index.html` — trang Hello World với CSS nhúng.
- `README.md` — tài liệu này.
