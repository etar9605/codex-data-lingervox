# codex-data-lingervox
## Đặt hình trong một record

Hình là một block `{"kind": "image", "url": "<tên file trong image/, không có .webp>", "text": "<chú thích>"}`.
Đặt block hình **vào đúng mục (section) mà hình đó minh họa**. App và web đều đọc theo vị trí này:

- **Web:** mục vừa có chữ vừa có hình thì chữ nằm cột trái, hình nằm cột phải. Trên điện thoại, hình xuống dưới chữ.
- **App:** hình hiện ngay trong mục đó, theo thứ tự block (để block hình đầu mục thì hình hiện trên đầu mục).
- Mục chỉ có hình (ví dụ bản đồ) thì hình chiếm hết bề ngang.
- Muốn một hình trải hết bề ngang dù mục có chữ, thêm `"align": "full"` vào block hình.
- Hình đầu tiên của record cũng là ảnh đại diện trên thẻ danh sách (Item, Monster, Class, Race, Book).

Ví dụ, hình vũ công của Regan minh họa cho mục Tô thị:

```json
{
  "title": "Tô thị",
  "blocks": [
    { "kind": "image", "text": "Tô thị", "url": "regan" },
    { "kind": "paragraph", "text": "Nữ tử họ Tô múa rất đẹp..." }
  ]
}
```

## Phát quà bằng mã

Thêm quà vào `achievements.json` rồi đẩy lên `main`. Gói cập nhật tự đóng lại, người chơi tải gói là nhập được mã, không cần cài app mới.

```json
[
  {
    "id": "lu-khach-mua-dong",
    "title": "Lữ Khách Mùa Đông",
    "description": "Quà sự kiện mùa đông.",
    "category": "codex",
    "badgeLabel": "Sự Kiện",
    "frameUrl": "khung-mua-dong",
    "unlockCondition": {
      "type": "redeem_code",
      "value": "MUA-DONG-2026",
      "hint": "Nhập mã tại mục Đổi mã."
    }
  }
]
```

- `id`: đặt một lần rồi giữ nguyên, app nhớ quà đã nhận theo `id`.
- `value`: mã người chơi nhập, không phân biệt chữ hoa hay thường.
- `frameUrl`: tên file khung trong `image/`, không có `.webp`. App `v0.47.0` trở về trước cần quà có khung; thiếu khung sẽ đeo nhầm một ảnh không tồn tại.
- Ngừng một mã: đổi `value` sang mã khác. **Đừng xoá quà bằng `"operation": "delete"`**, người đã nhận sẽ mất quà.
- Kho này công khai nên ai cũng đọc được mã.
