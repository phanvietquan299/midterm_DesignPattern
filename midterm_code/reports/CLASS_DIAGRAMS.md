# Class Diagrams bằng Mermaid

## 1. Singleton

```mermaid
classDiagram
    class Singleton~T~ {
        <<generic>>
        +Instance T
        +Awake() void
    }

    class GameManager {
        -DateTime _sessionStartTime
        -DateTime _sessionEndTime
        +Start() void
        +OnApplicationQuit() void
        +OnGUI() void
    }

    Singleton <|-- GameManager
```

## 2. Observer

```mermaid
classDiagram
    class Subject {
        <<abstract>>
        -ArrayList _observers
        #Attach(observer) void
        #Detach(observer) void
        #NotifyObservers() void
    }

    class Observer {
        <<abstract>>
        +Notify(subject) void
    }

    class BikeController {
        +IsTurboOn bool
        +CurrentHealth float
        +ToggleTurbo() void
        +TakeDamage(amount) void
    }

    class HUDController {
        -bool _isTurboOn
        -float _currentHealth
        +Notify(subject) void
    }

    class CameraController {
        -bool _isTurboOn
        -Vector3 _initialPosition
        +Notify(subject) void
    }

    Subject <|-- BikeController
    Observer <|-- HUDController
    Observer <|-- CameraController
    BikeController --> HUDController : notifies
    BikeController --> CameraController : notifies
```

## 3. Command

```mermaid
classDiagram
    class Command {
        <<abstract>>
        +Execute() void
    }

    class Invoker {
        -bool _isRecording
        -bool _isReplaying
        -float _replayTime
        -float _recordingTime
        -SortedList~float, Command~ _recordedCommands
        +ExecuteCommand(command) void
        +Record() void
        +Replay() void
    }

    class InputHandler {
        -Invoker _invoker
        -bool _isReplaying
        -bool _isRecording
        -BikeController _bikeController
        -Command _buttonA
        -Command _buttonD
        -Command _buttonW
        -Command _buttonB
        +Start() void
        +Update() void
        +OnGUI() void
    }

    class TurnLeft {
        -BikeController _controller
        +TurnLeft(controller)
        +Execute() void
    }

    class TurnRight {
        -BikeController _controller
        +TurnRight(controller)
        +Execute() void
    }

    class ToggleTurbo {
        -BikeController _controller
        +ToggleTurbo(controller)
        +Execute() void
    }

    class Brake {
        -BikeController _controller
        +Brake(controller)
        +Execute() void
    }

    Command <|-- TurnLeft
    Command <|-- TurnRight
    Command <|-- ToggleTurbo
    Command <|-- Brake
    InputHandler --> Invoker : uses
    InputHandler --> Command : creates
    Invoker --> Command : stores / executes
    TurnLeft --> BikeController : receiver
    TurnRight --> BikeController : receiver
    ToggleTurbo --> BikeController : receiver
    Brake --> BikeController : receiver
```

## 4. Strategy

```mermaid
classDiagram
    class IManeuverBehaviour {
        <<interface>>
        +Maneuver(drone) void
    }

    class Drone {
        +speed float
        +maxHeight float
        +weavingDistance float
        +fallbackDistance float
        +circleRadius float
        +ApplyStrategy(strategy) void
        +Start() void
        +Update() void
    }

    class WeavingManeuver {
        +Maneuver(drone) void
    }

    class BoppingManeuver {
        +Maneuver(drone) void
    }

    class FallbackManeuver {
        +Maneuver(drone) void
    }

    class CircleManeuver {
        +Maneuver(drone) void
    }

    IManeuverBehaviour <|.. WeavingManeuver
    IManeuverBehaviour <|.. BoppingManeuver
    IManeuverBehaviour <|.. FallbackManeuver
    IManeuverBehaviour <|.. CircleManeuver
    Drone --> IManeuverBehaviour : accepts
```

## 5. State

```mermaid
classDiagram
    class IBikeState {
        <<interface>>
        +Handle(controller) void
    }

    class BikeStateContext {
        +CurrentState IBikeState
        -BikeController _bikeController
        +Transition() void
        +Transition(state) void
    }

    class ClientState {
        -BikeController _bikeController
        +Start() void
        +OnGUI() void
    }

    ClientState --> BikeController : uses
    BikeStateContext --> BikeController : context
    BikeStateContext --> IBikeState : current state
```

## Ghi chú

- Các sơ đồ trên bám theo đúng các class hiện có trong project.
- Nếu bạn muốn, có thể gộp chúng thành một file báo cáo duy nhất hoặc tách riêng từng sơ đồ theo từng mục rubric.
