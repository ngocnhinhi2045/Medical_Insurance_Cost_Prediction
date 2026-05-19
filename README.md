# 🏥 Medical Insurance Cost Prediction (Dự Đoán Chi Phí Bảo Hiểm Y Tế)

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)

## 📌 Giới thiệu dự án
Dự án ứng dụng các thuật toán Học máy (Machine Learning) để phân tích và dự đoán chi phí bảo hiểm y tế cá nhân dựa trên các đặc điểm nhân khẩu học và tình trạng sức khỏe. Mục tiêu của dự án là xây dựng một công cụ dự đoán nhanh chóng, hỗ trợ các công ty bảo hiểm đưa ra báo giá tự động và giúp người dùng ước tính được khoản chi phí y tế tiềm năng của mình để có kế hoạch tài chính phù hợp.

**Thành viên thực hiện - Nhóm 3:**

## 🗃️ Mô tả bộ dữ liệu (Dataset Description)
Bộ dữ liệu `medical_insurance.csv` chứa thông tin nhân khẩu học và chỉ số sức khỏe cá nhân được sử dụng để huấn luyện mô hình bao gồm các thuộc tính sau:

| Tên thuộc tính | Kiểu dữ liệu | Ý nghĩa | Chi tiết dữ liệu |
| :--- | :--- | :--- | :--- |
| `age` | Số nguyên (Numeric) | Tuổi tác | Tuổi của người tham gia bảo hiểm |
| `sex` | Phân loại (Categorical) | Giới tính | Giới tính của đối tượng (`male` / `female`) |
| `bmi` | Số thực (Numeric) | Chỉ số khối cơ thể | Chỉ số BMI ($kg/m^2$), đánh giá mức độ gầy, béo hoặc lý tưởng |
| `children` | Số nguyên (Numeric) | Số lượng con cái | Số lượng con hoặc người phụ thuộc được bảo hiểm bảo vệ |
| `smoker` | Phân loại (Categorical) | Tình trạng hút thuốc | Xác định đối tượng có hút thuốc hay không (`yes` / `no`) |
| `region` | Phân loại (Categorical) | Khu vực địa lý | Vùng sinh sống tại Mỹ (`northeast`, `northwest`, `southeast`, `southwest`) |
| `charges` | Số thực (Numeric) | Chi phí bảo hiểm | Khoản chi phí y tế cá nhân thực tế được chi trả (**Biến mục tiêu - Target**) |

## 🛠️ Quy trình thực hiện (Workflow)
![Workflow](assets/WorkFlow.png)

1. **Thu thập & Tiền xử lý dữ liệu:** Làm sạch dữ liệu, xử lý các giá trị thiếu (missing values) và loại bỏ dữ liệu trùng lặp.
2. **Khám phá dữ liệu (EDA):** Phân tích sự tương quan giữa các biến số (Tuổi, Giới tính, BMI, Số con, Tình trạng hút thuốc, Khu vực) ảnh hưởng đến chi phí bảo hiểm thông qua biểu đồ trực quan (Heatmap, Scatter plot).
3. **Mã hóa & Chuẩn hóa (Feature Engineering):** Chuyển đổi các biến phân loại (Categorical) sang dạng số và chuẩn hóa (Scaling) dữ liệu bằng thư viện Scikit-Learn.
4. **Huấn luyện mô hình (Model Training):** Xây dựng và so sánh hiệu suất của 4 thuật toán hồi quy:
   * Linear Regression
   * Random Forest Regressor
   * XGBoost
   * Gradient Boosting Regressor
5. **Triển khai (Deployment):** Đóng gói mô hình tốt nhất bằng thư viện `pickle` và xây dựng giao diện ứng dụng web tương tác bằng **Streamlit**.

## 🧠 Đánh giá mô hình & Insights
Dựa trên các chỉ số đánh giá hiệu suất (MAE, MSE, RMSE, R-squared), các mô hình đã cho ra kết quả như sau:

![DanhGia1](assets/DanhGia1.png)
![DanhGia2](assets/DanhGia2.png)

* **🏆 Random Forest Regressor:** Là mô hình **hoạt động xuất sắc nhất**, ghi nhận các chỉ số sai số (MAE, RMSE) thấp nhất và chỉ số tương quan (R-squared) cao nhất, đạt **0.90**.
* **Gradient Boosting & XGBoost:** Đạt hiệu suất ở mức khá, bám sát đường chéo dự đoán thực tế nhưng chưa tối ưu bằng Random Forest đối với riêng bộ dữ liệu này.
* **Linear Regression:** Có hiệu suất thấp nhất do dữ liệu y tế thực tế mang nhiều tính phi tuyến tính (non-linear).

**📌 Data Insights quan trọng thu được:**
* **Hút thuốc (Smoker):** Là yếu tố có trọng số ảnh hưởng lớn nhất đến chi phí bảo hiểm. Nhóm người hút thuốc có mức phí y tế cao vọt và tạo thành một cụm biệt lập hoàn toàn so với nhóm không hút thuốc trên biểu đồ phân tán.
* **Chỉ số BMI & Tuổi tác:** Có sự tương quan thuận với chi phí bảo hiểm. Đặc biệt, những người có BMI cao (>30) kết hợp với thói quen hút thuốc sẽ đẩy nguy cơ bệnh lý tăng mạnh, khiến chi phí bảo hiểm bị lũy tiến tăng theo cấp số nhân.

## 🚀 Triển khai ứng dụng (Web App)
Mô hình Random Forest tốt nhất được dùng để tích hợp vào ứng dụng web.
* Ứng dụng cung cấp giao diện trực quan, cho phép người dùng nhập các thông số cá nhân (Tuổi, BMI, Giới tính, Tình trạng hút thuốc...).
* Hệ thống sẽ xử lý và hiển thị ngay lập tức con số ước tính về chi phí bảo hiểm dự kiến.

![Streamlit App Preview](assets/web.png)

## 📂 Cấu trúc thư mục (Repository Structure)
```text
├── data/
│   └── medical_insurance.csv    
├── notebooks/
│   └── Preprocessing &EDA & Training Models.ipynb          # File source code chính (Data Processing & EDA & Training Models)
├── assets/                  # Hình ảnh minh họa 
└── README.md
