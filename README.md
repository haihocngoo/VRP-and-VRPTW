Vehicle Routing Problem (VRP & VRPTW)
Giới thiệu
Repository này lưu trữ báo cáo và mã nguồn thực nghiệm cho chủ đề Vehicle Routing Problem (VRP) và biến thể Vehicle Routing Problem with Time Windows (VRPTW) trong môn học Thiết kế đánh giá thuật toán.
Bài toán VRP tập trung vào việc xây dựng các tuyến đường tối ưu cho nhiều phương tiện nhằm phục vụ một tập khách hàng, sao cho tổng chi phí vận chuyển được giảm thiểu. Báo cáo mở rộng từ mô hình CVRP sang VRPTW, trong đó mỗi khách hàng có thêm ràng buộc về cửa sổ thời gian phục vụ.
Mục tiêu nghiên cứu
Trình bày mô hình toán học của bài toán VRP/CVRP.
Mở rộng mô hình sang bài toán VRPTW với ràng buộc thời gian.
Nghiên cứu và so sánh các nhóm thuật toán:
Exact method: Branch and Cut, Dynamic Programming.
Heuristic: Solomon Insertion Heuristic.
Metaheuristic: Large Neighborhood Search.
Đánh giá thực nghiệm trên các bộ dữ liệu nhỏ và bộ dữ liệu Solomon benchmark.
Nội dung chính
1. Bài toán VRP/CVRP
Báo cáo trình bày bài toán Capacitated Vehicle Routing Problem (CVRP) với các thành phần chính:
Depot trung tâm.
Tập khách hàng.
Nhu cầu của từng khách hàng.
Sức chứa phương tiện.
Chi phí hoặc khoảng cách di chuyển giữa các điểm.
Mục tiêu là tìm tập tuyến xe có tổng chi phí nhỏ nhất, đồng thời đảm bảo mỗi khách hàng được phục vụ đúng một lần và không xe nào vượt quá tải trọng cho phép.
2. Branch and Cut cho CVRP
Phương pháp Branch and Cut được sử dụng để giải bài toán CVRP bằng cách kết hợp:
Mô hình quy hoạch nguyên.
Ràng buộc loại bỏ chu trình con.
Capacity cuts.
Chiến lược phân nhánh.
Heuristic khởi tạo nghiệm.
Kết quả thực nghiệm cho thấy Branch and Cut hoạt động tốt trên các bộ dữ liệu CVRP quy mô nhỏ và vừa, nhưng thời gian chạy phụ thuộc mạnh vào cấu trúc dữ liệu và độ chặt của ràng buộc.
3. Bài toán VRPTW
VRPTW mở rộng VRP bằng cách bổ sung ràng buộc cửa sổ thời gian. Mỗi khách hàng có:
Thời điểm sớm nhất có thể bắt đầu phục vụ.
Thời điểm muộn nhất được phép phục vụ.
Thời gian phục vụ.
Nhu cầu hàng hóa.
Một tuyến xe hợp lệ phải thỏa mãn đồng thời ràng buộc tải trọng, ràng buộc thứ tự di chuyển và ràng buộc thời gian.
4. Các thuật toán cho VRPTW
Dynamic Programming
Dynamic Programming được sử dụng để tìm nghiệm chất lượng cao trên các instance nhỏ. Phương pháp này có khả năng cho nghiệm tốt nhưng dễ gặp hiện tượng bùng nổ trạng thái khi số lượng khách hàng tăng.
Branch and Cut cho VRPTW
Branch and Cut được điều chỉnh để xử lý thêm ràng buộc time window. Tuy nhiên, thực nghiệm cho thấy việc bổ sung cửa sổ thời gian làm không gian nghiệm tăng mạnh, khiến cây tìm kiếm phát triển nhanh và khó hội tụ trên các instance lớn.
Solomon Insertion Heuristic
Solomon Insertion là heuristic xây dựng nghiệm nhanh cho VRPTW. Thuật toán bắt đầu bằng cách chọn khách hàng hạt giống, sau đó lần lượt chèn các khách hàng chưa phục vụ vào vị trí hợp lệ tốt nhất trong tuyến hiện tại.
Ưu điểm chính là tốc độ rất nhanh và dễ cài đặt, phù hợp để tạo nghiệm ban đầu.
Large Neighborhood Search
Large Neighborhood Search là metaheuristic cải thiện nghiệm dựa trên hai thao tác chính:
Destroy: loại bỏ một số khách hàng khỏi nghiệm hiện tại.
Repair: chèn lại các khách hàng vào vị trí hợp lệ tốt nhất.
Trong báo cáo, LNS được dùng để cải thiện nghiệm ban đầu, giúp giảm tổng quãng đường di chuyển so với Solomon Insertion.
Bộ dữ liệu thực nghiệm
Báo cáo sử dụng ba nhóm dữ liệu chính:
ACVRP
Dữ liệu thuộc nhóm Asymmetric Capacitated Vehicle Routing Problem.
Biểu diễn dưới dạng ma trận chi phí đầy đủ.
Gồm 11 bộ dữ liệu có kích thước khoảng 20 đến 40 đỉnh.
VRPTW dataset nhỏ
Gồm 5 nhóm dữ liệu dùng để kiểm chứng thuật toán:
Nhóm dữ liệu	Ràng buộc trọng tâm	Mục tiêu đánh giá
Cluster_Tight_TW	Cửa sổ thời gian hẹp	Độ chính xác lập lịch
Random_Sparse	Khoảng cách địa lý	Tối ưu hóa lộ trình
Mixed_RC	Cấu trúc hỗn hợp	Độ ổn định thuật toán
Capacity_Heavy	Sức chứa xe	Khả năng tối ưu tải trọng
Ultra_Tight_TW	Thời gian cực hạn	Tính bền vững của nghiệm
Solomon benchmark
Bộ dữ liệu Solomon được dùng để đánh giá Solomon Insertion và LNS trên các nhóm:
C-series: khách hàng phân cụm.
R-series: khách hàng phân bố ngẫu nhiên.
RC-series: kết hợp giữa phân cụm và ngẫu nhiên.
Kết quả thực nghiệm nổi bật
So sánh Solomon Insertion và LNS trên Solomon benchmark
Nhóm	Solomon - Số xe TB	Solomon - Quãng đường TB	LNS - Số xe TB	LNS - Quãng đường TB
C1	10.44	1002.27	10.56	870.63
C2	10.00	1106.74	10.50	989.67
R1	14.33	1437.11	14.08	1238.27
R2	8.00	1283.52	10.64	1023.66
RC1	14.12	1577.06	14.12	1437.70
RC2	9.00	1425.26	10.62	1204.76
Nhìn chung, LNS cho quãng đường trung bình thấp hơn Solomon Insertion trên tất cả các nhóm dữ liệu. Tuy nhiên, LNS có thể sử dụng số xe trung bình cao hơn ở một số nhóm, cho thấy thuật toán có xu hướng ưu tiên giảm tổng quãng đường hơn là giảm số lượng xe.
Nhận xét chung
Branch and Cut phù hợp với CVRP quy mô nhỏ và vừa.
Khi áp dụng cho VRPTW, Branch and Cut gặp khó khăn do ràng buộc time window làm không gian nghiệm tăng mạnh.
Dynamic Programming cho nghiệm tốt trên dữ liệu nhỏ nhưng khó mở rộng.
Solomon Insertion rất nhanh, phù hợp để tạo nghiệm ban đầu.
LNS cải thiện đáng kể chất lượng nghiệm, đặc biệt về tổng quãng đường di chuyển.
Cấu trúc project đề xuất
```text
VRP-and-VRPTW/
│
├── main.tex          # File LaTeX của báo cáo
├── husthesis.sty     # File style hỗ trợ định dạng báo cáo
├── image.png         # Hình ảnh/logo sử dụng trong báo cáo
├── main.py           # File Python cài đặt hoặc chạy thuật toán
└── README.md         # Mô tả project
```
Cách biên dịch báo cáo LaTeX
Có thể biên dịch báo cáo bằng `pdflatex`:
```bash
pdflatex main.tex
```
Hoặc dùng `latexmk`:
```bash
latexmk -pdf main.tex
```
Sau khi biên dịch, file PDF kết quả sẽ được tạo ra từ `main.tex`.
Cách chạy file Python
Nếu project có file Python chính là `main.py`, có thể chạy bằng lệnh:
```bash
python main.py
```
Nếu chương trình có tham số đầu vào, ví dụ đường dẫn dataset, có thể chạy theo dạng:
```bash
python main.py --data path/to/dataset
```
Tài liệu tham khảo
Toth, P., & Vigo, D. (2002). The Vehicle Routing Problem.
Solomon, M. (1987). Algorithms for the Vehicle Routing and Scheduling Problems with Time Window Constraints.
Bard, J. F., Huang, L., Dror, M., & Jaillet, P. (1998). A branch and cut algorithm for the VRP with satellite facilities.
