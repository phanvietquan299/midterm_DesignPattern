# Checklist theo rubric

## 1. Giới thiệu bài toán (2 điểm)
Viết phần mở đầu mô tả ngắn gọn ứng dụng trong project và các chức năng chính mà người dùng có thể thao tác.

### Các chức năng nên nêu
- Điều khiển xe đạp: tăng/giảm trạng thái, rẽ trái, rẽ phải, bật/tắt turbo, nhận sát thương, reset vị trí.
- Hiển thị giao diện và trạng thái xe: máu, cảnh báo máu thấp, thông báo turbo.
- Điều khiển drone: spawn drone và chọn cách di chuyển khác nhau.
- Quản lý game chung: giữ trạng thái phiên chơi bằng singleton, chuyển scene.
- Lưu/ghi nhận hành động để replay.

### Việc cần làm
- Viết 1 đoạn mô tả bài toán tổng quan.
- Liệt kê từng chức năng và giải thích ngắn gọn chức năng đó làm gì.
- Giữ nội dung ngắn, đúng trọng tâm, vì rubric chỉ cho tối đa 1 điểm cho phần mô tả chức năng.

## 2. Vẽ lược đồ class các mẫu thiết kế (4 điểm)
Dự án hiện có các mẫu thiết kế chính sau:
- Singleton: `GameManager`, `Singleton<T>`
- Observer: `Subject`, `Observer`, `BikeController`, `HUDController`, `CameraController`
- Command: `Command`, `Invoker`, `InputHandler`, `TurnLeft`, `TurnRight`, `ToggleTurbo`
- Strategy: `IManeuverBehaviour`, `Drone`, `WeavingManeuver`, `BoppingManeuver`, `FallbackManeuver`
- State: `IBikeState`, `BikeStateContext`, `ClientState`

### Việc cần làm
- Vẽ sơ đồ class cho từng mẫu thiết kế đang có trong project.
- Thể hiện đúng quan hệ kế thừa, triển khai interface, và phụ thuộc giữa các class.
- Nếu muốn ăn điểm tối đa, nên tách rõ 4 mẫu chính theo rubric và vẫn có thể trình bày thêm State như phần bổ sung.
- Mỗi mẫu phát hiện và vẽ được có thể xem là 1 điểm.

### Gợi ý nội dung sơ đồ
- Singleton: `GameManager` kế thừa `Singleton<GameManager>`.
- Observer: `BikeController` là `Subject`, còn `HUDController` và `CameraController` là `Observer`.
- Command: `InputHandler` tạo và gọi các `Command`, `Invoker` lưu và replay command.
- Strategy: `Drone` nhận `IManeuverBehaviour`, các class maneuver cụ thể cài đặt cách di chuyển khác nhau.
- State: `BikeStateContext` giữ `CurrentState`, `IBikeState` định nghĩa `Handle`.

## 3. Hiện thực mẫu (3 điểm)
Phần này cần giải thích mỗi mẫu được dùng cho chức năng nào trong chương trình.

### Việc cần làm
- Chọn từng mẫu thiết kế và phân tích vai trò của nó trong project.
- Viết rõ tại sao mẫu đó phù hợp với chức năng tương ứng.
- Mỗi mẫu phân tích được có thể tính 0.75 điểm, tối đa 3 điểm.

### Nội dung nên có
- Singleton dùng cho `GameManager` để quản lý trạng thái toàn cục của game.
- Observer dùng để đồng bộ HUD và camera theo trạng thái xe.
- Command dùng để ánh xạ input thành hành động và hỗ trợ record/replay.
- Strategy dùng để thay đổi kiểu di chuyển của drone mà không sửa `Drone`.
- State dùng để tách trạng thái điều khiển xe ra khỏi logic điều khiển trực tiếp.

## 4. Chỉnh sửa chức năng trên mẫu thiết kế (1 điểm)
Rubric yêu cầu thêm ít nhất 1 chức năng mới và cập nhật lại sơ đồ class.

### Việc cần làm
- Thêm 1 chức năng mới vào chương trình.
- Cập nhật sơ đồ class tương ứng sau khi thêm chức năng.
- Nếu làm được 2 chức năng mới thì càng tốt, vì rubric cho tối đa 2 chức năng.

### Gợi ý chức năng mới phù hợp với project
- Thêm lệnh Command mới, ví dụ `Brake` hoặc `Boost`.
- Thêm một Strategy mới cho drone, ví dụ `CircleManeuver` hoặc `DiveManeuver`.
- Thêm một Observer mới để hiển thị log/trạng thái phụ.
- Thêm một State mới cho xe, ví dụ `PausedState` hoặc `DamagedState`.

## 5. Việc nên làm ngay
- Hoàn thiện phần viết báo cáo theo 4 mục rubric.
- Vẽ sơ đồ class cho từng mẫu thiết kế đang có.
- Chọn ít nhất 1 chức năng mới để thêm vào code.
- Sau khi thêm chức năng, cập nhật lại báo cáo và sơ đồ class.

## 6. Kết luận ngắn
Nếu mục tiêu là tối đa điểm, nên ưu tiên theo thứ tự:
1. Viết mô tả bài toán rõ ràng.
2. Vẽ đầy đủ sơ đồ class cho các mẫu thiết kế.
3. Phân tích đúng vai trò từng mẫu trong code.
4. Thêm ít nhất 1 chức năng mới và cập nhật lại sơ đồ.
