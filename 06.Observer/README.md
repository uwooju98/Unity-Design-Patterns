# 06. Observer Pattern

하나의 객체에서 발생한 사건을 여러 객체에 전달하고, 각 객체의 응답 로직을 독립적으로 관리하는 옵저버 패턴을 학습했습니다.

C#의 delegate, Action, event와 UnityEvent의 동작 원리를 정리하고, 객체 간 결합도와 실행 흐름의 복잡성을 고려한 설계 방법을 학습했습니다.

## 사용 목적

게임에서는 몬스터 사망, 아이템 획득, 체력 변경, 목표 달성 등의 사건이 발생할 때 여러 시스템이 이에 반응해야 하는 경우가 존재합니다.

사건을 발생시키는 객체에서 모든 응답을 직접 호출하면 새로운 기능이 추가될 때마다 기존 코드의 수정이 필요할 수 있습니다.

Observer Pattern은 사건의 발생과 이에 대한 응답을 분리하여 객체 간 직접적인 결합도를 낮추는 것을 목적으로 합니다.

## 기본 구성

| 구성 요소 | 역할 |
| --- | --- |
| Subject | 관찰 대상 |
| Observer | 변경 사항을 전달받는 객체 |
| Publisher | 이벤트 발행 |
| Subscriber | 이벤트 구독 및 응답 |
| Event Handler | 이벤트 발생 시 호출되는 메서드 |

```mermaid
flowchart TD
    A[Publisher] --> B[Event]
    B --> C[Observer A]
    B --> D[Observer B]
    B --> E[Observer C]
    C --> F[UI 갱신]
    D --> G[효과음 재생]
    E --> H[통계 기록]
```

하나의 발행자가 여러 구독자에게 사건을 전달하는 일대다(One-to-Many) 관계를 형성합니다.

발행자는 구독자의 구체적인 클래스와 응답 로직을 직접 관리하지 않습니다.

다만 이벤트 내부에는 구독자의 델리게이트와 대상 객체에 대한 참조가 유지되므로 의존 관계가 완전히 사라지는 것은 아닙니다.

## C# 이벤트의 구성

C#에서는 delegate, Action, event를 활용하여 옵저버 패턴을 구현할 수 있습니다.

| 구성 | 역할 |
| --- | --- |
| delegate | 특정 메서드 서명을 참조하는 타입 정의 |
| Action | 반환값이 없는 메서드를 참조 |
| Action<T> | 매개변수가 있는 메서드를 참조 |
| Func<T> | 반환값이 있는 메서드를 참조 |
| event | 외부에서 구독 및 해제할 수 있도록 제한 |
| Invoke() | 등록된 메서드 호출 |

### 이벤트 선언

```csharp
public event Action<int> HealthChanged;
```

Action을 통해 이벤트 핸들러의 메서드 서명을 정의하고, event를 사용하여 외부에서 델리게이트를 직접 변경하거나 호출하지 못하도록 제한합니다.

### 이벤트 구독 및 해제

```csharp
playerHealth.HealthChanged += OnHealthChanged;

playerHealth.HealthChanged -= OnHealthChanged;
```

+= 연산자를 사용하여 이벤트 핸들러를 등록하고, -= 연산자를 사용하여 등록된 핸들러를 제거합니다.

메서드 이름을 전달하는 것은 메서드를 즉시 실행하는 것이 아니라 해당 메서드를 델리게이트에 등록하는 과정입니다.

### 이벤트 발생

```csharp
HealthChanged?.Invoke(currentHealth);
```

이벤트가 발생하면 등록된 핸들러에 현재 체력 값을 전달합니다.

null 조건부 연산자를 사용하여 등록된 핸들러가 없는 경우 호출하지 않도록 구성합니다.

## 동작 원리

```mermaid
sequenceDiagram
    participant P as Publisher
    participant A as Observer A
    participant B as Observer B

    A->>P: 이벤트 구독
    B->>P: 이벤트 구독
    Note over P: 상태 변경
    P->>A: 이벤트 핸들러 호출
    P->>B: 이벤트 핸들러 호출
    A->>P: 이벤트 구독 해제
    Note over P: 새로운 상태 변경
    P->>B: 이벤트 핸들러 호출
```

일반적인 C# 이벤트는 호출 스레드에서 등록된 핸들러를 순차적으로 실행합니다.

이벤트를 사용한다고 각 핸들러가 별도의 스레드에서 실행되거나 비동기적으로 처리되는 것은 아닙니다.

또한 핸들러에서 예외가 발생하면 이후 핸들러의 호출이 중단될 수 있습니다.

## Unity에서의 구현 구조

Unity의 버튼 클릭 예제를 통해 하나의 사건에 여러 시스템이 독립적으로 반응하는 구조를 학습했습니다.

| 클래스 | 책임 |
| --- | --- |
| Subject | 이벤트 선언 및 발생 |
| ExampleObserver | 이벤트 구독 및 응답 |
| ButtonSubject | 클릭 감지 및 이벤트 발생 |
| AudioObserver | 사운드 재생 |
| ParticleSystemObserver | 파티클 재생 |

```mermaid
flowchart TD
    A[마우스 입력] --> B[Raycast]
    B --> C{버튼 클릭 여부}
    C -->|Yes| D[Clicked 이벤트 발생]
    D --> E[AudioObserver]
    D --> F[ParticleSystemObserver]
    E --> G[Coroutine을 통한 사운드 재생]
    F --> H[파티클 재생]
```

ButtonSubject는 클릭 여부만 판단하고 이벤트를 발생시킵니다.

사운드와 파티클의 구체적인 동작은 각각의 관찰자가 담당합니다.

새로운 연출을 추가할 경우 기존 발행자를 수정하는 대신 새로운 관찰자를 구성할 수 있습니다.

## 적용 예제 — 체력 데이터와 UI 분리

학습한 구조를 바탕으로 플레이어의 체력 관리와 UI 갱신을 분리하는 설명용 예제를 구성했습니다.

### PlayerHealth

```csharp
using System;
using UnityEngine;

public class PlayerHealth : MonoBehaviour
{
    [SerializeField] private int maxHealth = 100;

    public int CurrentHealth { get; private set; }

    public event Action<int> HealthChanged;

    private void Awake()
    {
        CurrentHealth = maxHealth;
    }

    public void TakeDamage(int damage)
    {
        if (damage <= 0)
            return;

        int nextHealth = Mathf.Max(
            0, CurrentHealth - damage);

        if (CurrentHealth == nextHealth)
            return;

        CurrentHealth = nextHealth;

        HealthChanged?.Invoke(CurrentHealth);
    }
}
```

PlayerHealth는 체력 데이터를 관리하고 체력이 변경되었을 때 이벤트를 발생시킵니다.

체력이 어떤 UI에 표시되는지 직접 관리하지 않습니다.

### HealthView

```csharp
using TMPro;
using UnityEngine;

public class HealthView : MonoBehaviour
{
    [SerializeField] private PlayerHealth playerHealth;
    [SerializeField] private TMP_Text healthText;

    private bool started;

    private void OnEnable()
    {
        if (playerHealth == null)
            return;

        playerHealth.HealthChanged += OnHealthChanged;

        if (started)
            OnHealthChanged(playerHealth.CurrentHealth);
    }

    private void Start()
    {
        started = true;

        if (playerHealth != null)
            OnHealthChanged(playerHealth.CurrentHealth);
    }

    private void OnDisable()
    {
        if (playerHealth != null)
            playerHealth.HealthChanged -= OnHealthChanged;
    }

    private void OnHealthChanged(int health)
    {
        healthText.text = health.ToString();
    }
}
```

HealthView는 체력 변경 이벤트를 구독하고 전달받은 데이터를 화면에 표시합니다.

이벤트는 과거에 발생한 변경 사항을 자동으로 전달하지 않으므로 최초 활성화 및 재활성화 시 현재 체력 값을 별도로 읽어옵니다.

이 예제는 PlayerHealth가 씬에서 먼저 초기화되거나 Start 이전에 초기화되어 있고 필요한 참조가 설정되어 있다는 전제로 구성했습니다.

## 이벤트 구독과 객체 생명주기

C# 이벤트는 등록된 델리게이트를 유지하며, 인스턴스 메서드의 경우 대상 객체에 대한 참조도 유지합니다.

발행자가 구독자보다 오래 살아 있는 구조에서 구독을 해제하지 않으면 불필요한 객체 참조가 남거나 예상하지 못한 메서드 호출이 발생할 수 있습니다.

### 구독 및 해제 시점

| 비교 항목 | Awake / OnDestroy | OnEnable / OnDisable |
| --- | --- | --- |
| 구독 | 객체 초기화 | 객체 활성화 |
| 해제 | 객체 파괴 | 객체 비활성화 |
| 비활성 상태의 이벤트 수신 | 가능 | 구독 해제 시 수신하지 않음 |
| 활용 | 객체 생명주기 전체의 관찰 | 활성 상태에서만 반응하는 객체 |

Object Pool Pattern에서는 객체를 파괴하지 않고 비활성화한 후 재사용합니다.

따라서 풀링된 객체가 활성 상태에서만 이벤트를 수신해야 한다면 OnEnable과 OnDisable에서 구독을 관리하는 것이 적절합니다.

### 주의사항

- 동일한 핸들러의 중복 구독
- 구독 해제 누락
- 파괴된 Unity 객체에 대한 참조
- 정적 이벤트와 씬 전환
- 이벤트 구독 이전에 발생한 상태 변경
- 이벤트 핸들러의 실행 순서 및 예외 처리

특히 정적 이벤트는 Domain Reload를 비활성화한 환경에서 이전 Play Mode의 구독 상태가 남을 수 있으므로 명시적인 초기화도 고려해야 합니다.

## UnityEvent와 UnityAction

Unity에서는 Inspector를 통해 이벤트를 연결할 수 있는 UnityEvent를 제공합니다.

대표적인 사례로 UI Button의 OnClick이 있습니다.

```csharp
using UnityEngine;
using UnityEngine.Events;

public class InteractionButton : MonoBehaviour
{
    [SerializeField] private UnityEvent clicked;

    public void Click()
    {
        clicked?.Invoke();
    }
}
```

코드를 통한 구독 및 해제도 가능합니다.

```csharp
clicked.AddListener(OnClicked);

clicked.RemoveListener(OnClicked);
```

UnityAction은 UnityEvent에서 사용하는 콜백 델리게이트 타입입니다.

| 비교 항목 | event Action | UnityEvent |
| --- | --- | --- |
| Inspector 연결 | 기본적으로 불가능 | 가능 |
| 구독 | += | AddListener |
| 구독 해제 | -= | RemoveListener |
| 이벤트 발생 | Invoke | Invoke |
| 활용 | 코드 기반 게임 로직 | UI 및 연출 연결 |
| 호출 비용 | 일반적으로 낮음 | 추가 비용 발생 가능 |

UnityEvent의 RemoveListener는 런타임에 추가한 리스너를 제거할 때 사용합니다. Inspector에서 설정한 영구 리스너와는 구분됩니다.

호출 성능과 Inspector를 통한 설정 편의성을 고려하여 적절한 방식을 선택합니다.

## 확장 및 개선 방향

### 1. ObservableCollection

컬렉션에 요소가 추가되거나 제거되는 등의 변경 사항을 이벤트로 전달하는 C# 컬렉션입니다.

인벤토리와 같은 데이터 목록이 변경되었을 때 UI를 갱신하는 구조에 활용할 수 있습니다.

컬렉션 내부 객체의 개별 프로퍼티 변경까지 자동으로 감지하는 것은 아닙니다.

### 2. 이벤트 데이터 전달

Action<T>를 사용하여 이벤트와 함께 필요한 데이터를 전달할 수 있습니다.

```csharp
public event Action<int> HealthChanged;
public event Action<int> EnemyDefeated;
```

체력 값이나 객체의 ID를 전달하여 구독자가 필요한 작업을 수행하도록 구성할 수 있습니다.

ID를 전달하는 방식에서는 등록된 핸들러가 호출된 이후 각 구독자가 해당 ID를 확인하여 자신의 처리 대상인지 판단합니다.

### 3. 정적 EventManager

여러 시스템에서 공통적으로 사용하는 이벤트를 중앙에서 관리하는 구조입니다.

```csharp
using System;

public static class GameEvents
{
    public static event Action GameOver;
    public static event Action<int> ScoreChanged;

    public static void RaiseGameOver()
    {
        GameOver?.Invoke();
    }

    public static void RaiseScoreChanged(int score)
    {
        ScoreChanged?.Invoke(score);
    }
}
```

전역적인 사건을 전달할 때 편리하지만 특정 객체 내부에서만 필요한 이벤트까지 전역으로 관리할 필요는 없습니다.

### 4. Event Queue

발생한 이벤트를 큐에 저장하고 필요한 시점에 순서대로 처리하는 구조입니다.

```mermaid
flowchart LR
    A[이벤트 발생] --> B[Event Queue]
    B --> C[Event Processor]
    C --> D[구독자 응답]
```

이벤트의 발생 시점과 처리 시점을 분리할 수 있으며, 프레임마다 처리할 이벤트 수를 제한하는 방식으로 확장할 수 있습니다.

Command Pattern과 함께 행동 예약 및 순차 처리 구조에 활용할 수 있습니다.

다만 지연 처리되는 동안 게임 상태가 변경될 수 있으므로 이벤트 발생 당시 필요한 데이터를 보관해야 합니다.

## 학습 중 고민한 내용

### 1. 직접 호출과 이벤트의 차이

직접 메서드를 호출하는 방식은 특정 객체에 작업을 요청하는 것입니다.

```csharp
door.Open();
```

이벤트를 발생시키는 방식은 특정 사건이 발생했다는 사실을 전달하는 것입니다.

```csharp
RoomCleared?.Invoke();
```

작업의 대상과 실행 순서가 명확하다면 직접 호출하는 방식이 더 적절할 수 있습니다.

반면 하나의 사건에 여러 시스템이 독립적으로 반응해야 한다면 옵저버 패턴의 이점이 커집니다.

### 2. 이벤트의 연쇄 호출

```text
MonsterDied
    ↓
RoomCleared
    ↓
RewardCreated
    ↓
InventoryChanged
    ↓
InventoryUI
```

하나의 이벤트에 응답하는 과정에서 또 다른 이벤트를 발생시키는 구조가 반복되면 전체 실행 흐름을 파악하기 어려워질 수 있습니다.

객체 간 직접적인 결합도가 낮아지더라도 디버깅 및 유지보수 비용은 증가할 수 있습니다.

### 3. 전역 EventManager의 과도한 사용

모든 이벤트를 하나의 정적 클래스에 배치하면 다음과 같은 문제가 발생할 수 있습니다.

- 전역 의존성 증가
- 이벤트 발생 위치 및 구독 위치 추적의 어려움
- 씬 전환 시 구독 상태 관리
- 특정 시스템의 내부 이벤트까지 전역으로 노출

이는 이전에 학습한 Singleton Pattern의 전역 의존성 문제와도 연결됩니다.

특정 플레이어의 체력 변경처럼 대상이 명확한 이벤트는 해당 객체에서 직접 관리하는 것으로 충분할 수 있습니다.

### 4. 실행 순서가 중요한 기능

상점 구매 기능을 예로 들어 핵심 처리와 사건에 대한 응답을 구분했습니다.

```mermaid
flowchart TD
    A[구매 가능 여부 검사] --> B{구매 가능}
    B -->|No| C[구매 실패]
    B -->|Yes| D[코인 차감 및 아이템 지급]
    D --> E[구매 완료]
    E --> F[PurchaseCompleted]
    F --> G[UI 갱신]
    F --> H[효과음 재생]
    F --> I[통계 기록]
```

코인 차감과 아이템 지급은 구매 시스템에서 성공과 실패를 일관되게 관리해야 하는 핵심 작업입니다.

UI 갱신과 효과음 재생 등의 독립적인 응답은 구매가 완료된 이후 이벤트를 통해 처리할 수 있습니다.

필수적인 작업의 실행 순서를 이벤트 구독 순서에만 의존하지 않도록 구성하는 것이 중요합니다.

## SOLID 및 설계 원칙

| 원칙 | 적용 내용 |
| --- | --- |
| SRP | 사건 발생과 응답 로직 분리 |
| OCP | 기존 발행자 수정 없이 새로운 관찰자 추가 |
| DIP | 구체적인 응답 객체 대신 이벤트 규약 활용 |
| KISS | 필요한 범위의 이벤트만 구성 |
| YAGNI | 불필요한 전역 이벤트 시스템 방지 |

## 장점과 한계

| 장점 | 한계 |
| --- | --- |
| 객체 간 직접적인 결합도 감소 | 실행 흐름 추적의 어려움 |
| 응답 로직의 독립적인 확장 | 이벤트 연쇄 및 순환 호출 가능성 |
| 게임 로직과 UI 분리 | 구독 및 해제 관리 필요 |
| C# 및 Unity 내장 기능 활용 | 호출 및 메모리 관리 비용 |
| 각 관찰자의 책임 분리 | 전역 이벤트 의존성 증가 가능 |

## 오버엔지니어링에 대한 고민

모든 객체 간 통신을 이벤트로 변경하는 것은 적절하지 않을 수 있습니다.

이벤트를 도입하면 객체 간 직접적인 결합도를 줄일 수 있지만, 구독 관계와 이벤트 발생 시점을 추가로 관리해야 합니다.

| 요구사항 | 설계 방향 |
| --- | --- |
| 특정 객체에 명확한 작업 요청 | 직접 메서드 호출 |
| 특정 사건을 여러 객체에 전달 | Observer Pattern |
| Inspector를 통한 연출 연결 | UnityEvent |
| 여러 시스템에서 전역 사건 공유 | EventManager 검토 |
| 이벤트 처리 시점 및 순서 제어 | Event Queue 검토 |

낮은 결합도는 좋은 설계를 위한 수단이지, 설계의 최종 목적은 아닙니다.

결합도를 낮추기 위해 전체 실행 흐름을 복잡하게 만드는 것은 오히려 유지보수성을 떨어뜨릴 수 있다고 판단했습니다.

## 개인 프로젝트 적용 방향

이전에 제작한 2D 로그라이크 프로젝트의 방 클리어, 미니맵, 상점 및 보스 클리어 시스템을 기준으로 적용 가능성을 고려했습니다.

| 이벤트 | 활용 방향 |
| --- | --- |
| MonsterDied | 남은 몬스터 수 갱신 |
| RoomCleared | 클리어 연출 및 미니맵 갱신 |
| RoomChanged | 현재 방 위치 표시 |
| HealthChanged | 체력 UI 갱신 |
| PurchaseCompleted | 구매 UI 및 효과음 |
| BossDefeated | 클리어 연출 및 결과 화면 |

향후 제작할 2D 모바일 게임에서는 전투 데이터와 UI의 책임을 분리하는 구조에 활용하는 방안을 고려했습니다.

전투 시스템은 데이터 변경 사실을 전달하고, UI와 연출 시스템은 이벤트를 구독하여 필요한 응답을 수행하도록 구성할 수 있습니다.

이전에 학습한 State Pattern의 상태 변경 이벤트와 연계할 수 있으며, 이후 MVP 구조에서 데이터와 화면의 책임을 분리하는 데에도 활용할 수 있습니다.

## 학습 정리

옵저버 패턴을 통해 이벤트 발행자와 구독자의 관계 및 객체 간 결합도를 낮추는 방법을 학습했습니다.

C# 이벤트와 UnityEvent의 차이, 구독 및 해제 시점, 이벤트의 동기적인 호출 방식과 전역 이벤트 관리의 한계를 정리했습니다.

직접 호출은 특정 작업을 요청하는 방식이고, 이벤트는 사건이 발생했다는 사실을 전달하는 방식이라는 관점에서 두 구조를 비교했습니다.

실제 프로젝트에서는 객체 간 결합도뿐만 아니라 실행 흐름의 명확성과 유지보수 비용을 고려하여 패턴을 적용할 계획입니다.

## 참고 자료

- [Unity — Game Programming Patterns Demo](https://github.com/Unity-Technologies/game-programming-patterns-demo)
- [Unity — Level up your code with game programming patterns](https://resources.unity.com/games/level-up-your-code-with-game-programming-patterns)
