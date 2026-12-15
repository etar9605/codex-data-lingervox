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
