# Angular 2 Checklist

## Đơn nhiệm
Áp dụng cho mọi component, service và các thành phần khác. Điều này giúp ứng dụng rõ ràng, dễ đọc và duy trì, và dễ kiểm thử hơn.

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
> STYLE 02-03

> **Nên** sử dụng [upper camel case](http://wiki.c2.com/?UpperCamelCase) cho tên lớp. Đặt tên thành phần tương ứng với tên file.

> **Nên** mở rộng tên thành phần với hậu tố loại thành phần (ví dụ, `Component`, `Directive`, `Module`, `Pipe`, `Service`).

> **Nên** đặt tên file với hậu tố loại file (ví dụ, `.component.ts`, `.directive.ts`, `.pipe.ts`, `.module.ts`, `.service.ts`).

### Tên service
> STYLE 02-04

> **Nên** sử dụng tên nhất quán cho mọi service được đặt tên theo đặc điểm của nó.

> **Nên** sử dụng [upper camel case](http://wiki.c2.com/?UpperCamelCase) cho service.

> **Nên** đặt hậu tố `Service`.

### Bootstrapping
> STYLE 02-05

> **Nên** đặt bootstrapping và platform logic cho ứng dụng trong file `main.ts`.

> **Nên** thêm hàm kiểm soát lỗi (error handling) trong bootstrapping logic.

> **Tránh** đặt logic của ứng dụng vào `main.ts`. Thay vào đó đặt chúng trong một component hoặc service.

### Directive Selector
> STYLE 02-06

> **Nên** sử dụng [lower camel case](http://wiki.c2.com/?LowerCamelCase) cho tên selector của directive.

### Tiền tố tự tạo cho component
> STYLE 02-07

> **Nên** sử dụng selector gạch ngang, viết thường. (ví dụ, `admin-users`).

> **Nên** sử dụng tiền tố tự tạo cho component selector.

> **Nên** sử dụng tiền tố mà định nghĩa rõ đặc điểm của nó hoặc của bản thân ứng dụng.


### Tiền tố tự tạo cho directive
> STYLE 02-08

> **Nên** sử dụng tiền tố tự tạo cho directive selector.

> **Nên** sử dụng [lower camel case](http://wiki.c2.com/?LowerCamelCase) mà là _non-element_, tránh bị trùng với các thuộc tính HTML.

### Tên pipe
> STYLE 02-09

> **Nên** đặt tên cho pipe giống với tính năng mà nó cài đặt.

### Tên file unit test
> STYLE 02-10

> **Nên** đặt tên cho file unit test giống với component được test.

> **Nên** đặt tên cho file unit test với hậu tốt `.spec`.

### Tên file test end-to-end
> STYLE 02-11

> **Nên** đặt tên cho file unit test với hậu tốt `.e2e-spec`.

### Tên Angular NgModule
> STYLE 02-12

> **Nên** nối tên với tiền tố `Module`.

> **Nên** đặt tên file với đuôi `.module.ts`.

> **Nên** đặt tên module giống với tính năng và thư mục mà nó nằm trong.

## Chuẩn Code
Tập hợp các chuẩn code, đặt tên, dấu cách.

### Lớp
> STYLE 03-01

> **Nên** sử dụng [upper camel case](http://wiki.c2.com/?UpperCamelCase) cho tên lớp.

### Hằng
> STYLE 03-02

> **Nên** khai báo biến với `const` nếu giá trị chúng không thay đổi trong ứng dụng.

> **Xem xét** đặt tên `const` là [lower camel case](http://wiki.c2.com/?LowerCamelCase).

> **Nên** để nguyên các `const` _đã có_ là UPPER_SNAKE_CASE.

### Interface
> STYLE 03-03

> **Nên** đặt tên interface sử dụng [upper camel case](http://wiki.c2.com/?UpperCamelCase).

> **Xem xét** đặt tên interface không có tiền tố `I`.

> **Xem xét** sử dụng lớp thay cho interface.

### Thuộc tính và phương thức
> STYLE 03-04

> **Nên** sử dụng [lower camel case](http://wiki.c2.com/?LowerCamelCase) cho tên thuộc tính và phương thức.

> **Tránh** đặt tiền tố cho phương thức và thuộc tính private bằng dấu gạch dưới.

### Khoảng cách dòng import
> STYLE 03-06

> **Xem xét** để một dòng trống giữa import thư viện bên thứ ba và thư viện ứng dụng.

> **Xem xét** liệt kê từng dòng theo thứ tự ABC tên module.

## Cấu trúc app và Angular Modules

Tất cả phần mã nguồn của ứng dụng đặt trong folder có tên là `app`. Tất cả các tính năng sẽ được đặt trong thư mục riêng của nó, đi cùng với modules tương ứng.
Mỗi component, service, và pipe được đặt trong file riêng. Tất cả các thư viện bên ngoài phải được lưu ở một thư mục khác với thư mục `app`.

### LIFT
> STYLE 04-01

> **Nên** cấu trúc ứng dụng để bạn có thể `L`ocate mã nguồn nhanh, `I`dentify mã nguồn, giữ cho cấu trúc `F`lattest nhất có thể, và `T`ry để nó được DRY.

> **Nên** xác định kiến trúc theo 4 nguyên tắc cơ bản, đã được liệt kê theo mức độ quan trọng.

#### Locate
> STYLE 04-02

> **Nên** đặt mã nguồn ở những nơi trực quan, đơn giản và nhanh.

#### Identify
> STYLE 04-03

> **Nên** đặt tên file để bạn biết file đó chứa và thể hiện cho cái gì.

> **Tránh** các file có nhiều components, nhiều services hoặc hỗn tạp.

#### Flat
> STYLE 04-04

> **Nên** giữ cho cấu trúc thư mục phẳng nhất có thể.

> **Xem xét** việc tạo các thư mục con khi một thư mục có 7 files hoặc nhiều hơn.

> **Xem xét** cấu hình IDE để ẩn đi các file làm mất tập trung, không thích hợp như các file tự động sinh ra như `.js` hay `.js.map`.

#### T-DRY (Try to be DRY)
> STYLE 04-05

> **Nên** DRY (Don't Repeat Yourself) tức là không nên lặp lại code.

> **Tránh** việc trở thành quá DRY làm bạn bị hạn chế khả năng đọc hiểu mã nguồn.

#### Cấu trúc tổng quan
> STYLE 04-06

> **Nên** bắt đầu đơn giản trước nhưng hãy nhớ rằng ứng dụng sẽ xây dựng lớn dần.

> **Nên** nhìn việc ngắn hạn để thực hiện trước khi nhìn việc dài hạn.

#### Cấu trúc thư mục
> STYLE 04-07

> **Nên** tạo tên thư mục biểu diễn đúng chức năng của nó.

> **Nên** tạo Angular module cho mỗi tính năng.

#### Module gốc
> STYLE 04-08

> **Nên** tạo Angular module trong thư mục gốc (Ví dụ `/app`).

> **Cân nhắc** việc đặt tên cho module gốc `app.module.ts`.

#### Module tính năng
> STYLE 04-09

> **Nên** tạo Angular module cho mỗi tính năng độc lập trong ứng dụng (Ví dụ: `HEROES`).

> **Nên** đặt module tính năng trong thư mục của tính năng đó (Ví dụ: `app/heroes`).

> **Nên** đặt tên module file tính năng phản ánh đúng chức năng hoạt động của nó (Ví dụ: `app/heroes/heroes.module.ts`).

## Component

### Cách đặt tên
> STYLE 05-02

> **Nên** sử dụng dấu '-' để đặt tên cho phần tử selector của component.

### Component giống như một phần tử
> STYLE 05-03

> **Nên** định nghĩa các component như một phần tử DOM thông qua selector.

### Trích xuất template và style thành file riêng
> STYLE 05-03

> **Nên**  trích xuất template và style thành file riêng, khi chúng có nhiều hơn 3 dòng.

> **Nên** đặt tên cho file template là `[component-name].component.html`.

> **Nên** đặt tên cho file style là `[component-name].component.css`.

### Khai báo các thuộc tính Input hoặc Output trên cùng 1 dòng
> STYLE 05-12

> **Nên** sử dụng `@Input` và `@Output` thay vì sử dụng thuộc tính `inputs` và `outputs`.

> **Nên** đặt `@Input` hoặc `@Output` trên cùng dòng với các thuộc tính được khai báo.

### Tránh việc đặt tên lại cho Input và Output
> STYLE 05-13

> **Tránh** việc đặt tên lại cho input và output, bất cứ khi nào có thể.

### Chuỗi thứ tự các thành phần
> STYLE 05-14

> **Nên** đặt các thuộc tính trước các phương thức.

> **Nên** đặt các thành phần private ở sau các thành phần public, sắp xếp theo alphabet.

### Đặt Logic trong phần Services
> STYLE 05-15

> **Nên** giới hạn phần logic trong một component để nó chỉ thực hiện các yêu cầu dành cho view. Tất cả các phần logic khác sẽ được giao cho services.

> **Nên** chuyển các phần logic hay được dùng lại vào service để component được đơn giản và tập trung vào các mục đính đã được đề ra của nó.

### Không đặt tiền tố cho thuộc tính Output
> STYLE 05-16

> **Nên** đặt tên các sự kiện không có tiền tố `on`.

> **Nên** đặt tên phương thức bắt sự kiện với tiền tố `on` và sau đó là tên sự kiện.

### Đặt các biểu thức logic trong class component
> STYLE 05-17

> **Nên** đặt các biểu thức logic, tính toán trong class component, chứ không nên đặt trong template.

## Directives

### Dùng directive cho phần tử có sẵn
> STYLE 06-01

> **Nên** dùng thuộc tính directives khi biểu diễn logic mà không có template.

### Dùng HostBinding và HostListener
> STYLE 06-03

> **Xem xét** và quyết định dùng thẻ `@HostBinding` hay `@HostListener` đối với `@Directive` hoặc `@Component` tương ứng.

> **Nên** lựa chọn phù hợp.

## Services

### Services và chức năng trong một Injector.
> STYLE 07-01

> **Nên** dùng từng services như từng chức năng riêng trong một injector. Sử dụng để chia sẻ, xử lý dữ liệu hợp lý.

### Đơn nhiệm
> STYLE 07-02

> **Nên** tạo services gắn với nhiệm vụ chỉ đóng gói trong bối cảnh của nó.

> **Nên* tạo service mới khi nhiệm vụ nó phục vụ với mục đích độc lập.

### Khai báo một service
> STYLE 07-03

> **Nên** khai báo services vào Angular injector tại component cấp cao nhất, nơi chúng sẽ được dùng chung.

### Sử dụng @Injectable() Class Decorator
> STYLE 07-04

> **Nên** sử dụng `@Injectable`  class decorator thay vì `@Inject` .

## Data Services

### Chia tách các hàm lấy dữ liệu.
> STYLE 08-01

> **Nên** tái cấu trúc logic dành cho việc xử lý dữ liệu và tương tác với dữ liệu bằng service.

> **Nên** Data Services được dùng cho lời gọi XHR (tạo ra request), local storage (ghi dữ liệu vào client), stashing (dấu) dữ liệu trong bộ nhớ và các hoạt động xử lý dữ liệu khác.

## Lifecycle Hooks

### Kế thừa Lifecycle Hooks Interfaces
> STYLE 09-01

> **Nên** kế thừa (implements) lifecycle hook interfaces.

