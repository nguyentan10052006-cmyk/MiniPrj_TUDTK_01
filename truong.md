## Giải pháp toán học
**Tư duy thuật toán:** Nó dựa trên 1 quy luật tự nhiên là: các món đồ đều có một vòng đời là **được phát minh, hưng thịnh và lỗi thời**.
Từ đó ta có thể thấy 2 ngôi mộ càng gần nhau về mặt thời gian thì sẽ có nhiều món đồ giống nhau. Nên ta đo lường độ giống nhau để vẽ lại trục thời gian.
**tại sao SVD giải quyết được:** khi ta có 100 cổ vật, thì mỗi ngôi mộ đang nằm trong không gian 100 chiều, não người không thể hình dung và các thuật toán sắp xếp cũng bất lực.
-  Khi đó SVD sẽ đóng vai trò là 1 bộ lọc nhiễu, đưa các chiều không gian lên 1 trục tọa độ duy nhất.
- nó tự động quét qua mớ hỗn độn và tìm ra hướng có sự biến thiên mạnh mẽ nhất.
- ở đây ta không phân biệt giàu nghèo mà chỉ quan tâm về thời gian nên trục tọa độ duy nhất mà dữ liệu chiếu xuống là vị trí tương đối của chúng trên dòng thời gian lịch sử.
### 1. Tiền xử lí (Chuẩn hóa dữ liệu):
- hành động: cân bằng ma trận hiện diện
- ý nghĩa: xóa bỏ chênh lệch giàu nghèo, như vua thì có thể có 1000 món đồ bên trong mộ nhưng dân thường chỉ có 1 2 món. nên phải chuẩn hóa về tỷ lệ phong cách (vd tỉ lệ gốm/đồng là bao nhiêu) từ đó mộ vua và dân thường cùng thời sẽ được xếp cạnh nhau.
### 2. phân rã SVD
- hành động: phân rã ma trận ban đầu thành các thành phần cốt lõi ($A = U\Sigma V^T$)
- đóng vai trò là bộ lọc nhiễu lịch sử.
- vì các dữ liệu luôn có nhiễu như trộm cắp, tảo mộ nên dùng SVD để lọc nhiễu, những giá trị suy biến mạnh mẽ nhất sẽ nằm ở đầu ma trận $\Sigma$  sẽ đại diện cho quy luật mạnh mẽ nhất chi phối dữ liệu. Mà trong khảo cổ là thời gian.
- Ma trận $U$ và $V^T$: $U$ chứa thông tin của các ngôi mộ, còn $V^T$ chứa thông tin của các cổ vật.
### 3. Xác định Vector tọa độ (Lựa chọn Fiedler vector) - "tìm trục phân cực"
- **hành động:** Sử dụng vector cột thứ hai của ma trận $U$ (ký hiệu là $u_2$) làm tọa độ cho thứ tự di chỉ, và vector hàng thứ hai của ma trận $V^T$ (ký hiệu là $v_2$) làm tọa độ cho thứ tự cổ vật.Chúng ta bỏ qua vector đầu tiên ($u_1, v_1$)
- **ý nghĩa:** Tại sao lại vứt bỏ vector 1? Vì nó chỉ chứa thông tin trung bình của toàn bộ tập dữ liệu  (ví dụ: nó chỉ cho ta biết mộ này to hay mộ này nhỏ, chứa nhiều hay ít đồ). Thông tin này vô nghĩa trong việc tìm dòng thời gian.
- Trong khi đó, vector thứ 2 ($u_2, v_2$) – hay còn gọi là Fiedler Vector – lại mang tính chất **phân cực** (nó chứa cả số âm và số dương). Nó sẽ tự động kéo các phong cách cũ (như đồ đá) về dải số âm ($-$), và đẩy các phong cách mới (như đồ đồng, đồ sắt) về dải số dương ($+$). Chính sự phân cực mạnh mẽ từ âm sang dương này đã tạo ra **trục thời gian tự nhiên** mà chúng ta đang tìm kiếm.

### 4. Cơ chế "Nhúng" (Embedding) - "ép phẳng không gian"
- **hành động:** SVD đóng vai trò như một bộ lọc nhiễu, "chiếu" các điểm dữ liệu từ không gian đa chiều lên một trục tọa độ duy nhất
- **ý nghĩa:** Giống như việc bạn rọi đèn pin vào một khối hình 3D phức tạp để lấy cái bóng 1D của nó trên mặt đất. SVD đã tính toán để cái bóng đó dàn trải ra rộng nhất theo sự khác biệt về phong cách lịch sử.
- Lúc này, mỗi ngôi mộ hay mỗi món đồ vật không còn là một mảng dữ liệu khổng lồ nữa. Nhờ vector $u_2$ và $v_2$, mỗi thực thể nhận được **một con số thực duy nhất**. Vị trí của các phần tử trên trục này chính là vị trí tương đối của chúng trên dòng thời gian lịch sử[cite: 26]. Khoảng cách giữa hai con số của hai ngôi mộ cho ta biết chúng cách xa nhau bao lâu về mặt niên đại.

### 5. Sắp xếp kép (Double Reordering) - "khôi phục trật tự"
- **hành động:** Hoán vị đồng thời các hàng của ma trận $A$ theo giá trị tăng dần của $u_2$ và các cột theo $v_2$.
- **ý nghĩa:** Ở bước này, ta đưa mớ lý thuyết đại số phức tạp về lại bài toán sắp xếp mảng (Sort) cơ bản nhất của lập trình. Mộ có điểm âm nhất (xưa nhất) bị đẩy lên đầu, mộ điểm dương nhất (mới nhất) rớt xuống cuối.
- **Khoảnh khắc:** Ban đầu ma trận chỉ là một mớ hỗn độn các số $0$ và $1$. Nhưng ngay khi được sort lại theo đúng tọa độ thời gian, kết quả là ma trận tự động hội tụ về dạng Petrie Matrix với dải chéo tập trung rõ nét. Dải chéo này là minh chứng toán học tuyệt đối: Thuật toán đã kết nối vòng đời sinh ra và lụi tàn của các cổ vật thành một **dòng chảy thời gian liên tục** từ quá khứ đến hiện tại.
