# Predicting Student Outcomes in VLEs

Dự án phân tích trực quan dữ liệu OULAD và so sánh Logistic Regression, Decision Tree, Random Forest, XGBoost để dự đoán kết quả học tập.

## 1. Cài đặt sau khi clone/pull

Yêu cầu: **Python 3.12**, Git. Mở terminal tại thư mục gốc repo (nơi có `requirements.txt`).

### macOS / Linux

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name dv-f --display-name "Python (DV-F)"
python -m jupyter notebook
```

### Windows (PowerShell)

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name dv-f --display-name "Python (DV-F)"
python -m jupyter notebook
```

Nếu đã có `.venv`, không cần tạo lại; chỉ kích hoạt và chạy lại lệnh cài `requirements.txt` sau khi pull nếu dependency thay đổi. Trong Jupyter/VS Code, chọn kernel **Python (DV-F)**.

## 2. Chạy phân tích

Repo có sẵn `final_data.csv`, nên có thể chạy thẳng **`modeling.ipynb` → Run All** mà không cần tải dữ liệu gốc.

- Chạy từ thư mục gốc repo để notebook tìm được CSV.
- Notebook huấn luyện bốn mô hình, hiển thị chỉ số/biểu đồ và xuất ảnh vào `figures/`.
- Không cần GPU cho notebook này.

Hoặc thực thi bằng terminal sau khi kích hoạt môi trường:

```bash
python -m jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1200 modeling.ipynb
```

Lệnh trên cập nhật output trực tiếp trong notebook. Kết quả chạy lại có thể khác nếu dữ liệu hoặc môi trường thay đổi.

## 3. Tạo lại dữ liệu (tùy chọn)

Chỉ cần bước này nếu muốn chạy lại tiền xử lý từ đầu và có `preprocess.ipynb` trong bản repo đã tải về.

1. Tải và giải nén OULAD: https://analyse.kmi.open.ac.uk/open_dataset/
2. Đặt bảy file sau trong cùng một thư mục:
   - `courses.csv`
   - `assessments.csv`
   - `vle.csv`
   - `studentInfo.csv`
   - `studentRegistration.csv`
   - `studentAssessment.csv`
   - `studentVle.csv`
3. Sửa biến `path` trong cell đầu của `preprocess.ipynb` thành đường dẫn đến thư mục dữ liệu trên máy bạn. Thay cả đoạn đường dẫn dự phòng nếu cần; notebook hiện dùng đường dẫn tuyệt đối của máy tác giả.
4. Chạy `preprocess.ipynb` → Run All, rồi chạy lại `modeling.ipynb`.

Tiền xử lý sẽ ghi lại `final_data.csv` và `original.csv`. Dữ liệu VLE gốc lớn, nên bước này cần nhiều RAM và thời gian hơn chạy mô hình trên CSV đã xử lý.

## 4. Lỗi thường gặp

- **Không tìm thấy CSV:** kiểm tra terminal/Jupyter đang mở ở thư mục gốc repo.
- **Thiếu thư viện:** kiểm tra kernel đang dùng `.venv`, rồi chạy `python -m pip install -r requirements.txt`.
- **XGBoost báo thiếu `libomp.dylib` trên macOS:** nếu đã có Homebrew, chạy `brew install libomp`, rồi khởi động lại kernel.
- **Xung đột thư viện do `PYTHONPATH` bên ngoài:** trên macOS/Linux, chạy `unset PYTHONPATH` trước khi mở Jupyter.
