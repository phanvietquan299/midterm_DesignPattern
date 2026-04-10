# Bài luận thiết kế mẫu cho hệ thống điều khiển xe đạp và drone

## 1. Giới thiệu bài toán

Dự án này mô phỏng một hệ thống game nhỏ trong Unity, trong đó người chơi có thể điều khiển xe đạp, quan sát trạng thái qua HUD và camera, đồng thời tạo drone với các kiểu di chuyển khác nhau. Bên cạnh đó, chương trình còn có phần quản lý phiên chơi chung bằng một đối tượng trung tâm và cơ chế ghi lại hành động để phát lại sau đó. Vì vậy, đây là một ví dụ phù hợp để áp dụng nhiều mẫu thiết kế hướng đối tượng khác nhau nhằm làm cho chương trình dễ mở rộng và dễ bảo trì hơn.

Các chức năng chính của hệ thống gồm: điều khiển xe đạp để bắt đầu, dừng, rẽ trái, rẽ phải và bật hoặc tắt turbo; nhận sát thương và cập nhật máu của xe; hiển thị trạng thái hiện tại trên HUD; làm rung camera khi turbo đang bật; tạo drone mới và gán cho drone một cách di chuyển phù hợp; lưu lại các lệnh điều khiển để replay; và quản lý vòng đời phiên chơi bằng một đối tượng dùng chung toàn cục.

Nhìn từ góc độ thiết kế, mỗi nhóm chức năng trong project đều có nhu cầu khác nhau. Một số phần cần dùng chung trạng thái trên toàn hệ thống, một số phần cần thông báo tự động khi dữ liệu thay đổi, một số phần cần ánh xạ input thành hành động, và một số phần cần thay đổi hành vi mà không sửa class gốc. Đây chính là lý do project sử dụng nhiều mẫu thiết kế khác nhau thay vì viết toàn bộ logic trong một class duy nhất.

## 2. Các mẫu thiết kế được sử dụng

### Singleton

Mẫu Singleton được dùng trong phần quản lý game với class GameManager. Class này kế thừa từ Singleton<GameManager> để đảm bảo chỉ có một thể hiện duy nhất trong toàn bộ ứng dụng. GameManager lưu thời điểm bắt đầu và kết thúc phiên chơi, đồng thời điều khiển việc chuyển scene. Cách làm này phù hợp với các dữ liệu và hành vi mang tính toàn cục vì nó giúp kiểm soát vòng đời của đối tượng quản lý trung tâm.

### Observer

Mẫu Observer xuất hiện trong nhóm class Subject, Observer, BikeController, HUDController và CameraController. BikeController là đối tượng được quan sát, còn HUDController và CameraController là các observer nhận thông báo khi trạng thái xe thay đổi. Khi xe khởi động, bật turbo hoặc nhận sát thương, BikeController sẽ gọi NotifyObservers() để cập nhật HUD và camera. HUDController hiển thị máu và cảnh báo turbo, còn CameraController tạo hiệu ứng rung khi turbo đang bật.

### Command

Mẫu Command được dùng trong phần điều khiển bằng phím. InputHandler tạo các lệnh cụ thể như TurnLeft, TurnRight và ToggleTurbo, sau đó gửi chúng cho Invoker. Invoker thực thi lệnh ngay lập tức và lưu lại theo thời gian để phục vụ replay. Nhờ tách input ra khỏi hành động, project có thể thay đổi cách ánh xạ phím hoặc phát lại chuỗi thao tác mà không phải sửa logic điều khiển xe ở nhiều nơi.

### Strategy

Mẫu Strategy được thể hiện ở phần điều khiển drone. Drone không tự quyết định cách di chuyển mà nhận vào một đối tượng cài đặt IManeuverBehaviour. Các class WeavingManeuver, BoppingManeuver, FallbackManeuver và CircleManeuver định nghĩa những kiểu di chuyển khác nhau. Cách làm này phù hợp khi một đối tượng có nhiều cách xử lý cùng một nhiệm vụ, vì ta có thể thay đổi hành vi tại runtime mà không phải sửa class Drone.

Trong project, Drone còn có các tham số như speed, maxHeight, weavingDistance, fallbackDistance và circleRadius để từng strategy dùng theo cách riêng. Điều này cho thấy cùng một interface strategy có thể được mở rộng thêm nhiều hành vi mới mà không ảnh hưởng đến Drone.

### State

Mẫu State xuất hiện trong nhóm IBikeState, BikeStateContext và ClientState. BikeStateContext giữ CurrentState và gọi Handle() của state đang hoạt động. ClientState đóng vai trò màn hình điều khiển thử nghiệm, cung cấp các nút để kích hoạt hành vi của xe. Phần State trong project hiện vẫn ở mức khung cấu trúc, nhưng đã thể hiện đúng ý tưởng tách hành vi theo trạng thái thay vì dồn toàn bộ logic vào một class duy nhất.

## 3. Vai trò của từng mẫu trong chương trình

Singleton giữ cho GameManager chỉ có một thể hiện duy nhất, phù hợp với nhiệm vụ quản lý trạng thái chung của game và dữ liệu phiên chơi. Observer tách phần dữ liệu của BikeController ra khỏi HUDController và CameraController, để giao diện và hiệu ứng phản hồi tự động khi xe đổi trạng thái mà không cần gọi trực tiếp từng thành phần hiển thị.

Command biến thao tác bàn phím thành các object lệnh riêng như TurnLeft, TurnRight, ToggleTurbo và Brake, nhờ đó InputHandler chỉ làm nhiệm vụ ánh xạ input còn Invoker chịu trách nhiệm thực thi và replay. Strategy được dùng cho Drone vì cùng một đối tượng có thể bay theo nhiều kiểu khác nhau; khi thêm CircleManeuver, drone có thể đổi hành vi mà không sửa class Drone gốc. State mô hình hóa logic theo trạng thái của xe bằng BikeStateContext và IBikeState, giúp tách phần xử lý theo trạng thái ra khỏi code điều khiển trực tiếp.

Nhìn tổng thể, các mẫu này đang giải quyết đúng vấn đề mà chúng sinh ra để xử lý: chia nhỏ trách nhiệm, giảm phụ thuộc giữa các class và mở đường cho việc mở rộng sau này. Điều này làm code dễ đọc hơn và giúp các phần chức năng riêng như điều khiển, hiển thị và hành vi của drone không bị trộn lẫn vào cùng một nơi.

## 4. Chức năng đã thêm để hoàn thiện rubric

Để đáp ứng rubric, project đã được bổ sung thêm một Command mới là Brake. Lệnh này cho phép người chơi ngắt turbo ngay lập tức thay vì chỉ bật tắt bằng ToggleTurbo.

Về code, BikeController được thêm hàm Brake() để đưa trạng thái turbo về off và thông báo lại cho các observer. InputHandler được cập nhật để tạo thêm đối tượng Brake, gán nó cho phím B khi đang record, và thêm luôn nút Brake trên giao diện để người chơi có thể dùng trực tiếp.

Sau khi thêm chức năng này, sơ đồ class ở phần Command cũng được cập nhật để thể hiện Brake, quan hệ kế thừa từ Command, và việc InputHandler tạo thêm command mới. Đây là điểm quan trọng khi nộp bài vì rubric yêu cầu code và sơ đồ phải khớp nhau.

## 5. Kết luận

Project này là một ví dụ khá rõ ràng về cách áp dụng nhiều mẫu thiết kế trong cùng một hệ thống Unity. Singleton giúp quản lý đối tượng trung tâm, Observer đồng bộ trạng thái giữa xe và các thành phần hiển thị, Command xử lý input và replay, Strategy làm cho drone thay đổi hành vi linh hoạt, còn State cung cấp một hướng tổ chức logic theo trạng thái. Nhờ cách chia tách này, chương trình dễ bảo trì hơn và dễ bổ sung tính năng mới hơn.

Để đạt yêu cầu rubric tốt hơn, phần cần hoàn thiện cuối cùng là kiểm tra lại mô tả chức năng mới với code và sơ đồ class tương ứng. Trong số các lựa chọn, thêm Command mới như Brake là phương án tự nhiên, ít rủi ro và dễ trình bày nhất.

Các pattern trong project đang được dùng ở những file sau:

Singleton: Singleton.cs và GameManager.cs

Observer: Subject.cs, Observer.cs, BikeController.cs, HUDController.cs, CameraController.cs

Command: Command.cs, Invoker.cs, InputHandler.cs, TurnLeft.cs, TurnRight.cs, ToggleTurbo.cs, Brake.cs

Strategy: IManeuverBehaviour.cs, Drone.cs, ClientStrategy.cs, WeavingManeuver.cs, BoppingManeuver.cs, FallbackManeuver.cs, CircleManeuver.cs

State: IBikeState.cs, BikeStateContext.cs, ClientState.cs

Singleton dùng cho quản lý game chung.
Observer dùng để BikeController thông báo cho HUD và Camera.
Command dùng để biến input thành các lệnh có thể record/replay.
Strategy dùng để đổi kiểu bay của drone.
State mới chỉ có khung demo, chưa thấy các state con cụ thể trong code hiện tại.
