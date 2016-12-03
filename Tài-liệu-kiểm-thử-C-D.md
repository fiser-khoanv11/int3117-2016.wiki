# PHỤ LỤC C: TỔNG QUAN VỀ CÁC VÍ DỤ
## C.1 Tổng quan
Phụ lục D đến S chứa các ví dụ về ứng dụng khuôn mẫu theo cả hai dạng dự án agile và dự án truyền thống, nhằm minh hoa cho khả năng áp dụng chuẩn này cho cả hai kiểu dự án. Lưu ý đây chỉ là ví dụ minh họa và rất nhiều biến thể có thể xảy ra tương tự.

Bất kỳ dự án nào đều có thể tạo ra tài liệu từ đầy đủ (tất cả tài liệu) đến một tập các tài liệu kiểm thử, nơi mà dự án được định nghĩa tối thiểu.
Lưu ý từ ‘shall’ xuất hiện trong một vài tài liệu ví dụ. ‘shall’ là những lời diễn tả không phải là một chuẩn.

Tài liệu ví dụ được dựa trên hai dự án mẫu :

**Agile Corporation** là một nhà xuất bản lớn sản xuất tạp chí và sách. Công ty này có một phòng Công nghệ thông tin nội bộ, chịu trách nhiệm rất cả sản phẩm CNTT mà công ty sử dụng, nhằm hỗ trợ họ trong kinh doanh. Các dự án được điều hảnh bời chỉ một đội agile, do đó không có có dự án nào được thực hiện theo phương pháp truyền thống. Công ty có một vài năm kinh nghiệm trong cách làm việc này, và thấy rằng nó hoạt động ốt với nhu cầu của họ trong việc nâng cao hệ thống CNN hỗ trợ kinh doanh.

**Traditional Ltd** là một công ty nhỏ sản xuất thiết bị phân tích nâng cao cho ngành công nghiệp trồng trọt. Một vài sản phẩm của họ rất quan trọng, vì phân tích sai kết quả có thể dẫn đến trộn sai liều lượng phân bón (quá nhiều hoặc quá ít). Công ty do đó được yêu cầu sản xuất sản phẩm dựa trên một chuẩn cụ thể mà nhà nước yêu cầu các tài liệu cụ thể và nguồn gốc giữa các thành phần sản phẩm nhằm đảm bảo sản phẩm và chất lượng
 
Không phải tất cả tài liệu ví dụ đều có phần Thông tin cụ thể về tài liệu hay Giới thiệu do đây là thông tin đặc thù của mỗi công ty và ví dụ chỉ tập trung vào nội dung kiểm thử nội dung của tài liệu
 
Các ví dụ có thể không nhất quán; mỗi phần coi như một ví dụ độc lập liên quan tới chủ đề của phần đó. Các ví dụ không nhất thiết phải hoàn thiện. Khi nội dung bỏ trống sẽ được đánh dấu bằng 3 dấu chấm hàng dọc. Các đoạn văn bản bỏ qua được đánh dấu bằng dấu …

# PHỤ LỤC D: CHÍNH SÁCH KIỂM THỬ
## D.1  Ví dụ – Agile Corporation
Agile là một tập đoàn lớn cung cấp báo chí và sách. Để biết chi tiết hơn hãy xem ở phần giới thiệu Phụ lục C
 
**Chính sách kiểm thử của tập đoàn Agile, V1.2 (02/13/2009)**
 
**Đưa ra bởi:** Ursula Mayers, giám đốc phát triển
 
**Chấp nhận bởi:** Stephan Blacksmith, giám đốc QA
 
**Mục tiêu:** chính sách này mô tả tổng quan chiến lược kiểm thử của tập đoàn Agile và cung -cấp một framework bao gồm tất cả loại test mà các tổ chức sẽ trình bày
 
**Giới thiệu:** Tập đoàn Agile nhận ra sự cần thiết của kiểm thử bên trong. Chi phí phát triển một hệ thống phần mềm cao cấp có thể phân chia ra thành 4 loại: chi phí ngăn chặn, chi phí kiểm thử, chi phí lỗi bên trong, và chi phí lỗi bên ngoài. Chi phí sẽ rẻ đối với việc phòng chống hỏng hóc hơn việc tìm ra và sửa lỗi (chi phí kiểm thử và chi phí lỗi bên trong), và chi phí lỗi bên ngoài dường như là đắt nhất khi người dùng phát hiện chúng. Để tránh việc này, tập đoàn Agile đã phát triển định hướng kiểm thử và định hướng chấp nhận. Trong tài liệu của TDD, tập đoàn Agile đã dùng phương pháp kiểm thử hộp trắng được định nghĩa ở ISO/IEC/IEEE 29119 phần 4.
