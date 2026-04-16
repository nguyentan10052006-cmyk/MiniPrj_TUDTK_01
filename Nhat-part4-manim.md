# Manim Technical Design: Spectral Seriation (SVD Approach)

## 1. Khởi tạo đối tượng (Objects Initialization)
* **Incidence Matrix ($A$):** Sử dụng `IntegerMatrix` làm nền tảng hoặc hệ thống `VGroup` chứa các `Square` để dễ dàng điều khiển màu sắc và vị trí độc lập khi trượt. 
* **Nhãn định danh (Labels):** * `Hàng`: Tên các di chỉ (Mộ 1, Mộ 2,...) đặt bên trái ma trận.
    * `Cột`: Tên các loại cổ vật (Gốm, Trang sức,...) đặt phía trên ma trận.
* **Biểu thức toán học:** Sử dụng `MathTex` cho công thức phân rã $A = U\Sigma V^T$ và class `Text` cho các văn bản/nhãn có chứa tiếng Việt để tránh lỗi biên dịch Font.

## 2. Các phân cảnh chính (Core Scenes)

### Scene 1: Ma trận xáo trộn (Initial State)
* Hiển thị ma trận $A$ với các phần tử $0$ và $1$ phân bổ ngẫu nhiên, không có cấu trúc.
* Trực quan hóa bằng các ô vuông màu (ví dụ: số 1 là màu tối, số 0 là màu nền) để chuẩn bị cho hiệu ứng Heatmap sau này.

### Scene 2: Cơ chế Phân rã (SVD Decomposition)
* Hiệu ứng tách (Split) ma trận $A$ thành ba khối $U, \Sigma, V^T$.
* **Focus Vector:** * Làm nổi bật (Highlight) cột thứ 2 của ma trận $U$ ($u_2$) và hàng thứ 2 của ma trận $V^T$ ($v_2$).
    * Sử dụng hiệu ứng `Indicate` hoặc thay đổi màu sắc để người xem tập trung vào hai "vector tọa độ" này.
    * Làm mờ các phần tử không liên quan để giảm nhiễu thị giác.

### Scene 3: Trích xuất mục tiêu (Target Extraction)
* Trích xuất các giá trị từ vector $u_2$ và $v_2$.
* Tính toán tọa độ/vị trí mục tiêu của các hàng và cột dựa trên giá trị tăng dần của hai vector này để chuẩn bị cho bước di chuyển.

### Scene 4: Hoán vị ma trận (Double Reordering)
* **Animation trượt hàng:** Di chuyển toàn bộ hàng của ma trận $A$ về vị trí mới dựa trên thứ tự đã sắp xếp của $u_2$ thông qua các hiệu ứng biến đổi tọa độ Y.
* **Animation trượt cột:** Di chuyển các cột dựa trên thứ tự của $v_2$ thông qua hiệu ứng biến đổi tọa độ X.
* Hiệu ứng này diễn ra đồng thời hoặc nối tiếp để người xem thấy sự hội tụ của dữ liệu.

### Scene 5: Lộ diện sự thật & Trục thời gian (Petrie Matrix & Timeline)
* Khi quá trình hoán vị kết thúc, dải chéo (diagonal band) sẽ tự động hiện ra.
* **Chuyển đổi Heatmap:** Xóa bỏ các con số $0/1$, thay thế bằng các ô màu cường độ mạnh tại vị trí số $1$, và vẽ một đường biên bao quanh dải chéo.
* **Cập nhật Timeline:** * Tạo một `NumberLine` đại diện cho trục thời gian bên dưới ma trận. 
    * Sử dụng đường gióng (DashedLine) để chiếu vị trí từ các hàng của ma trận (đã hoán vị) xuống trục số.
    * Xuất hiện các điểm (`Dot`) và nhãn di chỉ tương ứng trên trục, hiển thị rõ ràng trình tự các di chỉ khảo cổ đã được khôi phục.

## 3. Logic xử lý dữ liệu (Technical Logic)
* **Xử lý số liệu:** Sử dụng `numpy.linalg.svd` và `numpy.argsort` để tính toán tọa độ và mảng chỉ số thực tế trước khi render animation.
* **Định lượng:** Hiển thị một đồng hồ số bên cạnh ma trận để biểu diễn chỉ số `Bandwidth Score` hoặc `Stress Index` giảm dần khi các hàng/cột trượt vào đúng vị trí.