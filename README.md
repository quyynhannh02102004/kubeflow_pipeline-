# Orchestrate pipeline trên Kubernetes bằng Kubeflow Pipelines

Triển khai và chạy thành công pipeline `test01_AIpipeline` trên Kubeflow Pipelines (KFP).

## 1. Cách KFP (kubeflow pipeline) orchestrate các task

| No. | Nhiệm vụ |
|---|---|
|  DSL | `@dsl.component` định nghĩa cho các bước xử lý. `@dsl.pipeline` kết nối các bước thành DAG. |
|  YAML | Compiler chuyển thành DAG, khai báo input/output và cấu hình container để đăng ký với KFP |
| Container và Pod | Khi create new run cho pipeline, KFP điều phối các task ( **4 component: load data, preprocess data, train model, evaluate model**) trên Kubernetes |
| Artifact | Mỗi task đọc hoặc ghi tệp qua `.path`. KFP quản lý URI của artifact để task sau sử dụng dữ liệu  |

## 2. DAG đã triển khai

Compile file python `kubeflow_pipeline.py` thành `kubeflow_pipeline.yaml` qua DSL.

Creat new run cho pipeline và upload file yaml lên UI 


![DAG và các artifact](images/5eb.webp)

**KFP xác định thứ tự chạy từ dữ liệu mà từng task cần.** 

Bước `preprocess-data` tạo bốn artifact. Hai tệp đi tới `train-model`, hai tệp còn lại đi thẳng tới `evaluate-model`. Bước cuối phải chờ thêm `model_output` từ `train-model`

## 3. Kết quả chạy pipeline

| No. | Kết quả quan sát |
|---|---|
| **Detail** | Chạy pipeline `Run of test01_AIpipeline (c6d79)` có trạng thái `Succeeded` trong `0:15:11`. |
| **Graph** | Chạy xong 4 task. Xem được artifact theo URI , có output|
| **Logs và System Logs** | Phân biệt log cài thư viện, ghi đầu ra của component với log hệ thống tạo task trên Kubernetes. |


**Phạm vi kiểm chứng** chỉ gồm một lần chạy thành công. Chưa kiểm thử lập lịch định kỳ, retry khi lỗi, chạy song song, backfill hoặc điều phối Spark.

## 4. Ảnh trên UI

<details>
<summary>Tạo pipeline qua CLI</summary>

![Đăng ký pipeline qua CLI](images/77b.webp)

</details>

<details>
<summary>DAG và các artifact</summary>

![DAG và các artifact](images/5eb.webp)

</details>

<details>
<summary>Kết quả chạy pipeline</summary>

![Kết quả lượt chạy](images/df0.webp)

</details>

<details>
<summary>Input/Output từng task</summary>

![Bốn task thành công và nội dung CSV](images/751.webp)

</details>

<details>
<summary>Task Details</summary>

![Lịch sử task và Pod](images/081.webp)

</details>

<details>
<summary>Log của component</summary>

![Log của từng task (component)](images/734.webp)

</details>

<details>
<summary>Log hệ thống</summary>

![Log hệ thống](images/b4b.webp)

</details>
