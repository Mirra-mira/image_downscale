# Image Downscale

Thu nhỏ ảnh ngay trong Blender, xem trước kết quả và quay lại ảnh gốc khi cần.

Cần Blender 4.2 trở lên.

## Cài đặt

1. Tải file `image_downscale-<phiên bản>.zip`.
2. Trong Blender: **Edit > Preferences > Add-ons > Install from Disk**, chọn file zip.

## Cách dùng

Mở ảnh trong Image Editor, bấm N rồi mở tab **Downscale**.

## Đóng gói lại sau khi sửa code

Tăng `version` trong `blender_manifest.toml`, rồi chạy trong thư mục này:

```
blender --command extension build
```

Blender tạo file zip mới ngay tại đây. File zip không được đưa vào git.
