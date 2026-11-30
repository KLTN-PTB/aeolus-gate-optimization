# Aeolus Gate Optimization

[![Python 3.11](https://img.shields.io/badge/Python-3.11%20(64--bit)-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React 19](https://img.shields.io/badge/Frontend-React%2019%20%2B%20Vite%206-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![OR-Tools](https://img.shields.io/badge/Solver-OR--Tools%20CP--SAT-4285F4)](https://developers.google.com/optimization)
[![Streamlit](https://img.shields.io/badge/Dashboard-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)

Hệ thống **dự báo độ trễ chuyến bay** (Arrival/Departure) kết hợp **mô phỏng lượt quay đầu** và **tối ưu hóa phân cổng** tại sân bay quốc tế **Hartsfield–Jackson Atlanta (ATL)**. Dự án tích hợp đầy đủ engine lõi bằng Python (`src/`), ứng dụng web **FastAPI + React/TypeScript** (`web_dashboard/`) và dashboard **Streamlit** độc lập (`dashboard/`).

> [!NOTE]
> Bản phát hành hiện tại trên nhánh `main` (hợp nhất từ `release/dashboard-portable-20261022`) đóng gói sẵn mã nguồn, **25 checkpoint `.joblib`** (19 legacy + 6 profile đề cương), 3 model JSON legacy, dữ liệu demo và các bảng kịch bản phục vụ giao diện. Có thể cài đặt và chạy suy luận, tối ưu hóa và mô phỏng Monte Carlo ngay lập tức mà **không cần tải checkpoint ngoài hoặc huấn luyện lại**. Dữ liệu huấn luyện lịch sử toàn bộ, báo cáo nghiên cứu nội bộ và notebook không được đưa vào gói phát hành Git này.

---

## Mục lục

- [Tổng quan kiến trúc](#tổng-quan-kiến-trúc)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Cài đặt nhanh trên Windows](#cài-đặt-nhanh-trên-windows)
- [Hướng dẫn chạy demo Web Dashboard](#hướng-dẫn-chạy-demo-web-dashboard)
- [Hợp đồng dữ liệu đầu vào](#hợp-đồng-dữ-liệu-đầu-vào)
- [Hai profile mô hình & Giải thích TreeSHAP](#hai-profile-mô-hình--giải-thích-treeshap)
- [Kết quả đánh giá các mô hình dự đoán](#kết-quả-đánh-giá-các-mô-hình-dự-đoán)
- [Tối ưu hóa phân cổng, Benchmark & Monte Carlo](#tối-ưu-hóa-phân-cổng-benchmark--monte-carlo)
- [API Backend & Giao diện Streamlit](#api-backend--giao-diện-streamlit)
- [Phụ thuộc, Kiểm thử & Xác minh](#phụ-thuộc-kiểm-thử--xác-minh)
- [Xử lý sự cố thường gặp](#xử-lý-sự-cố-thường-gặp)

---

## Tổng quan kiến trúc

Hệ thống vận hành theo chu trình khép kín **Dự báo → Ghép lượt & Mô phỏng → Tối ưu phân cổng → Kiểm định ràng buộc độc lập**:

```mermaid
flowchart LR
  subgraph UI["Giao diện người dùng"]
    R["React 19 + Vite 6<br/>(web_dashboard/frontend)"]
    S["Streamlit App<br/>(dashboard/app.py)"]
  end

  subgraph Runtime["Web Backend (FastAPI + Worker)"]
    API["FastAPI API<br/>(web_dashboard/app.py)"]
    NORM["Chuẩn hóa & Kiểm tra Parquet<br/>(normalization.py, schedule_validation.py)"]
    PIPE["Job Worker & Pipeline<br/>(worker.py, pipeline.py)"]
    EXP["Benchmark & Monte Carlo<br/>(experiments.py, experiment_worker.py)"]
    STORE["SQLite Store & Export ZIP<br/>(storage.py, exports.py)"]
  end

  subgraph Core["Engine lõi (src/)"]
    DATA["Data & Access Guard<br/>(src/data/, src/features/)"]
    MODEL["Model Profiles & TreeSHAP<br/>(legacy_native / thesis_xgboost)"]
    SIM["Turn Pairing & Simulation<br/>(DualTurnEngine, NativeDualCorePipeline)"]
    OPT["Gate Solvers<br/>(Greedy, CP-SAT, SA, Hybrid)"]
    VERIFY["Independent Verifier<br/>(verify_hard_constraints_independently)"]
  end

  R --> API
  API --> NORM --> PIPE
  PIPE --> MODEL --> SIM --> OPT --> VERIFY --> STORE --> R
  API --> EXP --> OPT
  S --> DATA
  S --> SIM
  S --> OPT
```

### Các thực thể lõi của hệ thống

* **Miền bài toán tối ưu (`src/optimization/domain.py`)**: `Flight`, `Gate`, `GateResourceType` (cổng chính / bãi xa / bãi tràn), `FlightTimeWindow`, `GateAssignment`, `OptimizationResult`.
* **Cấu hình & Đánh giá (`src/optimization/config.py`, `evaluation.py`)**: `GateOptimizationConfig`, `evaluate_gate_assignment()`, cùng bộ kiểm tra độc lập bên ngoài solver `verify_hard_constraints_independently()`.
* **Kiểm soát rò rỉ dữ liệu & Holdout (`src/data/access_guard.py`, `temporal_protocol.py`)**: `assert_data_access_allowed()` bảo vệ chính sách phân hoạch theo thời gian và cách ly dữ liệu holdout năm **2024**.
* **Hợp đồng lượt bay & phân phối (`src/contracts/`)**: `FlightLeg`, `TurnPair`, `LegDirection`, `PredictiveDistribution` (`NGBoostStudentTDistribution`, `GaussianResidualDistribution`, `EmpiricalDistribution`, `QuantilePredictiveDistribution`).
* **Các bộ giải phân cổng (`src/optimization/solvers/`, `src/optimization/sa/`)**: `DeterministicGreedyGateSolver`, `CPSatGateSolver` (Google OR-Tools), `SimulatedAnnealingGateSolver`, `HybridGateSolver`.

---

## Cấu trúc thư mục

```text
aeolus-gate-optimization/
├── src/                        # Engine lõi: data, features, models, dependence, simulation, optimization, evaluation, audit, pipeline
│   ├── contracts/              # Hợp đồng dữ liệu chuyến bay, lượt quay đầu và phân phối xác suất
│   ├── data/                   # Nạp dữ liệu, chuẩn hóa múi giờ, kiểm tra rò rỉ và access guard
│   ├── features/               # Sinh đặc trưng bảng an toàn trước mốc T-2h cho Arrival và Departure
│   ├── models/                 # Định nghĩa mô hình điểm, phân vị, xác suất (NGBoost Student-T, XGBoost, Ridge)
│   ├── dependence/             # Lấy mẫu đồng thời: Independent (D0), Scenario Block (D1), Gaussian Copula (D2)
│   ├── simulation/             # DualTurnEngine, NativeDualCorePipeline, tổng hợp lượt và Monte Carlo
│   ├── optimization/           # Domain, adapter, evaluator, waiting mode và 4 bộ giải (Greedy, CP-SAT, SA, Hybrid)
│   ├── evaluation/             # Đánh giá CRPS/NLL/MAE/Brier, so sánh hạ nguồn và độ bền vững
│   ├── audit/                  # Kiểm toán giao thức, độ tươi mới artifact và kiểm tra hợp đồng
│   └── pipeline/               # Runner huấn luyện, thực nghiệm, xác minh và đóng gói profile đề cương
├── web_dashboard/              # Ứng dụng web chính (FastAPI backend + React/TypeScript frontend)
│   ├── app.py                  # FastAPI server và toàn bộ REST API endpoints
│   ├── normalization.py        # Kiểm tra file Parquet, ánh xạ alias cột BTS, lọc ATL và chuẩn hóa múi giờ
│   ├── pipeline.py             # Điều phối suy luận, ghép lượt, mô phỏng, giải tối ưu và xác minh kết quả
│   ├── thesis_profile.py       # Nạp, xác minh SHA-256 và giải thích TreeSHAP cho profile thesis_xgboost
│   ├── experiments.py          # Chạy benchmark thuật toán và mô phỏng Monte Carlo
│   ├── waiting_execution.py    # Chế độ chờ cổng hữu hạn (bounded wait)
│   └── frontend/               # Ứng dụng React 19 + TypeScript 5.7 + Vite 6 + Vitest
├── dashboard/                  # Ứng dụng Streamlit độc lập (6 trang + adapters + visualizers Plotly)
├── artifacts/                  # 25 checkpoint .joblib, 3 model JSON legacy, active_profile.json và bảng benchmark nhỏ
├── configs/                    # Cấu hình YAML cho pipeline huấn luyện, thực nghiệm và chính sách đặc trưng
├── data/                       # Dữ liệu demo raw Parquet và các kịch bản mô phỏng đã xử lý
├── scripts/                    # Launcher Windows (start_web_dashboard.cmd/.ps1) và các script nghiên cứu/kiểm thử
├── tests/                      # Bộ kiểm thử tự động (dashboard, web_dashboard, solver, contracts, audit)
├── requirements-app.txt        # Entry point cài đặt môi trường ứng dụng đầy đủ (Python 3.11)
└── pytest.ini                  # Chính sách thu thập test mặc định của pytest
```

---

## Cài đặt nhanh trên Windows

### Yêu cầu hệ thống

* **Git**
* **Python 3.11 (64-bit)** — bắt buộc để tương thích nhị phân với các checkpoint đã lưu và đã được kiểm chứng bởi launcher.
* **Node.js 22+** (kèm `npm`) để cài và build giao diện React.
* Kết nối Internet cho lần chạy `-Setup` đầu tiên. Sau khi cài Python/Node.js, mở lại PowerShell để cập nhật `PATH`.

### Cài đặt và khởi chạy lần đầu

```powershell
git clone --depth 1 https://github.com/KLTN-PTB/aeolus-gate-optimization.git
cd aeolus-gate-optimization
.\scripts\start_web_dashboard.cmd -Setup
```

> [!TIP]
> Cờ `--depth 1` chỉ tải bản mới nhất trên nhánh `main`, tránh tải các file lịch sử lớn trong lịch sử Git.

Lệnh `-Setup` tự động thực hiện tuần tự:
1. Tạo môi trường ảo `.venv` bằng Python 3.11 (64-bit) nếu chưa tồn tại.
2. Cài đặt thư viện từ [requirements-app.txt](requirements-app.txt) và kiểm tra xung đột bằng `pip check`.
3. Xác minh khả năng nạp checkpoint legacy (`NativeDualCorePipeline().load_and_verify_models()`) và kiểm tra tính toàn vẹn SHA-256 của profile đề cương (`validate_release()`).
4. Cài đặt gói frontend bằng `npm ci` và build giao diện vào `web_dashboard/frontend/dist/`.
5. Khởi chạy server tại **`http://127.0.0.1:8000`**.

Mở trình duyệt và truy cập `http://127.0.0.1:8000` (launcher không tự mở trình duyệt, notebook hay trình soạn thảo). Giữ cửa sổ terminal chạy khi sử dụng; nhấn `Ctrl+C` để dừng.

### Các tùy chọn dòng lệnh của launcher

| Lệnh | Hành vi |
| :--- | :--- |
| `.\scripts\start_web_dashboard.cmd` | Kiểm tra môi trường và profile đề cương, sau đó chạy server (tự build frontend nếu chưa có `dist/`). |
| `.\scripts\start_web_dashboard.cmd -Setup` | Cài/cập nhật toàn bộ dependency Python & Node, xác minh checkpoint, build frontend và chạy server. |
| `.\scripts\start_web_dashboard.cmd -Build` | Build lại giao diện React và khởi chạy server mà không cài lại thư viện Python. |
| `.\scripts\start_web_dashboard.cmd -Check` | Kiểm tra chỉ-đọc: Python 3.11, dependency, checkpoint và frontend build rồi thoát (không khởi động server). |
| `.\scripts\start_web_dashboard.cmd -Port 8001` | Khởi chạy web dashboard ở cổng thay thế khi cổng `8000` đang bận. |

> [!IMPORTANT]
> Chạy `-Check` độc lập, **không ghép** với `-Setup` hoặc `-Build`. Nên gọi [start_web_dashboard.cmd](scripts/start_web_dashboard.cmd) thay vì mở trực tiếp file `.ps1` để tránh Windows mở script bằng trình soạn thảo.

Khi cập nhật mã nguồn mới nhất từ Git:

```powershell
git pull --ff-only
.\scripts\start_web_dashboard.cmd -Setup
```

---

## Hướng dẫn chạy demo Web Dashboard

1. Mở trang **Tổng quan** tại `http://127.0.0.1:8000` và tải lên file demo có sẵn:
   [data/raw/ATL_20260701_02_schedule_raw.parquet](data/raw/ATL_20260701_02_schedule_raw.parquet)
   *(hoặc tải file lịch mẫu ngay từ nút trên giao diện qua `/api/example.parquet`)*.
2. Xem báo cáo kiểm tra đầu vào, chọn ngày vận hành **`2026-07-01`** (theo múi giờ `America/New_York`).
3. Thử luồng nhanh đầu tiên với **150 cổng chính**, **30 bãi xa** và bộ giải **Greedy** *(mặc định ban đầu của form là `150` cổng chính, `0` bãi xa và `CP-SAT`)*.
4. Để dùng bộ mô hình đề cương mới, nhấn **Chọn nhanh · Đề cương XGBoost + chờ cổng** (chỉ đổi `model_profile` sang `thesis_xgboost` và `gate_time_mode` sang `bounded_wait`, giữ nguyên các thông số sức chứa khác).
5. Chạy pipeline để xem dự báo độ trễ, giải thích TreeSHAP và biểu đồ Gantt phân cổng. Luôn đọc kết quả cùng trạng thái kiểm định ràng buộc độc lập.
6. Sau khi có kết quả run, chuyển sang **So sánh thuật toán** hoặc **Monte Carlo** để chạy thí nghiệm trên cùng tập dữ liệu và cấu hình đã lưu.

### Các trang trên Web Dashboard

| Trang | Chức năng chính |
| :--- | :--- |
| **Tổng quan** | Tải file Parquet, kiểm tra chất lượng dữ liệu, cấu hình thông số và kích hoạt pipeline. |
| **Dự báo độ trễ** | Kết quả dự báo đến/đi, cảnh báo phân loại theo ngưỡng lưu sẵn, bảng đối chiếu model và TreeSHAP. |
| **Lịch phân cổng** | Biểu đồ Gantt, bảng phân cổng chi tiết, lượt chiếm dụng cổng và chẩn đoán sức chứa. |
| **So sánh thuật toán** | Đánh giá song song **Greedy**, **CP-SAT**, **SA** và **Hybrid** trên cùng bài toán. |
| **Monte Carlo** | Kiểm định độ bền vững lịch cố định so với phân cổng lại qua 10–1.000 kịch bản biến động. |

> [!WARNING]
> File raw đi kèm chỉ bao phủ ngày khởi hành `01–02/07/2026` nên không phản ánh đầy đủ chuỗi quay đầu xuyên ngày trước/sau. **Không dùng** các file kịch bản đã xử lý trong `data/simulation/` để upload như file raw lên Web Dashboard.

---

## Hợp đồng dữ liệu đầu vào

Web Dashboard hỗ trợ tải lên **1 file Parquet tổng hợp** hoặc **2 file Parquet tách riêng chuyến đến/đi**. Bộ đọc ([web_dashboard/normalization.py](web_dashboard/normalization.py)) hỗ trợ chuẩn hóa tên cột tương đương theo chuẩn BTS:

| Cột | Bắt buộc | Ý nghĩa |
| :--- | :---: | :--- |
| `FL_DATE` | Có | Ngày khởi hành theo lịch tại sân bay xuất phát (`YYYY-MM-DD`). |
| `OP_CARRIER` | Có | Mã hãng hàng không khai thác. |
| `OP_CARRIER_FL_NUM` | Có | Số hiệu chuyến bay. |
| `ORIGIN`, `DEST` | Có | Mã sân bay xuất phát và sân bay đến. |
| `CRS_DEP_TIME`, `CRS_ARR_TIME` | Có | Giờ khởi hành / giờ đến theo lịch tại sân bay tương ứng (dạng `HHMM`). |
| `CRS_ELAPSED_TIME` | Có | Thời lượng bay theo lịch (phút). |
| `TAIL_NUM` | Tùy chọn | Số đuôi tàu bay để ghép cặp `ARR → DEP` cùng tàu (`INFERRED_PAIR`). |
| `ARR_DELAY`, `DEP_DELAY` | Tùy chọn | Chỉ dùng đối chiếu hậu kiểm nếu có; **tuyệt đối không đưa vào suy luận hay ghép chuyến**. |

### Giới hạn & Chính sách quản trị dữ liệu

* **Dung lượng & Quy mô**: Tổng dung lượng upload tối đa **500 MiB**; mỗi file không quá **5 triệu dòng** và **2 GiB** dữ liệu giải nén; mỗi ngày vận hành tối đa **3.000 lượt bay ATL**.
* **Múi giờ & Ghép lượt**: Mọi mốc thời gian được quy đổi về **`America/New_York`** (có xử lý DST). Các cặp ghép cùng `TAIL_NUM` có thời gian đỗ dài hơn **240 phút** sẽ được tách thành hai phiên (trả khách khi đến và đón khách trước khi đi) để mô phỏng việc kéo tàu ra bãi và tránh chiếm cổng ảo.
* **Chính sách cách ly Holdout 2024**: Mọi dữ liệu thuộc năm **2024** đều bị từ chối ở tầng kiểm tra cấu hình (`RunRequest`) nhằm tuân thủ nghiêm ngặt chính sách holdout khoa học của dự án.
* **Minh bạch lỗi**: Các chuyến ngoài ATL được tách thống kê riêng; các dòng ATL bị lỗi được báo cáo rõ ràng để người dùng xử lý, ứng dụng không âm thầm loại bỏ.

---

## Hai profile mô hình & Giải thích TreeSHAP

Dự án đóng gói sẵn hai profile dự báo, được quản lý và xác minh qua [artifacts/thesis_completion/active_profile.json](artifacts/thesis_completion/active_profile.json):

| Profile | Mã định danh | Thành phần mô hình | Nguồn biến động Monte Carlo |
| :--- | :--- | :--- | :--- |
| **Native hiện có** *(mặc định)* | `legacy_native` | **NGBoost Student-T** cho chuyến đến (`DEST=ATL`) + **XGBoost** cho chuyến đi (`ORIGIN=ATL`). | Lấy mẫu phân phối Student-T cho chuyến đến, giữ dự báo điểm cho chuyến đi. |
| **Đề cương · XGBoost** | `thesis_xgboost` (`full_20261022`) | **4 checkpoint XGBoost**: phân loại & hồi quy cho cả chuyến đến và chuyến đi + **2 ngân hàng sai số** (`arrival_residuals.joblib`, `departure_residuals.joblib`). | Lấy mẫu sai số đến/đi từ ngân hàng sai số dự đoán ngoài mẫu theo thời gian. |

### Quy tắc ngưỡng phân loại & TreeSHAP (`thesis_xgboost`)

* **Ngưỡng cảnh báo trễ ≥ 15 phút**: Sử dụng xác suất hiệu chuẩn và ngưỡng riêng đã chọn từ dự đoán ngoài mẫu năm 2022 (`0.2120` cho chuyến đến, `0.2124` cho chuyến đi) — **không** mặc định dùng ngưỡng `0.5` và không thay bằng so sánh phút trễ hồi quy.
* **Bảng đối chiếu 16 mô hình**: Hiển thị kết quả đánh giá lịch sử trên tập kiểm định **năm 2023**, không phải điểm đánh giá của file người dùng vừa upload.
* **Giải thích TreeSHAP**: Tính trực tiếp trên các checkpoint XGBoost của profile đề cương (hồi quy giải thích theo phút trễ có dấu; phân loại giải thích theo log-odds trước hiệu chỉnh xác suất).

---

## Kết quả đánh giá các mô hình dự đoán

> [!NOTE]
> Các bảng dưới đây trích xuất trực tiếp từ hai nguồn bằng chứng đóng gói trong repo: [active_profile.json](artifacts/thesis_completion/active_profile.json) (đánh giá lịch sử năm **2023** — `historical_2023_already_seen`, được hiển thị qua `/api/model-comparison`) và [regression_metrics.csv](artifacts/remediation/ml_validation/regression_metrics.csv) (đánh giá OOF 4-fold & 2023 cho các baseline). Đây là kết quả đánh giá lịch sử, không phải điểm đánh giá của file người dùng vừa upload.

### 1. Bộ 16 mô hình Profile Đề cương (Tập kiểm định lịch sử 2023)

#### Phân loại trễ ≥ 15 phút — Chuyến đến (`DEST = ATL`, `n = 332.741`, tỷ lệ trễ `16.70%`)

| Mô hình | Ngưỡng (`threshold`) | ROC-AUC | PR-AUC (`AP`) | F1 | Precision | Recall | Brier Score |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Linear (`arrival_classification_linear`) | `0.1830` | `0.6580` | `0.2851` | `0.3442` | `0.2307` | `0.6778` | `0.1332` |
| Random Forest (`arrival_classification_random_forest`) | `0.2245` | `0.6765` | `0.3126` | **`0.3569`** | **`0.2429`** | `0.6720` | `0.1358` |
| **XGBoost (`arrival_classification_xgboost`)** *(Active)* | `0.2120` | `0.6757` | `0.3143` | `0.3520` | `0.2355` | `0.6961` | `0.1358` |
| Stacking (`arrival_classification_stacking`) | `0.2091` | **`0.6803`** | **`0.3209`** | `0.3526` | `0.2335` | **`0.7199`** | `0.1362` |

#### Hồi quy phút trễ có dấu — Chuyến đến (`DEST = ATL`, `n = 332.741`)

| Mô hình | MAE (phút) | RMSE (phút) | $R^2$ |
| :--- | :---: | :---: | :---: |
| Linear (`arrival_regression_linear`) | **`22.7144`** | `55.0307` | `0.0112` |
| Random Forest (`arrival_regression_random_forest`) | `24.5152` | `55.0114` | `0.0119` |
| **XGBoost (`arrival_regression_xgboost`)** *(Active)* | `23.7854` | **`54.7394`** | **`0.0217`** |
| Stacking (`arrival_regression_stacking`) | `22.9593` | `54.9590` | `0.0138` |

#### Phân loại trễ ≥ 15 phút — Chuyến đi (`ORIGIN = ATL`, `n = 332.734`, tỷ lệ trễ `20.63%`)

| Mô hình | Ngưỡng (`threshold`) | ROC-AUC | PR-AUC (`AP`) | F1 | Precision | Recall | Brier Score |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Linear (`departure_classification_linear`) | `0.1904` | `0.6415` | `0.3220` | `0.3833` | `0.2672` | **`0.6783`** | `0.1564` |
| Random Forest (`departure_classification_random_forest`) | `0.2020` | `0.6705` | `0.3589` | `0.4064` | `0.3010` | `0.6256` | `0.1527` |
| **XGBoost (`departure_classification_xgboost`)** *(Active)* | `0.2124` | **`0.6763`** | **`0.3663`** | **`0.4100`** | `0.3087` | `0.6105` | **`0.1518`** |
| Stacking (`departure_classification_stacking`) | `0.2197` | `0.6706` | `0.3633` | `0.4075` | **`0.3092`** | `0.5975` | `0.1524` |

#### Hồi quy phút trễ có dấu — Chuyến đi (`ORIGIN = ATL`, `n = 332.734`)

| Mô hình | MAE (phút) | RMSE (phút) | $R^2$ |
| :--- | :---: | :---: | :---: |
| Linear (`departure_regression_linear`) | `17.9320` | `43.3136` | `0.0189` |
| Random Forest (`departure_regression_random_forest`) | `17.9618` | `43.3784` | `0.0160` |
| **XGBoost (`departure_regression_xgboost`)** *(Active)* | **`17.5585`** | **`43.0056`** | **`0.0328`** |
| Stacking (`departure_regression_stacking`) | `17.7453` | `43.2135` | `0.0234` |

### 2. Đối chiếu mô hình Baseline (OOF 4-fold & Selection 2023)

Trích từ [regression_metrics.csv](artifacts/remediation/ml_validation/regression_metrics.csv):

| Tác vụ & Tập đánh giá | Mô hình (`model_id`) | Họ mô hình | MAE (phút) | RMSE (phút) | Bias (phút) | Tail MAE ($\ge 15\text{m}$) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| `core_arrival` (`oof_4_fold_macro`) | `baseline_zero` | `constant_zero` | `19.4179` | `44.8685` | `1.0134` | `70.6956` |
| `core_arrival` (`oof_4_fold_macro`) | `baseline_median` | `constant_median` | `16.7576` | `45.7483` | `-8.9866` | `80.6956` |
| `core_arrival` (`oof_4_fold_macro`) | `arrival_linear_baseline_v1` | `linear` | `20.2421` | `45.5664` | `0.9551` | `70.5936` |
| `core_arrival` (`oof_4_fold_macro`) | `arrival_random_forest_baseline_v1` | `random_forest` | `19.7430` | `45.1968` | `0.9295` | `70.1505` |
| `core_arrival` (`oof_4_fold_macro`) | `arrival_hist_gradient_boosting_baseline_v1` | `hist_gradient_boosting` | `19.4320` | `45.1183` | `0.5628` | `70.8923` |
| `core_arrival` (`oof_4_fold_macro`) | `arrival_xgboost_baseline_v1` | `xgboost` | `20.2180` | `45.5967` | `0.9084` | `70.1053` |
| `core_arrival` (`oof_4_fold_macro`) | `arrival_weighted_ensemble_v1` | `ensemble` | `19.6200` | `45.1638` | `0.8864` | `70.5716` |
| `core_departure` (`development_selection_2023`) | `departure_ridge_baseline_v1` | `linear` | `17.9446` | `43.3079` | `-3.0923` | `49.8292` |
| `core_departure` (`development_selection_2023`) | `departure_xgboost_baseline_v1` | `xgboost` | `17.6017` | `43.0005` | `-3.0063` | `48.9086` |

---

## Tối ưu hóa phân cổng, Benchmark & Monte Carlo

### Thông số bài toán phân cổng (`web_dashboard/contracts.py`)

| Nhóm tham số | Tham số | Mặc định | Miền hợp lệ / Ghi chú |
| :--- | :--- | :---: | :--- |
| **Sức chứa** | Quy mô (`preset`) / Cổng chính (`contact_gates`) | `large` (`150`) | Sẵn có: `150` / `50` / `20`, hoặc `custom` (`1–300`). |
| **Sức chứa** | Bãi xa hữu hạn (`remote_gates`) | `0` | `0–100` vị trí (không mô phỏng kéo tàu ngược lại cổng). |
| **Thời gian** | Quay đầu tối thiểu (`min_turnaround_min`) | `45` phút | `15–180` phút giữa lượt đến và lượt đi ghép cặp. |
| **Thời gian** | Chiếm dụng chuyến lẻ (`default_dwell_min`) | `60` phút | `15–720` phút, bắt buộc `≥ min_turnaround_min`. |
| **Thời gian** | Thời gian đệm (`buffer_min`) | `15` phút | `0–120` phút sau khi tàu rời cổng trước lượt kế tiếp. |
| **Chờ cổng hữu hạn** | Chế độ (`gate_time_mode`) / Chờ tối đa | `fixed` / `30` phút | Khi bật `bounded_wait`: dịch đồng thời giờ vào & ra cổng (`0–120` phút); lượt chỉ có chuyến đi không được chờ. |
| **Trọng số mục tiêu** | Chờ cổng / Đổi cổng / Dùng bãi xa | `1` / `10` / `200` | Điểm phạt trên mỗi phút chờ, mỗi lần đổi cổng và mỗi lượt dùng bãi xa. |
| **Bộ giải** | Solver & Giới hạn thời gian (`time_limit_sec`) | `cpsat` / `30` giây | Pipeline: `cpsat`, `greedy`, `hybrid` (`1–120` giây, bật `greedy_fallback` mặc định). |

### Thí nghiệm Benchmark & Monte Carlo

| Chế độ (`mode`) | So sánh thuật toán (`benchmark`) | Mô phỏng Monte Carlo (`montecarlo`) |
| :--- | :--- | :--- |
| **Chạy nhanh (`quick`)** | Mặc định **5 giây/lượt** (4 thuật toán: `greedy`, `cpsat`, `sa`, `hybrid`). | Mặc định **20 kịch bản**, **2 giây/lượt**. |
| **Nghiên cứu (`research`)** | Mặc định **5 seed**, **30 giây/lượt**. | Mặc định **500 kịch bản**, **5 giây/lượt** (hỗ trợ `10–1.000` kịch bản). |

* Trong benchmark, **CP-SAT tắt fallback**; **SA** tính gộp bước tạo nghiệm Greedy khởi tạo; **Hybrid** tính gộp cả hai pha.
* Trong Monte Carlo:
  * **Lịch cố định (Fixed Plan)**: Giữ nguyên cổng và phút chờ của lịch ban đầu rồi đánh giá dưới biến động — phản ánh độ vững của lịch, không chạy lại solver.
  * **Phân cổng lại (Recourse / Re-assignment)**: Giải lại với toàn bộ thông tin kịch bản đã biết (đánh giá hồi cứu). Chi phí rủi ro của lịch cố định và chi phí quyết định khi phân cổng lại khác bản chất, không so sánh trực tiếp một-một.
* Các tác vụ nặng chạy độc lập ở backend worker và hỗ trợ **Dừng và lưu** (`/cancel`) hoặc **Tiếp tục phần còn lại** (`/resume`).

---

## API Backend & Giao diện Streamlit

### Các nhóm REST API chính (`web_dashboard/app.py`)

| Nhóm | Endpoints tiêu biểu |
| :--- | :--- |
| **Hệ thống & Profile** | `GET /api/health`, `GET /api/airport-profiles`, `GET /api/model-profiles`, `GET /api/model-comparison`, `GET /api/example.parquet` |
| **Dữ liệu đầu vào** | `POST /api/datasets`, `GET /api/datasets/{dataset_id}` |
| **Pipeline & Giải thích** | `POST /api/runs`, `GET /api/runs`, `GET /api/runs/{run_id}`, `GET /api/runs/{run_id}/results`, `GET /api/runs/{run_id}/explanation/{flight_id}`, `GET /api/runs/{run_id}/exports/{kind}` |
| **Thí nghiệm** | `POST /api/runs/{run_id}/experiments`, `GET /api/experiments/{eid}`, `GET /api/experiments/{eid}/results`, `POST /api/experiments/{eid}/cancel`, `POST /api/experiments/{eid}/resume`, `GET /api/experiments/{eid}/exports/{kind}` |

### Giao diện Streamlit độc lập (`dashboard/`)

Sau khi đã chạy `-Setup`, mở terminal mới tại thư mục gốc dự án để khởi chạy Streamlit tại **`http://127.0.0.1:8501`** (chạy độc lập với Web Dashboard ở cổng `8000`):

```powershell
.\.venv\Scripts\streamlit.exe run dashboard/app.py --server.headless true
```

Streamlit gồm **6 trang phân tích**:
1. `page_01_control_tower.py` — Control Tower tổng quan kịch bản.
2. `page_02_flight_intelligence.py` — Phân tích chuyến bay và độ trễ.
3. `page_03_gate_operations.py` — Vận hành cổng và biểu đồ Gantt.
4. `page_04_optimization_lab.py` — Phòng thí nghiệm so sánh thuật toán tối ưu.
5. `page_05_robustness_lab.py` — Kiểm định độ bền vững Monte Carlo.
6. `page_06_thesis_profile.py` — Theo dõi và kiểm chứng profile đề cương.

Các kịch bản có sẵn bao gồm lịch mặc định 120 lượt, kịch bản 85 lượt, 30 lượt quay đầu dual-core, stress test **1.500 lượt / 50 cổng** (`SCEN_2023_STRESS_1500_50.parquet`) và kịch bản tái hiện lịch sử BTS `01/07/2026` gồm 750 lượt đến + 750 lượt đi / 150 cổng (`SCEN_2026_07_01_1500_MOVEMENTS_150_GATES.parquet`, sử dụng thời gian thực tế để tái hiện, không xem là dự báo cho năm 2026).

> [!NOTE]
> File [Dashboard Wireframes HTML](dashboard/Dashboard%20Wireframes%20-%20Flight%20Delay%20%26%20Gate%20Reassignment.html) là tài liệu thiết kế tham khảo được đóng gói kèm repo, **không phải** ứng dụng chạy thực tế.

---

## Phụ thuộc, Kiểm thử & Xác minh

### Hệ thống file `requirements*.txt`

| File | Mục đích |
| :--- | :--- |
| [requirements-app.txt](requirements-app.txt) | **Khuyến nghị cho ứng dụng** — môi trường đầy đủ cho Web, Streamlit, model (XGBoost, LightGBM, NGBoost, SHAP) và solver (OR-Tools). |
| [requirements.txt](requirements.txt) | Bộ thư viện lõi dùng chung cho nghiên cứu và ứng dụng. |
| [requirements-web.txt](requirements-web.txt) | Phụ thuộc riêng cho FastAPI/Uvicorn (không đủ bộ ML khi cài độc lập). |
| [requirements-dashboard.txt](requirements-dashboard.txt) | Phụ thuộc riêng cho Streamlit/Plotly (không thay thế `requirements-app.txt`). |
| [requirements-binary.txt](requirements-binary.txt), [requirements-binary-v3.txt](requirements-binary-v3.txt) | Môi trường lịch sử cho các nhánh nghiên cứu phân loại nhị phân. |

### Chạy kiểm thử tự động

Kiểm thử backend Web Dashboard và Streamlit từ thư mục gốc (chính sách thu thập test nằm trong [pytest.ini](pytest.ini)):

```powershell
.\.venv\Scripts\python.exe -m pytest tests/web_dashboard tests/dashboard -q
```

Kiểm thử và build giao diện React (Vitest + TypeScript + Vite):

```powershell
cd web_dashboard\frontend
npm.cmd test
npm.cmd run build
```

> [!NOTE]
> Dữ liệu cục bộ phát sinh khi sử dụng web (dữ liệu chuẩn hóa, SQLite metadata, lượt chạy và file ZIP xuất ra) được lưu trong `artifacts/web_dashboard/` và đã được `.gitignore` loại trừ khỏi Git. Các lệnh test trên dành cho phạm vi ứng dụng dashboard; toàn bộ bộ test nghiên cứu có thể yêu cầu dữ liệu lịch sử chưa đóng gói trong nhánh phát hành.

---

## Xử lý sự cố thường gặp

| Hiện tượng | Cách khắc phục |
| :--- | :--- |
| Không tìm thấy Python 3.11 hoặc `.venv` dùng sai phiên bản | Cài đặt **Python 3.11 (64-bit)**, mở lại PowerShell, xóa `.venv` cũ nếu sai phiên bản rồi chạy lại `.\scripts\start_web_dashboard.cmd -Setup`. |
| Thiếu thư viện / lỗi import | Chạy lại `.\scripts\start_web_dashboard.cmd -Setup` tại thư mục gốc; không chỉ cài riêng `requirements-web.txt` hoặc `requirements-dashboard.txt`. |
| Thiếu checkpoint hoặc sai mã băm SHA-256 | Xác nhận đang ở đúng nhánh `main` (hoặc `release/dashboard-portable-20261022`) và khôi phục file từ Git; không tự sửa hash. |
| Mở file `.ps1` bị mở bằng Notepad/Editor | Luôn chạy qua `.\scripts\start_web_dashboard.cmd` trong PowerShell/CMD. |
| Cổng `8000` đang bị ứng dụng khác chiếm | Chạy `.\scripts\start_web_dashboard.cmd -Port 8001` và truy cập đúng URL in ra trên terminal. |
| Giao diện hiển thị bản cũ sau khi `git pull` | Dừng server, chạy lại `-Setup` (hoặc `-Build` nếu chỉ đổi frontend) và tải lại trình duyệt. |
| `-Check` báo chưa có frontend build | Chạy `-Setup` hoặc `-Build` trước; `-Check` chỉ kiểm tra và không tự build. |
| Upload file Parquet thất bại | Kiểm tra báo cáo đầu vào: đủ 8 cột bắt buộc, đúng định dạng raw, không chọn ngày thuộc năm `2024`, không vượt giới hạn `500 MiB` / `3.000` lượt ATL/ngày. |
| Solver chạm giới hạn thời gian hoặc chưa tìm thấy nghiệm | Kiểm tra chẩn đoán sức chứa, số bãi xa, thời gian đệm, chế độ chờ cổng và thử **Greedy** để kiểm chứng luồng. Tăng ngân sách thời gian không bảo đảm bài toán quá tải có nghiệm khả thi. |
