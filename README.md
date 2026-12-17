EpiNet – Mô phỏng lây nhiễm và chiến lược tiêm chủng trên mạng
___________________________________________________________________________________________________________

Nội dung giáo trình: 4.1 Khái niệm cơ bản, bậc đỉnh; 4.3 Liên thông, BFS; 4.3.3 Đỉnh cắt và tính vững chắc
Dạng sản phẩm: Ứng dụng web mô phỏng phục vụ giảng dạy và phân tích chính sách
Công nghệ gợi ý: Python (lõi mô phỏng); FastAPI; React + thư viện vẽ đồ thị; WebWorker cho mô phỏ
Mức độ: ★★★☆ (khó) || Quy mô nhóm: 3–4 sinh viên

1. Bối cảnh và mục tiêu
Dịch bệnh, tin giả hay mã độc lan truyền theo cấu trúc mạng tiếp xúc. Cấu trúc mạng quyết định tốc độ
lây lan và hiệu quả của biện pháp can thiệp. Đề tài phát triển Dự án 4.2 của giáo trình thành ứng dụng web
mô phỏng mô hình SIR trên các loại mạng khác nhau và so sánh chiến lược tiêm chủng với cùng số liều.

2. Mô hình toán học
Mạng tiếp xúc 𝐺 = (𝑉 , 𝐸). Mỗi đỉnh có trạng thái trong {𝑆, 𝐼, 𝑅}. Ở mỗi bước thời gian rời rạc, một đỉnh
𝐼 lây cho mỗi láng giềng 𝑆 với xác suất 𝛽 và chuyển sang 𝑅 với xác suất 𝛾. Tiêm chủng là chọn tập 𝑊 ⊆ 𝑉 ,
41
|𝑊| ≤ 𝑘, đặt sẵn trạng thái 𝑅; mục tiêu cực tiểu kỳ vọng số đỉnh từng nhiễm bệnh. Các mô hình mạng:
Erdős–Rényi 𝐺(𝑛, 𝑝), Watts–Strogatz, Barabási–Albert. Trong xấp xỉ trường trung bình không đồng nhất,
ngưỡng dịch tỷ lệ với ⟨𝑘⟩/⟨𝑘2
⟩, giải thích vì sao mạng phi tỷ lệ có ngưỡng rất thấp. Trên mô hình cấu hình,
khi mỗi cạnh truyền bệnh độc lập với xác suất 𝒯, dịch lớn chỉ xảy ra khi 𝒯 > 𝒯𝑐 = ⟨𝑘⟩/(⟨𝑘2⟩ − ⟨𝑘⟩)
(Newman, 2002).

3. Yêu cầu chức năng
F1. Sinh mạng theo ba mô hình hoặc nhập mạng thật (danh sách cạnh); hiển thị phân bố bậc, hệ số phân
cụm, đường kính.
F2. Mô phỏng SIR với tham số điều chỉnh; hoạt cảnh lan truyền trên đồ thị; đường cong 𝑆(𝑡), 𝐼(𝑡), 𝑅(𝑡)
trung bình qua nhiều lần chạy và dải tin cậy.
F3. Chiến lược tiêm chủng: ngẫu nhiên, theo bậc, theo độ trung gian, theo đỉnh cắt, “tiêm cho láng giềng”
(acquaintance immunization).
F4. So sánh chiến lược bằng biểu đồ quy mô dịch theo số liều.
F5. Mô hình SEIR, SIR thời gian liên tục; mạng nhiều lớp (gia đình, trường học, nơi làm việc) với hệ số
lây riêng; chiến lược tiêm chủng tham lam có đánh giá Monte Carlo.

4. Yêu cầu về thuật toán và chứng minh
T1. Cài đặt các bộ sinh mạng trong thời gian tuyến tính theo số cạnh (Batagelj và Brandes, 2005); chứng minh bậc trung bình kỳ vọng của 𝐺(𝑛, 𝑝) bằng (𝑛 − 1)𝑝 và kiểm chứng thực nghiệm phân bố bậc của mô hình Barabási–Albert.

T2. Cài đặt thuật toán Brandes tính độ trung gian 𝒪(|𝑉 ||𝐸|) và thuật toán Tarjan tìm đỉnh cắt; chứng minh tính đúng của tiêu chí low.

T3. Chứng minh rằng khi 𝛾 = 1 (mỗi đỉnh nhiễm đúng một bước), tập đỉnh từng nhiễm có cùng phân phối với thành phần liên thông chứa nguồn trong đồ thị con thu được bằng cách giữ mỗi cạnh độc lập với xác suất 𝛽 (thẩm thấu cạnh).

T4. Thuật toán Newman–Ziff (2000): cấu trúc hợp–tìm với hợp theo hạng và nén đường tính kích thước thành phần lớn nhất cho mọi mức thẩm thấu trong một lần quét; chứng minh tính đúng của cấu trúc hợp–tìm (ứng viên M6), trình bày phân tích khấu hao 𝒪(𝛼(𝑛)) mỗi thao tác (Tarjan, 1975).

T5. Mô phỏng hướng sự kiện cho SIR thời gian liên tục bằng hàng đợi ưu tiên, 𝒪((|𝑉 | + |𝐸|)log |𝑉 |) mỗi lần chạy; lập luận tương đương về phân phối với thuật toán Gillespie khi các thời gian có phân phối mũ; xác định số lần lặp để sai số chuẩn nhỏ hơn ngưỡng cho trước.

T6. Rút ra 𝒯𝑐 trên mô hình cấu hình bằng quá trình phân nhánh và hàm sinh. Chỉ ra bằng phản ví dụ rằng hàm “số đỉnh được cứu” theo tập tiêm chủng nói chung không dưới môđun (khác bài toán cực đại ảnh hưởng của Kempe, Kleinberg và Tardos, 2003), nên tham lam không có bảo đảm 1 − 1/𝑒; cài đặt tham lam với đánh giá lười (CELF, Leskovec và cộng sự, 2007).


5. Dữ liệu và tiêu chí nghiệm thu
N1. Mạng tổng hợp đến 106 đỉnh và mạng thật công khai (mạng tiếp xúc SocioPatterns, các mạng xã hội
trong SNAP); mỗi cấu hình chạy ít nhất 1 000 lần với hạt giống ghi lại; một lần mô phỏng trên mạng
106 cạnh dưới 2 giây.
N2. Đối chứng phân phối quy mô dịch với thư viện EoN (Miller và Ting) bằng kiểm định Kolmogorov–
Smirnov; chỉ số trung tâm khớp NetworkX trên mạng nhỏ.
N3. Với phân bố bậc có phương sai hữu hạn, ngưỡng ước lượng bằng Newman–Ziff khớp 𝒯𝑐lý thuyết
với sai số tương đối không quá 10 %.42
N4. Báo cáo trả lời câu hỏi của giáo trình (chiến lược hiệu quả nhất với cùng số liều trên từng loại mạng;
vì sao mạng phi tỷ lệ dễ tổn thương trước tấn công có chủ đích), có so sánh tham lam CELF.


6. Hướng mở rộng
▷ Phá vỡ mạng tối ưu (network dismantling): chiến lược ảnh hưởng tập thể (Morone và Makse, 2015)
hoặc truyền niềm tin (Braunstein và cộng sự, 2016); so sánh với tham lam CELF.
▷ Truy vết nguồn lây từ ảnh chụp trạng thái nhiễm bằng độ trung tâm tin đồn (Shah và Zaman, 2011);
đánh giá xác suất xác định đúng nguồn.

