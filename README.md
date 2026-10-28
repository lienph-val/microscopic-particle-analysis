Cấu trúc thư mục của project:
```
microscopic-particle-analysis/
├── data/
│   ├── processed
│   └── raw 
├── src/
│   ├── preprocessing.ipynb
│   └── ...
└── README.md
```
Link dataset: https://www.kaggle.com/datasets/peterwarren/voronoi-artificial-grains-gen
```text
data/raw/
├── AG/           # Ảnh hạt nhân tạo Voronoi
├── AGMask/       # Mask nhãn lý tưởng cho hạt nhân tạo
├── RG/           # Ảnh kính hiển vi thực tế (Thép 316L)
├── RGMask/       # Mask nhãn vẽ tay thủ công cho hạt thực tế
├── THRESH_PRE/   # Kết quả phân đoạn bằng phương pháp Phân ngưỡng (Baseline)
├── GRAD_PRE/     # Kết quả phân đoạn bằng phương pháp Gradient/Canny (Baseline)
└── HED_PRE/      # Kết quả phân đoạn bằng mô hình Học sâu HED (Baseline)
```
#### A. Nhóm Dữ liệu Thực tế (Real World Micrographs)
* **`RG/` (Real Grains):** 
  * **Loại dữ liệu:** Ảnh đầu vào chính ($X$).
  * **Số lượng & Quy cách:** 480 ảnh JPG ($400 \times 300$), chia thành 40 nhóm (Group 1–40). Mỗi nhóm gồm 12 mảnh xếp theo lưới 3 hàng $\times$ 4 cột (ví dụ: `RG1_1_1.jpg` đến `RG1_3_4.jpg`).
  * **Đặc điểm:** Ảnh chụp vi cấu trúc hợp kim thép 316L. Chứa các nhiễu bề mặt thực tế như vết tẩm ăn mòn (etching), vết xước gia công cơ học, dải chiếu sáng không đều và các ranh giới hạt phức tạp.
* **`RGMask/` (Real Grain Mask):** 
  * **Loại dữ liệu:** Nhãn đối chiếu chuẩn (Ground Truth $Y$).
  * **Số lượng & Quy cách:** 480 ảnh JPG ($400 \times 300$), tương ứng 1-1 với `RG/` (ví dụ: `RGMask1_1_1.jpg`).
  * **Đặc điểm:** Mặt nạ nhị phân gán nhãn thủ công (vẽ bằng Paint). Dùng làm chuẩn để đánh giá độ chính xác (IoU, Dice Score, F1-Score) cho thuật toán.

#### B. Nhóm Dữ liệu Giả lập (Synthetic Voronoi Data)
* **`AG/` (Artificial Grains):** 
  * **Loại dữ liệu:** Ảnh giả lập ($X_{\text{synth}}$).
  * **Đặc điểm:** Ảnh vi cấu trúc được tổng hợp từ thuật toán phân chia không gian Voronoi Tessellation. Hạt dạng đa giác lồi, bề mặt đồng nhất và không có nhiễu vật lý.
* **`AGMask/` (Artificial Grain Mask):** 
  * **Loại dữ liệu:** Nhãn đối chiếu lý tưởng ($Y_{\text{synth}}$).
  * **Đặc điểm:** Ranh giới Voronoi toán học chuẩn xác 100%. Dùng để kiểm thử (benchmark) các công thức trích xuất thông số định lượng ($A, D_{\text{eq}}$, độ tròn $C$) trong điều kiện hoàn hảo.

#### C. Nhóm Kết quả Dự đoán Đối chứng (Baseline Predictions)
Các thư mục này chứa sản phẩm đã qua xử lý do tác giả bộ dữ liệu thực hiện sẵn để làm mốc so sánh (Benchmark):
* **`THRESH_PRE/`:** Kết quả phân đoạn biên hạt bằng các thuật toán phân ngưỡng truyền thống (Otsu / Adaptive Thresholding).
* **`GRAD_PRE/`:** Kết quả phân đoạn biên hạt bằng các phương pháp dựa trên độ dốc gradient (Canny Edge / Sobel).
* **`HED_PRE/`:** Kết quả phân đoạn biên hạt thu được từ mô hình học sâu HED (Holistically-Nested Edge Detection).
