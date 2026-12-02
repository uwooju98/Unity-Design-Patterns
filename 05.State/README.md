# 05. State Pattern

객체의 내부 상태에 따라 행동을 변경할 수 있도록 상태별 로직을 객체로 분리하는 상태 패턴을 학습했습니다.

Unity 예제를 기반으로 상태 머신의 동작 원리를 이해하고, Sprint 상태 추가 및 Jump와 Fall 상태 분리를 실습했습니다. 또한 상태 객체와 Controller 사이의 책임 분리 및 디자인 패턴의 적용 기준을 정리했습니다.

## 사용 목적

플레이어나 몬스터의 이동, 공격, 피격, 사망 등 현재 상태에 따라 서로 다른 행동을 수행해야 하는 경우 상태 패턴을 고려할 수 있습니다.

상태가 증가하면 하나의 클래스에서 관리하는 if 및 switch 문이 복잡해질 수 있습니다.

상태 패턴은 상태별 행동을 독립적인 객체로 캡슐화하고, 현재 상태 객체에 행동을 위임하여 이러한 문제를 해결합니다.

## 기본 구성

| 구성 요소 | 역할 |
| --- | --- |
| Context | 상태 머신을 보유하고 필요한 정보 제공 |
| IState | 상태 객체의 공통 규약 |
| Concrete State | 상태별 행동 및 전환 조건 구현 |
| StateMachine | 현재 상태 및 상태 전환 관리 |

```mermaid
classDiagram
    class IState {
        <<interface>>
        +Enter()
        +Execute()
        +Exit()
    }

    class StateMachine {
        +CurrentState
        +Initialize()
        +TransitionTo()
        +Execute()
    }

    Context --> StateMachine
    StateMachine --> IState
    IdleState ..|> IState
    WalkState ..|> IState
    SprintState ..|> IState
    JumpState ..|> IState
    FallState ..|> IState
```

## 상태의 생명주기

| 메서드 | 역할 |
| --- | --- |
| Enter() | 상태 진입 시 초기화 및 행동 시작 |
| Execute() | 상태 유지 중 행동 실행 및 전환 조건 검사 |
| Exit() | 상태 종료 시 정리 및 필요한 데이터 복원 |

상태 전환은 StateMachine의 전환 메서드를 통해 처리합니다.

```mermaid
flowchart TD
    A[현재 상태 실행] --> B{전환 조건 충족}
    B -->|No| A
    B -->|Yes| C[현재 상태 Exit]
    C --> D[CurrentState 교체]
    D --> E[새로운 상태 Enter]
    E --> F[상태 변경 이벤트 발생]
    F --> A
```

상태별 행동은 IState 인터페이스를 통해 실행하며, 상태 머신에서는 구체적인 상태의 타입을 직접 검사하지 않습니다.

## Unity에서의 구현 구조

| 클래스 | 책임 |
| --- | --- |
| PlayerController | 플레이어 정보 및 이동 계산 관리 |
| SimplePlayerStateMachine | 상태 객체 생성 및 상태 전환 |
| IState | 상태의 공통 생명주기 정의 |
| IdleState | 대기 상태 |
| WalkState | 걷기 상태 |
| SprintState | 달리기 상태 |
| JumpState | 상승 상태 |
| FallState | 하강 상태 |
| PlayerStateView | 현재 상태 시각화 |

### Unity 생명주기와 연결

```mermaid
sequenceDiagram
    participant P as PlayerController
    participant M as StateMachine
    participant S as CurrentState

    P->>M: Awake - 상태 머신 생성
    Note over M: 상태 객체 생성 및 의존성 주입
    P->>M: Start - 초기 상태 설정
    M->>S: Enter()
    loop 매 프레임
        P->>M: Update - Execute()
        M->>S: Execute()
    end
```

상태 객체는 일반 C# 클래스로 구성되므로 Unity에서 Execute를 자동으로 호출하지 않습니다.

PlayerController의 Update에서 상태 머신을 호출하고, 상태 머신이 현재 상태의 Execute를 실행합니다.

각 상태 객체는 생성자를 통해 동일한 PlayerController의 참조를 전달받습니다.

상태가 변경될 때마다 새로운 객체를 생성하지 않고 기존 상태 인스턴스를 재사용하는 구조를 학습했습니다.

## 실습 — SprintState 추가

기존 이동 상태에 SprintState를 추가하여 달리기 상태를 별도로 관리하도록 확장했습니다.

### 입력 처리

Shift를 누르고 있는 동안 달리기 상태를 유지할 수 있도록 입력을 처리했습니다.

| 입력 메서드 | 동작 |
| --- | --- |
| GetKeyDown | 키를 누른 첫 프레임 |
| GetKey | 키를 누르고 있는 동안 |
| GetKeyUp | 키를 뗀 첫 프레임 |

지속적인 달리기 입력을 판단하기 위해 GetKey를 활용했습니다.

### 입력 벡터와 이동 속도 분리

처음에는 입력 벡터의 크기를 증가시키는 방식으로 달리기 속도를 구현하려고 했습니다.

그러나 이동 계산에서 벡터를 정규화하기 때문에 같은 방향의 입력 벡터 크기를 증가시켜도 실제 이동 속도에는 차이가 발생하지 않습니다.

이를 통해 입력 벡터는 이동 방향을 담당하고, 실제 이동 속도는 별도의 값으로 관리하는 구조를 고려했습니다.

### 이동 속도 관리

| 변수 | 역할 |
| --- | --- |
| moveSpeed | 기본 이동 속도 |
| sprintSpeed | 달리기 속도 |
| currentMoveSpeed | 현재 적용할 이동 속도 |

Sprint 상태의 진입 및 종료 시 PlayerController에 속도 변경을 요청하는 방식으로 구현했습니다.

```csharp
public void StartSprint()
{
    currentMoveSpeed = sprintSpeed;
}

public void StopSprint()
{
    currentMoveSpeed = moveSpeed;
}
```

SprintState에서는 속도 수치를 직접 변경하지 않고 StartSprint와 StopSprint를 호출하도록 구성했습니다.

### 상태 전환 조건

| 현재 상태 | 전환 조건 | 다음 상태 |
| --- | --- | --- |
| Idle | 이동 시작 | Walk |
| Walk | 달리기 입력 | Sprint |
| Walk | 이동 정지 | Idle |
| Sprint | 달리기 입력 해제 | Walk |
| Sprint | 이동 정지 | Idle |
| 지상 상태 | 지면 이탈 | 공중 상태 |

## 실습 — JumpState와 FallState 분리

기존 예제에서는 지면에서 벗어난 상태를 하나의 JumpState로 관리했습니다.

수직 속도를 기준으로 상승 구간과 하강 구간을 구분하여 FallState를 추가했습니다.

| 상태 | 판단 기준 |
| --- | --- |
| Jump | 수직 속도가 양수인 상승 구간 |
| Fall | 수직 속도가 0 이하인 하강 구간 |
| Idle | 착지 후 정지 |
| Walk | 착지 후 이동 |

다음은 실습에서 의도한 상태 전환 구조입니다.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Walk: 이동 시작
    Walk --> Idle: 이동 정지
    Walk --> Sprint: 달리기 입력
    Sprint --> Walk: 달리기 입력 해제
    Sprint --> Idle: 이동 정지

    Idle --> Jump: 지면 이탈
    Walk --> Jump: 지면 이탈
    Sprint --> Jump: 지면 이탈

    Jump --> Fall: 수직 속도 0 이하
    Fall --> Idle: 착지 후 정지
    Fall --> Walk: 착지 후 이동
```

상승과 하강을 구분하면 점프 및 낙하 애니메이션을 각각 관리할 수 있으며, 낙하 피해와 공중 공격 등의 기능으로 확장할 수 있습니다.

기존 상태 시각화 구조를 활용하여 Sprint에는 Yellow, Fall에는 Cyan을 적용했습니다.

## 학습 중 고민한 내용

### 1. Controller 중심과 State 중심 설계

Sprint 기능을 구현하면서 속도 변경의 책임을 어느 클래스에 두는 것이 적절한지 비교했습니다.

직접 구현한 방식은 SprintState에서 PlayerController의 메서드를 호출하고, Controller에서 현재 이동 속도를 변경하는 구조입니다.

강사님의 방식은 SprintState에서 진입 당시의 이동 속도를 저장하고, 속도를 증가시킨 후 상태 종료 시 저장한 값으로 복원하는 구조입니다.

| 비교 항목 | Controller 중심 | State 중심 |
| --- | --- | --- |
| 속도 변경 책임 | PlayerController | SprintState |
| 필드 캡슐화 | 유지하기 쉬움 | 변경 가능한 접근 경로 필요 |
| 상태별 행동 응집도 | 상대적으로 낮음 | 상대적으로 높음 |
| 새로운 상태 추가 | Controller 수정 가능성 | Controller 수정 범위 감소 가능 |
| 속도 복원 | 기본 속도 적용 | 진입 당시 속도 복원 |
| 한계 | 상태별 메서드 증가 | 속도 변경 로직 분산 |

Controller 중심 방식은 이동 속도 관리의 책임을 한곳에 모으는 데 유리합니다.

State 중심 방식은 달리기와 관련된 구체적인 행동을 하나의 상태 객체에 모으는 데 유리합니다.

어떤 책임을 중심으로 분리하는지에 따라 각 방식의 장단점이 달라집니다.

### 2. 속도 복원과 버프 시스템

두 방식 모두 Sprint 상태에서 다른 시스템이 이동 속도를 변경할 경우 복원 과정에서 해당 효과를 덮어쓸 수 있습니다.

이러한 요구사항이 있다면 기본 속도와 이동 상태 배율, 버프 및 디버프를 독립적으로 관리하는 구조를 고려할 수 있습니다.

```text
최종 이동 속도
    = 보정된 기본 속도 × 이동 상태 배율
```

현재 실습에서는 별도의 버프 시스템이 필요하지 않으므로 추가적인 능력치 관리 구조는 구현하지 않았습니다.

### 3. 상태 전환의 우선순위

TransitionTo를 호출하더라도 기존 Execute 메서드가 자동으로 종료되는 것은 아닙니다.

따라서 독립적인 if문이 연속으로 존재하면 한 번의 Execute 호출에서 상태가 여러 번 변경될 수 있습니다.

```csharp
// 전환 조건을 설명하기 위한 예제
if (shouldJump)
{
    ChangeState(jumpState);
    return;
}

if (shouldWalk)
{
    ChangeState(walkState);
}
```

전환 직후 return을 사용하거나 else if를 활용하여 전환 조건의 우선순위를 관리할 수 있습니다.

### 4. 실습 코드 개선 방향

실습 코드에서 다음 개선 사항을 확인했습니다.

- SprintState에서 Jump 상태로 전환한 이후 추가 전환이 발생할 가능성
- FallState에서 착지 후 Idle과 Walk 전환 조건이 반대로 작성된 부분
- 수직 속도와 지면 접촉 여부에 따른 공중 상태 판단
- 상태 객체의 재사용을 고려한 Enter 시점의 데이터 초기화
- 초기화 이전 상태 전환 및 null 상태에 대한 예외 처리

상태를 추가하는 것뿐 아니라 전환 조건과 진입 및 종료 순서를 함께 검토하는 것이 중요합니다.

## Unity Animator와의 관계

Unity Animator Controller 역시 상태와 전환 조건을 관리하는 유한 상태 머신을 기반으로 동작합니다.

| Animator | State Pattern |
| --- | --- |
| Animator Controller | StateMachine |
| Animation State | Concrete State |
| Parameters | 상태 판단 데이터 |
| Conditions | 전환 조건 |
| Transition | 상태 전환 |
| OnStateEnter | Enter |
| OnStateUpdate | Execute |
| OnStateExit | Exit |

Animator는 애니메이션 재생과 전환을 담당하고, 코드의 상태 머신은 게임플레이 행동과 규칙을 담당합니다.

상태 변경 이벤트를 활용하면 UI와 애니메이션을 연결하면서 각 시스템의 책임을 구분할 수 있습니다.

## 계층적 상태 머신 — HFSM

상태가 증가하면서 동일한 행동이나 전환 조건이 반복될 경우 부모 상태에 공통 로직을 배치하는 계층적 상태 머신을 고려할 수 있습니다.

```text
PlayerState
├── GroundedState
│   ├── IdleState
│   ├── WalkState
│   └── SprintState
└── AirborneState
    ├── JumpState
    └── FallState
```

GroundedState에서는 지면 이탈에 관한 공통 규칙을 관리하고, AirborneState에서는 착지에 관한 공통 규칙을 관리하는 구조를 고려할 수 있습니다.

실제 HFSM은 단순한 클래스 상속뿐 아니라 부모 및 하위 상태의 진입, 실행, 종료 관계도 관리합니다.

현재 실습에서는 일반적인 FSM을 유지하고, 공통 로직이 증가하는 시점에 계층적 구조를 검토하는 방향을 고려했습니다.

## SOLID 및 설계 원칙

| 원칙 | 적용 내용 |
| --- | --- |
| SRP | 상태 관리와 상태별 행동 분리 |
| OCP | 새로운 상태 객체를 추가하여 확장 |
| DIP | 공통 상태 인터페이스에 의존 |
| DRY | 상태 간 공통 로직 분리 |
| KISS | 필요한 수준의 상태 관리 구조 선택 |
| YAGNI | 필요하지 않은 계층 및 추상화 방지 |

새로운 상태를 추가하더라도 상태 머신의 공통 실행 로직은 유지할 수 있습니다.

다만 기존 상태의 전환 조건이나 상태 등록 과정은 변경해야 할 수 있습니다.

## 장점과 한계

| 장점 | 한계 |
| --- | --- |
| 상태별 행동과 책임 분리 | 상태 클래스 증가 |
| 복잡한 조건문 감소 | 상태 전환 관계의 복잡성 증가 |
| 상태 생명주기 관리 | 상태 초기화 및 정리 필요 |
| 기능 확장 및 유지보수 | 단순한 상태 관리에는 과도할 수 있음 |

## 오버엔지니어링에 대한 고민

단순히 Shift를 누르는 동안 이동 속도를 증가시키는 기능이라면 다음과 같은 조건문으로도 충분합니다.

```csharp
float speed = isSprinting ? sprintSpeed : moveSpeed;
```

반면 달리기 중 스태미나 감소, 공격 제한, 피격에 따른 달리기 중단 등의 요구사항이 추가된다면 상태별 행동을 분리할 이유가 생깁니다.

| 요구사항 | 설계 방향 |
| --- | --- |
| 단순한 속도 변경 | 조건문 |
| 적은 수의 단순한 상태 | enum + switch |
| 상태별 행동 및 전환 조건 증가 | State Pattern |
| 상태 간 공통 규칙 증가 | HFSM 검토 |

확장성을 높이는 과정에는 클래스 증가, 의존 관계 관리 및 개발 시간 등의 비용이 발생합니다.

좋은 설계란 확장성이 가장 높은 구조가 아니라, 현재 요구사항과 합리적으로 예상되는 변경을 감당할 수 있는 가장 단순한 구조라고 판단했습니다.

## 개인 프로젝트 적용 방향

이전에 제작한 2D 로그라이크 프로젝트의 몬스터 AI와 보스 공격 패턴에 상태 패턴을 활용할 수 있는 방안을 고려했습니다.

추적, 근접 공격, 원거리 공격, 돌진 및 사망 상태처럼 행동의 차이가 명확한 기능을 중심으로 적용할 수 있습니다.

향후 제작할 2D 모바일 게임에서는 캐릭터의 행동 및 전투 진행 상태 관리에 활용하는 방안을 고려했습니다.

Command Pattern은 실행할 행동을 관리하고, State Pattern은 현재 진행 상태와 상태별 행동을 관리하도록 책임을 구분할 수 있습니다.

## 학습 정리

상태 패턴을 통해 상태별 행동을 객체로 분리하고 일관된 상태 전환 절차를 관리하는 방법을 학습했습니다.

SprintState를 추가하고 JumpState와 FallState를 분리하면서 기존 상태 머신 구조를 확장했습니다.

특히 Controller 중심 설계와 State 중심 설계를 비교하며 책임을 분리하는 기준에 대해 고민했습니다.

상태 패턴을 적용하기 전에 상태별 행동의 복잡성과 확장 가능성을 판단하고, 단순한 요구사항에는 불필요한 추상화를 피하는 것이 적절하다고 판단했습니다.

## 참고 자료

- [Unity — Game Programming Patterns Demo](https://github.com/Unity-Technologies/game-programming-patterns-demo)
- [Unity — Level up your code with game programming patterns](https://resources.unity.com/games/level-up-your-code-with-game-programming-patterns)
