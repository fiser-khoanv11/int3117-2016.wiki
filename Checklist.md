# Angular 2 Checklist

## Đơn nhiệm
Áp dụng cho mọi component, service và các thành phần khác. Điều này giúp ứng dụng sạch sẽ, dễ đọc và duy trì, và dễ kiểm thử hơn.

### Luật Một

> STYLE 01-01

> **Nên** xác định một thứ (ví dụ service hay component) trong mỗi file.

> **Xem xét** giới hạn file trong 400 dòng code.

### Hàm nhỏ

> STYLE 01-02

> **Nên** xác định hàm nhỏ.

> **Xem xét** giới hạn hàm không quá 75 dòng.

## Đặt tên

Quy chuẩn đặt tên rất quan trọng trong việc duy trì và khả năng đọc code.

### Hướng dẫn đặt tên chung

> STYLE 02-01

> **Nên** sử dụng tên nhất quán cho mọi thành phần.

> **Nên** theo một mẫu mà mô tả đặc điểm thành phần, sau đó tới loại của nó. Mẫu khuyến nghị là `feature.type.ts`.

### Tách tên file bằng các dấu chấm và gạch dưới

> STYLE 02-02

> **Nên** sử dụng gạch dưới để tách biệt các từ trong tên mô tả.

> **Nên** sử dụng dấu chấm để tách biệt phần tên mô tả với loại thành phần.

> **Nên** sử dụng tên nhất quán cho mọi thành phần, theo một mẫu mà mô tả đặc điểm thành phần, sau đó tới loại của nó. Mẫu khuyến nghị là `feature.type.ts`.

> **Nên** sử dụng tên loại thành phần bao gồm `.service`, `.component`, `.pipe`, `.module`, `.directive`. Các tên loại khác có thể tự bổ sung, nhưng không nên tạo quá nhiều.

### Tên các thành phần và file

> **Nên** sử dụng tên viết hoa đầu mỗi từ cho tên lớp. Đặt tên thành phần tương ứng với tên file.

> **Nên** mở rộng tên thành phần với hậu tố loại thành phần (ví dụ, `Component`, `Directive`, `Module`, `Pipe`, `Service`).

> **Nên**