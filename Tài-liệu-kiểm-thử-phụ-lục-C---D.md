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

**Nhiệm vụ kiểm thử:**

Kiểm thử cần phải cung cấp đầy đủ thông tin để xác định chất lượng hiện tại của hệ thống được đưa vào kiểm thử.

**Quá trình kiểm thử:**

Phần mềm kiểm thử sẽ dựa trên quy trình kiểm thử được định nghĩa trong ISO/IEC/IEEE 29119-2 và phù hợp với cách phát triển.

**Cơ cấu tổ chức kiểm thử:**

Kiểm thử là tài nguyên ở trong tập đoàn Agile từ những người đứng ra tham gia vào kiểm thử  dự án. Những chuyên da kiểm thử phần mềm sẽ được hướng dẫn bởi người quản lý dự án kiểm thử và là người cung cấp dịch vụ đối với dự án nếu cần thiết. Cơ cấu tổ chức kiểm thử trong dự án thực hiện theo hướng dẫn dự án.

**Đào tạo người kiểm thử:**

Mọi thành viên của đội kiểm thử phải học ở trường đại học phù hợp hoặc phải có ít nhất một bằng cấp về lĩnh vực kiểm thử phần mềm. Kiểm thử viên phải có kiến thức, khái niệm về tập đoàn agile, hoặc có 3 tháng thử nghiệm với đội kiểm thử.

**Tiêu chuẩn:**

Tài liệu kiểm thử dựa trên tiêu chuẩn ISO/IEC/IEEE 29119-3 “Test Documentation”, thích hợp với dự án của agile.

## D.2. Ví dụ 2 - TRADITIONAL LTD

**Nhiệm vụ và định nghĩa việc kiểm thử**

Trong công ty Traditional Ltd, kiểm thử được xem xét như việc đáp ứng được nhu cầu người dùng và khách hàng về sản phẩm của họ. Đó là một trong những con đường để dẫn tới thành công.

**Quy trình kiểm thử**

Mọi dự án phần mềm đều phải có một dự án kiểm thừ. Nói cách khác, dự án kiểm thử chính là một dự án con của dự án phần mềm đó.

Hai dự án này phải được bắt đầu cùng một lúc. Quá trình kiểm thử bao gồm: lên kế hoạch, phân tích, thiết kế công cụ kiểm thử, thực thi, ghi lại sự cố khi kiểm thử, hoàn thiện kiểm thử và báo cáo. Khi kiểm thử có tác động, quan sát tác động đó và quyết định xem hành vi đó là đúng hay sai.

**Tổ chức**

Mỗi dự án sẽ được bố trí bởi người phân tích,  thiết kế, lập trình viên và người phân tích kiểm thử. Họ đều phải báo cáo cho người quản lý dự án. Sinh viên có thể được thuê để thực thi kiểm thử.

**Đánh giá việc kiểm thử**

Đối  với mỗi dự án, ban quản lý phải quyết định chất lượng dựa vào sự cố tối đa qua từng ca kiểm thử với người sử dụng

Khi quảng bá sản phầm, đội kiểm thử phải chuyển báo cáo về tính vận hành của sản phẩm. Một năm sau đó, người quản lý sẽ xem lại báo cáo và so sánh sản phẩm với những phản mồi của thị trường (số sự cố tỏng báo cáo, số sản phẩm hỏng hóc)

**Tiêu chuẩn**

Công ty thực hiện tiêu chuẩn dựa theo tiêu chuẩn ISO/IEC/IEEE 29119-3 “Test Documentation”

**Chính sách của Traditional Ltd**

Phát triển và kiểm thử của Traditional Ltd được dựa trên chính sách của Phát triển phần mềm và đảm bảo chất lượng người dùng

**Cải thiện quá trình kiểm thử**

Sau khi phát hành sản phẩm, đội kiểm thử phải đưa ra báo cáo phân tích về dự án từ những ca kiểm thử. Mọi ý kiến nhằm cải thiện trong báo cáo sẽ được thảo luận với ban quản lý để quyết định cách cải thiện.
Khi đánh giá của kiểm thử diễn ra 1 năm sau khi phát hành, người quản lý phải cân nhắc trước khi quá trỉnh cải tiến diễn ra.
