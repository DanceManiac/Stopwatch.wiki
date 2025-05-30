# 🏗️ Architecture Diagrams

## 1. Class Diagram
```mermaid
classDiagram
    direction TB
    
    class MainWindow {
        -DispatcherTimer stopwatchTimer
        -TimeSpan stopwatchElapsed
        -DateTime stopwatchStartTime
        -bool stopwatchRunning
        -DispatcherTimer countdownTimer
        -TimeSpan countdownTime
        -TimeSpan countdownRemaining
        -bool countdownRunning
        -DateTime countdownEndTime
        +StartButton_Click()
        +StopButton_Click()
        +ResetButton_Click()
        +StopwatchTimer_Tick()
        +SetTimerButton_Click()
        +StartTimerButton_Click()
        +StopTimerButton_Click()
        +CountdownTimer_Tick()
    }

    class DispatcherTimer {
        +TimeSpan Interval
        +event Tick
        +Start()
        +Stop()
    }

    MainWindow --> DispatcherTimer: Uses 2 instances
```

## 2. State Diagram
```mermaid
stateDiagram-v2
    [*] --> Stopped: Initialization
    Stopped --> Running: StartButton_Click
    Running --> Stopped: StopButton_Click
    Running --> Stopped: ResetButton_Click
    Stopped --> [*]: Closing the application
    
    state Running {
        [*] --> Updating
        Updating --> Updating: Tick (every 10 ms)
    }
```

## 3. Timer state diagram
```mermaid

stateDiagram-v2
    [*] --> Idle: Initialization
    Idle --> Set: SetTimerButton_Click
    Set --> Running: StartTimerButton_Click
    Running --> Paused: StopTimerButton_Click
    Paused --> Running: StartTimerButton_Click
    Running --> Completed: Time's up.
    Completed --> Idle: OK в MessageBox
    Paused --> Idle: SetTimerButton_Click
```
## 4. Sequence of stopwatch operation
```mermaid

sequenceDiagram
    participant User
    participant UI as MainWindow
    participant Timer as DispatcherTimer
    
    User->>UI: Presses Start
    UI->>Timer: Start()
    Timer-->>UI: Timer started
    loop Every 10ms
        Timer->>UI: Tick event
        UI->>UI: Update stopwatchElapsed
        UI->>User: Update StopwatchDisplay
    end
    User->>UI: Presses Stop
    UI->>Timer: Stop()
```

### 5. Sequence of operation of the countdown timer
```mermaid

sequenceDiagram
    participant User
    participant UI as MainWindow
    participant Timer as DispatcherTimer
    
    User->>UI: Sets the time (Set)
    UI->>UI: Input validation
    UI->>User: Displays the set time
    User->>UI: Presses Start
    UI->>Timer: Start()
    loop Every 10ms
        Таймер->>UI: Tick event
        UI->>UI: Check remaining time
        alt There's time left
            UI->>User: Update TimerDisplay
        else Time's up
            UI->>Timer: Stop()
            UI->>User: Show MessageBox
        end
    end
```