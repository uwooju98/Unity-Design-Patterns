# 08. Strategy Pattern

Unity에서 알고리즘과 행동을 독립적인 객체로 분리하고, 런타임에 교체할 수 있는 전략 패턴을 학습했습니다.

ScriptableObject 기반 스킬 시스템을 통해 전략 패턴의 구조를 이해하고, 쿨다운의 관리 위치, 데이터의 소유권, 객체의 생명주기, 실행 방식에 따른 설계 비용을 비교했습니다.

## 사용 목적

동일한 목적을 수행하는 여러 알고리즘이 존재할 때 이를 하나의 클래스에서 조건문으로 관리하면, 새로운 알고리즘이 추가될수록 기존 코드의 복잡성이 증가할 수 있습니다.

Strategy Pattern은 교체 가능한 알고리즘을 각각 캡슐화하고, 실행 주체가 구체적인 구현 대신 공통 추상 타입에 의존하도록 구성하는 행동 패턴입니다.

- 알고리즘과 실행 주체의 분리
- 런타임 전략 교체
- 새로운 알고리즘의 독립적인 확장
- 복잡한 조건 분기 감소
- 상속 대신 합성을 활용한 행동 구성

전략 패턴은 조건문 자체를 제거하는 것이 아니라, 알고리즘을 선택하는 책임과 실행하는 책임을 분리하는 것을 목적으로 합니다.

## 기본 구성

| 구성 요소 | 구현 유형 | 역할 |
| --- | --- | --- |
| Context | 구체 클래스 | 전략 참조 및 실행 |
| Strategy | 인터페이스 또는 추상 클래스 | 전략의 공통 규약 정의 |
| ConcreteStrategy | 구체 클래스 | 실제 알고리즘 구현 |
| Client | 외부 객체 | 사용할 전략 선택 및 전달 |

```mermaid
classDiagram
    class Context {
        -Strategy currentStrategy
        +SetStrategy()
        +Execute()
    }

    class Strategy {
        <<abstract>>
        +Execute()
    }

    class ConcreteStrategyA
    class ConcreteStrategyB
    class Client

    Client --> Context : 전략 선택 및 전달
    Context --> Strategy : 참조
    Strategy <|-- ConcreteStrategyA
    Strategy <|-- ConcreteStrategyB
```

ConcreteStrategy는 Strategy를 상속하거나 구현합니다. 이는 IS-A 관계에 해당합니다.

Context는 Strategy를 상속하지 않고 참조합니다. 이는 HAS-A 관계에 해당하며, 합성을 활용하여 실행할 행동을 구성합니다.

Context는 구체적인 전략의 내부 구현을 알 필요가 없으며, 공통 규약을 통해 전략을 실행합니다.

## Unity에서의 구현 구조

강의에서는 ScriptableObject를 활용한 스킬 시스템을 통해 전략 패턴을 학습했습니다.

| 클래스 | 클래스 유형 | 패턴 내 역할 |
| --- | --- | --- |
| Ability | ScriptableObject 추상 클래스 | Strategy |
| FirstAidAbility | ScriptableObject 구체 클래스 | ConcreteStrategy |
| RadarAbility | ScriptableObject 구체 클래스 | ConcreteStrategy |
| AirSupportAbility | ScriptableObject 구체 클래스 | ConcreteStrategy |
| AbilityRunner | MonoBehaviour 구체 클래스 | Context |
| StreakCounter | MonoBehaviour 구체 클래스 | Client |
| AbilityThreshold | 구조체 | 전략 선택 조건 |

```mermaid
flowchart TD
    A[StreakCounter] -->|전략 선택 및 주입| B[AbilityRunner]
    B -->|공통 타입 참조| C[Ability]
    D[FirstAidAbility] -->|상속| C
    E[RadarAbility] -->|상속| C
    F[AirSupportAbility] -->|상속| C
```

### ScriptableObject를 활용한 전략

ScriptableObject를 활용하면 각 전략을 에셋으로 생성하고 Inspector를 통해 설정할 수 있습니다.

```csharp
[SerializeField] private Ability currentAbility;
```

AbilityRunner는 FirstAidAbility와 같은 구체적인 타입이 아니라 공통 추상 타입인 Ability를 참조합니다.

```csharp
currentAbility.Use(gameObject);
```

실제 호출되는 Use 메서드는 현재 참조하고 있는 구체 전략에 따라 결정됩니다.

이를 통해 새로운 스킬이 추가되더라도 기존 Runner의 실행 구조를 유지할 수 있습니다.

### virtual, override, base

강의에서는 Ability의 virtual 메서드를 활용하여 로그, 사운드, 파티클 등의 공통 실행 로직을 관리했습니다.

구체 전략은 override를 통해 자신만의 행동을 구현하고, base.Use()를 호출하여 부모 클래스의 공통 기능을 재사용합니다.

```csharp
public override void Use(GameObject user)
{
    base.Use(user);

    // 구체 전략의 고유 행동
}
```

이러한 구조에서는 공통 실행 규칙을 재사용하면서 각 스킬의 고유 행동을 분리할 수 있습니다.

다만 부모 메서드에서 실행이 중단되더라도 자식 메서드까지 종료되는 것은 아닙니다.

```csharp
base.Use(user);

// 부모 메서드에서 return하더라도 실행될 수 있음
ExecuteEffect();
```

쿨다운과 같은 사용 조건을 부모 클래스에서 검사한다면, 실행 성공 여부를 반환하거나 사용 조건을 통과한 경우에만 고유 행동을 호출하는 구조를 고려해야 합니다.

## 런타임 전략 교체

강의에서는 아이템 획득 횟수에 따라 사용할 수 있는 스킬을 변경했습니다.

StreakCounter는 현재 획득 횟수를 기준으로 조건을 만족하는 가장 높은 단계의 스킬을 선택합니다.

선택한 전략은 AbilityRunner의 프로퍼티를 통해 전달합니다.

```csharp
abilityRunner.CurrentAbility = selectedAbility;
```

이는 프로퍼티를 통한 의존성 주입(Property Injection)의 형태로 볼 수 있습니다.

```mermaid
flowchart TD
    A[아이템 획득] --> B[GameEvents]
    B --> C[StreakCounter]
    C --> D[현재 카운트 증가]
    D --> E[조건에 맞는 전략 선택]
    E --> F[AbilityRunner에 전략 주입]
    F --> G[버튼 상태 갱신]
    G --> H[선택된 전략 실행 가능]
```

이 과정에서 이전에 학습한 Observer Pattern도 함께 활용됩니다.

| 구성 요소 | 책임 |
| --- | --- |
| GameEvents | 아이템 획득 사실 전달 |
| StreakCounter | 전략 선택 |
| AbilityRunner | 전략 참조 및 실행 |
| Ability | 구체적인 행동 수행 |

여러 디자인 패턴이 각각 다른 문제를 해결하면서 하나의 시스템 안에서 함께 사용될 수 있다는 점을 확인했습니다.

## 학습 중 고민한 내용

### 1. 쿨다운은 어느 클래스에서 관리해야 하는가?

스킬에 쿨다운 기능을 추가하면서 실행 조건과 런타임 상태를 어느 객체에서 관리해야 하는지 고민했습니다.

처음에는 스킬의 실행 조건과 실제 행동을 동일한 클래스에서 관리하는 것이 높은 응집도를 유지하는 데 유리하다고 생각했습니다.

그러나 ScriptableObject의 공유 특성과 런타임 전략 교체를 고려하면서 여러 설계 방식을 비교하게 되었습니다.

### 설계 A — Ability에서 관리

공유 설정과 마지막 사용 시간을 모두 Ability에 저장하는 방식입니다.

```csharp
// Ability
private float cooldown;
private float lastUsedTime;
```

Ability가 자신의 쿨다운을 직접 검사하므로 Runner는 실행 요청만 전달하면 됩니다.

```mermaid
flowchart TD
    A[Player] --> D[Ability.asset]
    B[Enemy A] --> D
    C[Enemy B] --> D
    D --> E[기본 쿨다운]
    D --> F[공유된 마지막 사용 시간]
```

**장점**

- 스킬 실행 조건과 행동의 높은 응집도
- 간단한 호출부
- 실행 규칙을 한곳에서 관리

**한계**

- 동일한 ScriptableObject를 참조하면 쿨다운까지 공유
- 캐릭터별 강화 및 쿨다운 감소 적용의 어려움
- 에셋과 개별 캐릭터의 생명주기 불일치

플레이어와 적 AI 10명이 동일한 FirstAidAbility.asset을 참조한다면 한 객체의 스킬 사용이 다른 객체의 쿨다운에도 영향을 줄 수 있습니다.

이는 동일한 클래스를 사용하기 때문이 아니라 동일한 객체 인스턴스를 참조하기 때문에 발생하는 문제입니다.

### 설계 B — AbilityRunner에서 관리

기본 쿨다운은 Ability에 저장하고, 개별 사용자의 런타임 상태는 AbilityRunner에서 관리하는 방식입니다.

```csharp
// Ability
public float Cooldown => cooldown;

// AbilityRunner
private float nextAvailableTime;
```

```mermaid
flowchart TD
    A[Player Runner] --> D[Ability.asset]
    B[Enemy A Runner] --> D
    C[Enemy B Runner] --> D

    A --> E[개별 쿨다운 A]
    B --> F[개별 쿨다운 B]
    C --> G[개별 쿨다운 C]

    D --> H[공통 설정 및 행동]
```

**장점**

- 공유 설정과 개별 실행 상태 분리
- ScriptableObject 복제 불필요
- 전략 교체 및 객체 관리가 단순함
- 사용자별 독립적인 쿨다운 관리

**한계**

- Runner에 실행 조건과 상태 관리 책임이 집중될 수 있음
- 스킬별 고유 상태가 증가하면 추가적인 관리 구조 필요
- 하나의 시간 필드만 사용하면 이전 스킬의 쿨다운 유지가 어려움
- Ability를 직접 호출할 경우 Runner의 실행 조건을 우회할 가능성

공통적인 실행 규칙은 Runner에서 관리하되, 구체적인 스킬의 행동까지 Runner가 판단하지 않도록 주의해야 합니다.

### 설계 C — 별도의 런타임 상태 객체

공유 설정과 개별 상태를 분리하기 위해 AbilityInstance와 같은 일반 C# 클래스를 구성하는 방식입니다.

```mermaid
flowchart TD
    A[AbilityRunner] --> B[AbilityInstance]
    B --> C[Ability.asset]
    B --> D[개별 쿨다운]
    B --> E[강화 레벨]
    B --> F[남은 사용 횟수]
    C --> G[공통 설정 및 행동]
```

스킬별 쿨다운, 강화 상태, 충전 횟수 등의 데이터가 증가하는 경우 개별 런타임 객체에서 상태를 관리할 수 있습니다.

**장점**

- 데이터 소유권 및 생명주기의 명확한 구분
- 다수의 스킬 관리에 유리
- 일반 C# 클래스를 통한 테스트 가능
- 공유 데이터와 개별 상태의 독립적인 확장

**한계**

- 클래스 및 연결 구조 증가
- 초기 설계 비용
- 현재 요구사항보다 과도한 추상화가 될 가능성

현재 실습에서는 장착하는 스킬이 하나이므로 별도의 런타임 객체가 반드시 필요한 것은 아니라고 판단했습니다.

### 설계 D — ScriptableObject 런타임 복제

설계 A의 응집도를 유지하면서 공유 상태의 문제를 해결하기 위해 ScriptableObject를 런타임에 복제하는 방식도 구현했습니다.

```csharp
runtimeAbility = Instantiate(sourceAbility);
```

```mermaid
flowchart TD
    A[Ability 원본 에셋]
    A -->|Instantiate| B[Ability Clone A]
    A -->|Instantiate| C[Ability Clone B]
    B --> D[Player]
    C --> E[Enemy]
```

각 캐릭터가 별도의 Ability 인스턴스를 사용하므로 쿨다운을 독립적으로 관리할 수 있습니다.

ScriptableObject를 생성하는 방법도 함께 비교했습니다.

| 구분 | Instantiate | CreateInstance |
| --- | --- | --- |
| 생성 방식 | 기존 객체 복제 | 새로운 객체 생성 |
| 에셋 설정값 | 기존 값 복사 | 별도 초기화 필요 |
| 활용 | 설정된 에셋을 기반으로 개별 객체 생성 | 런타임에서 새로운 설정 구성 |

Instantiate를 사용하더라도 Sprite, AudioClip 등의 외부 에셋 참조까지 반드시 복제되는 것은 아닙니다.

**장점**

- 기존 Ability 구조 유지
- 스킬 실행 규칙 및 상태의 높은 응집도
- 캐릭터별 개별 상태 관리

**한계**

- 원본 에셋과 런타임 복제본 구분 필요
- 객체 생성 및 제거 관리
- 전략 교체에 따른 초기화 정책 필요
- 복제본의 메모리 및 생명주기 관리

### 2. ScriptableObject 복제 과정에서 발견한 문제

설계 D를 구현하는 과정에서 원본 에셋과 복제본의 참조 관계를 명확하게 구분하지 않아 의도하지 않은 동작이 발생했습니다.

```csharp
if (currentAbility == value)
    return;
```

currentAbility가 런타임 복제본이고 value가 원본 에셋이라면, 동일한 원본에서 생성한 객체라도 서로 다른 인스턴스이므로 동일하게 비교되지 않습니다.

StreakCounter에서는 아이템을 획득할 때마다 현재 조건에 맞는 전략을 다시 전달하고 있었습니다.

따라서 전략이 실제로 변경되지 않았음에도 새로운 복제본이 반복적으로 생성될 수 있었습니다.

| 상황 | 의도하지 않은 동작 |
| --- | --- |
| 동일 전략 재주입 | 불필요한 복제본 생성 |
| 복제본 재생성 | 쿨다운 초기화 |
| 이전 참조 덮어쓰기 | 기존 복제본 정리 누락 |
| 전략 교체 | 이전 상태 유지 여부 결정 필요 |

이를 해결하기 위해 원본과 복제본을 별도로 참조하는 구조를 고려했습니다.

```csharp
private Ability sourceAbility;
private Ability runtimeAbility;
```

```csharp
if (sourceAbility == value)
    return;
```

기존 복제본은 필요에 따라 제거해야 하며, Runner가 파괴될 때도 자신이 생성한 복제본의 생명주기를 정리해야 합니다.

만약 이전에 사용하던 전략의 쿨다운을 유지해야 한다면 Dictionary를 통해 원본별 복제본을 보관하는 구조까지 고려할 수 있습니다.

하나의 상태 공유 문제를 해결하기 위해 새로운 객체 관리 책임이 지속적으로 추가되는 것을 확인했습니다.

### Unity 생명주기 메서드와 기능 메서드의 구분

전략을 교체하면서 기존 Ability의 OnDisable()을 직접 호출하려고 했습니다.

그러나 OnDisable()은 private으로 선언되어 있어 AbilityRunner에서 접근할 수 없었습니다.

접근 제한자를 변경하는 대신 초기화 기능을 별도의 메서드로 분리하는 방식을 고려했습니다.

```csharp
public void ResetCooldown()
{
    // 쿨다운 초기화
}
```

OnDisable()은 Unity가 객체의 생명주기에 따라 호출하는 메시지 메서드입니다.

직접 호출하더라도 객체 자체가 비활성화되는 것은 아닙니다.

외부에서 필요한 것은 생명주기 메서드의 실행이 아니라 쿨다운 초기화라는 명확한 작업이므로, 해당 목적에 맞는 기능 메서드를 제공하는 것이 적절하다고 판단했습니다.

### 3. 네 가지 설계의 비교 및 판단

| 비교 항목 | A: Ability | B: Runner | C: Instance | D: 복제본 |
| --- | --- | --- | --- | --- |
| 개별 상태 관리 | 공유 상태 | 가능 | 가능 | 가능 |
| 공유 설정 재사용 | 가능 | 가능 | 가능 | 설정 복제 |
| 전략의 응집도 | 높음 | 설계에 따라 다름 | 유지 가능 | 높음 |
| 별도 클래스 | 불필요 | 불필요 | 필요 | 불필요 |
| 복제본 관리 | 불필요 | 불필요 | 불필요 | 필요 |
| 빈번한 전략 교체 | 상태 공유 주의 | 단순함 | 상태 정책 필요 | 생명주기 관리 필요 |
| 다중 스킬 확장 | 제한적 | 추가 상태 관리 필요 | 유리 | 복제본 관리 필요 |

처음에는 A안을 선택하고, 공유 상태의 문제를 해결하기 위해 D안을 구현했습니다.

그러나 런타임에 전략을 교체하는 과정에서 기존 복제본의 제거, 원본과 복제본 비교, 상태 초기화 등의 추가적인 관리 비용을 확인했습니다.

```mermaid
flowchart TD
    A[A안 선택: Ability 내부 상태 관리]
    A --> B[ScriptableObject 상태 공유 문제]
    B --> C[D안 구현: 개별 복제]
    C --> D[객체 생성 및 생명주기 관리 증가]
    D --> E[B안 재검토]
    E --> F[공유 설정과 개별 실행 상태 분리]
```

현재 실습에서는 장착하는 스킬이 하나이고 쿨다운 계산 방식이 공통적이므로 B안이 더 단순한 구조라고 판단했습니다.

다만 스킬마다 서로 다른 런타임 상태가 필요하거나 전략의 개별 인스턴스를 유지해야 하는 상황에서는 C안이나 D안도 충분히 합리적인 선택이 될 수 있습니다.

특정 클래스의 응집도를 높이는 것과 시스템 전체의 복잡성을 줄이는 것은 항상 같은 결과를 가져오지 않는다는 점을 학습했습니다.

## 데이터 표현 방식에 대한 고민

### 1. 마지막 사용 시간

쿨다운을 계산하기 위해 마지막 사용 시간을 저장하는 방법을 먼저 검토했습니다.

```csharp
private float lastUsedTime;

public float RemainingCooldown =>
    Mathf.Max(0f,
        cooldown - (Time.time - lastUsedTime));
```

초기 상태에서 스킬을 즉시 사용하려면 마지막 사용 시간의 초기값도 고려해야 합니다.

초기값으로 음의 무한대를 활용할 수 있습니다.

```csharp
private float lastUsedTime = float.NegativeInfinity;
```

이는 특별한 값으로 특정 상태를 표현하는 Sentinel Value의 활용 사례입니다.

### 2. NegativeInfinity와 NaN

float와 double은 일반적인 유한값 외에도 특수한 부동소수점 값을 표현할 수 있습니다.

| 값 | 의미 |
| --- | --- |
| PositiveInfinity | 양의 무한대 |
| NegativeInfinity | 음의 무한대 |
| NaN | Not a Number |

NegativeInfinity 자체가 잘못된 값은 아니며 현재 쿨다운 계산에서도 정상적인 초기값으로 활용할 수 있습니다.

다만 무한대끼리의 특정 연산이나 잘못된 외부 능력치 계산을 통해 NaN이 발생할 수 있다는 점을 추가로 학습했습니다.

NaN은 일반적인 비교 연산에서 주의해야 합니다.

```csharp
float value = float.NaN;

bool result = value > 0f; // false
```

쿨다운 검사에서 NaN이 발생하면 사용 가능 여부를 잘못 판단할 수 있습니다.

외부에서 전달되는 수치나 계산 결과를 검증할 때 다음 메서드를 활용할 수 있습니다.

```csharp
float.IsNaN(value);
float.IsInfinity(value);
```

모든 연산마다 검증을 추가하기보다는 데이터가 유입되는 경계에서 유효성을 검증하는 방어적 프로그래밍을 고려했습니다.

### 3. 다음 사용 가능 시간

특수한 초기값 없이 쿨다운을 표현하기 위해 다음 사용 가능 시간을 저장하는 방식을 검토했습니다.

```csharp
private float nextAvailableTime = 0f;

public bool IsOnCooldown =>
    Time.time < nextAvailableTime;

public float RemainingCooldown =>
    Mathf.Max(0f, nextAvailableTime - Time.time);
```

스킬 사용에 성공하면 다음 사용 가능 시간을 저장합니다.

```csharp
nextAvailableTime = Time.time + currentAbility.Cooldown;
```

| 비교 항목 | LastUsedTime | NextAvailableTime |
| --- | --- | --- |
| 저장하는 데이터 | 마지막 사용 시점 | 다음 사용 가능 시점 |
| 초기값 | 별도 초기화 고려 | 0 |
| 쿨다운 검사 | 경과 시간 계산 | 종료 시간 비교 |
| 남은 시간 | 쿨다운에서 경과 시간 차감 | 종료 시간에서 현재 시간 차감 |
| 기본 쿨다운 변경 | 계산 결과에 즉시 반영 가능 | 종료 시간 조정 필요 |

현재 요구사항에서는 스킬 사용 시점에 쿨다운이 결정되므로 NextAvailableTime을 사용하는 방식이 더 직관적이라고 판단했습니다.

다만 진행 중인 쿨다운에 감소 효과를 적용해야 한다면 종료 시간을 조정하는 별도의 규칙이 필요합니다.

또한 특수한 초기값을 사용하지 않는다고 해서 외부 데이터의 오류나 NaN 발생 가능성까지 모두 제거되는 것은 아닙니다.

동일한 기능이라도 어떤 데이터를 저장할 것인지에 따라 코드의 연산 과정과 복잡성이 달라질 수 있다는 점을 학습했습니다.

## 실행 방식에 대한 고민

### 1. Update를 사용해야 하는가?

쿨다운 중 버튼의 interactable을 비활성화하고, 쿨다운이 종료되면 다시 활성화하는 기능을 구현하면서 Update 사용 여부를 고민했습니다.

```csharp
bool canUse = !IsOnCooldown;

if (abilityButton.interactable != canUse)
{
    abilityButton.interactable = canUse;
}
```

Update에서는 현재 시간과 다음 사용 가능 시간을 비교하여 버튼 상태를 갱신할 수 있습니다.

하지만 매 프레임 실행하는 것이 효율적인지, 다른 실행 방식으로 대체할 수 있는지를 함께 검토했습니다.

### 2. Coroutine을 활용한 처리

쿨다운 종료 시점이 정해져 있다면 Coroutine을 활용할 수 있습니다.

```csharp
abilityButton.interactable = false;

yield return new WaitForSeconds(remainingCooldown);

abilityButton.interactable = true;
```

고정된 시간 이후에 한 번만 실행해야 하는 작업에서는 간결한 구조를 만들 수 있습니다.

그러나 전략 패턴과 결합할 경우 다음 상황을 고려해야 합니다.

- 쿨다운 중 전략 교체
- 이전 Coroutine의 중단
- 중복 Coroutine 실행 방지
- 새로운 전략의 남은 쿨다운 확인
- 객체 비활성화 및 재활성화
- 쿨다운 감소 또는 초기화 효과

Coroutine을 사용하여 Update의 반복 검사를 제거하더라도 새로운 관리 비용이 발생할 수 있습니다.

또한 Coroutine은 별도의 스레드에서 실행되는 것이 아니라 Unity의 실행 루프에 의해 관리됩니다.

### 3. Event를 활용한 처리

쿨다운의 시작과 종료를 이벤트로 전달하는 방식도 검토했습니다.

```csharp
public event Action CooldownStarted;
public event Action CooldownEnded;
```

여러 시스템이 쿨다운의 변경 사실을 전달받아야 한다면 Observer Pattern을 함께 활용할 수 있습니다.

다만 이벤트 자체에는 시간의 경과를 추적하는 기능이 없습니다.

쿨다운 종료를 감지하려면 Update, Coroutine, Timer 등의 별도 실행 방식이 필요합니다.

### 4. 실행 방식 비교

| 비교 항목 | Update | Coroutine | Event + Timer |
| --- | --- | --- | --- |
| 동작 원리 | 지속적인 상태 검사 | 시간 또는 조건에 따른 실행 재개 | 변경 사실 전달 |
| 전략 교체 대응 | 비교적 단순 | 중단 및 재시작 관리 | 상태 및 구독 관리 |
| 고정된 지연 작업 | 가능 | 적합 | 추가 구조 필요 |
| 실시간 UI 표시 | 적합 | 반복 처리 필요 | 별도 갱신 필요 |
| 여러 시스템에 알림 | 별도 구현 | 별도 구현 | 적합 |
| 생명주기 관리 | 비교적 단순 | 추가 관리 필요 | 구독 및 해제 필요 |

현재 실습에서는 소수의 스킬 버튼을 관리하며, 전략이 런타임에 교체됩니다.

따라서 간단한 시간 비교를 매 프레임 수행하는 Update 방식도 충분히 합리적이라고 판단했습니다.

### 5. 앞으로의 실행 방식 선택 기준

| 판단 기준 | 고려할 질문 |
| --- | --- |
| 실행 시점 | 언제 작업을 수행해야 하는가? |
| 실행 빈도 | 매 프레임 실행해야 하는가? |
| 예측 가능성 | 실행 시점을 미리 알 수 있는가? |
| 변경 가능성 | 실행 조건이 도중에 달라지는가? |
| 연산 비용 | 한 번의 실행 비용은 얼마나 큰가? |
| 객체 수 | 동시에 얼마나 많은 객체가 실행하는가? |
| 통신 범위 | 다른 시스템에도 변경 사실을 전달해야 하는가? |
| 생명주기 | 객체 제거 및 비활성화에 어떻게 대응하는가? |
| 유지보수 | 추가적인 관리 비용이 발생하는가? |

기능의 특성에 따라 다음과 같은 실행 방식을 고려할 수 있습니다.

| 실행 방식 | 활용 사례 |
| --- | --- |
| Update | 입력, 지속적인 상태 검사 |
| FixedUpdate | 물리 시뮬레이션에 맞춘 처리 |
| LateUpdate | 카메라 추적 등 후속 처리 |
| Coroutine | 컷씬, 시간 지연, 순차 작업 |
| Event | 체력 변경, 사망, 방 클리어 알림 |
| 직접 호출 | 데미지 적용, 아이템 구매 |
| Timer | 다수의 시간 기반 작업 |

Update를 제거하는 것 자체가 최적화의 목적이 되어서는 안 됩니다.

단순한 비교 연산과 경로 탐색, 객체 생성, UI 재구성 등의 연산은 동일한 실행 횟수를 가지더라도 비용이 다릅니다.

실제 성능 문제는 Unity Profiler를 통해 확인하고, 필요한 부분을 중심으로 개선하는 것이 중요하다고 판단했습니다.

## State Pattern과의 차이

Strategy Pattern과 State Pattern은 공통 추상 타입을 참조하고 다형성을 통해 행동을 실행한다는 점에서 유사한 구조를 가집니다.

그러나 해결하려는 문제가 다릅니다.

| 비교 항목 | Strategy | State |
| --- | --- | --- |
| 핵심 질문 | 어떻게 수행하는가? | 현재 어떤 상태인가? |
| 사용 목적 | 알고리즘 및 행동 방식 교체 | 상태에 따른 행동 변화 |
| 교체 이유 | 수행 방법 변경 | 상태 및 전환 조건 변화 |
| 구현체 관계 | 일반적으로 독립적 | 상태 전환 관계 존재 가능 |
| 예시 | 공격 방식, 경로 탐색 | Idle, Walk, Jump |

두 패턴은 서로 배타적이지 않습니다.

```mermaid
flowchart TD
    A[Monster StateMachine] --> B[IdleState]
    A --> C[ChaseState]
    A --> D[AttackState]

    C --> E[PathFindingStrategy]
    E --> F[AStar]
    E --> G[Dijkstra]
```

State Pattern을 활용하여 몬스터의 현재 행동 상태를 결정하고, Strategy Pattern을 활용하여 해당 행동을 수행하는 방법을 선택할 수 있습니다.

누가 구현체를 교체하는지만으로 두 패턴을 구분하기보다는 설계 목적과 교체되는 대상의 의미를 기준으로 판단하는 것이 중요합니다.

## 데이터의 차이와 행동의 차이

스킬 시스템을 설계하면서 데이터가 다르다는 이유만으로 구체 클래스를 추가할 필요는 없다는 점도 고려했습니다.

| 스킬 | 차이점 |
| --- | --- |
| IceArrow | 공격력 10 |
| WaterArrow | 공격력 20 |
| FireArrow | 공격력 30 |

위 스킬들이 공격력과 시각적 설정만 다르고 동일한 공격 로직을 사용한다면 하나의 DamageAbility 클래스를 기반으로 여러 에셋을 생성할 수 있습니다.

```mermaid
flowchart TD
    A[DamageAbility 클래스]
    A --> B[IceArrow.asset]
    A --> C[WaterArrow.asset]
    A --> D[FireArrow.asset]
```

반면 공격, 회복, 보호막처럼 수행하는 행동 자체가 다르다면 구체 전략을 분리할 이유가 생깁니다.

```mermaid
flowchart TD
    A[Ability 추상 클래스]
    A --> B[DamageAbility]
    A --> C[HealAbility]
    A --> D[ShieldAbility]
```

데이터의 차이는 설정으로 관리하고, 행동과 책임의 차이는 클래스 분리를 고려하는 기준으로 활용할 수 있습니다.

## SOLID 및 설계 원칙

| 원칙 | 적용 내용 |
| --- | --- |
| SRP | 전략 선택, 실행, 런타임 상태 관리 책임 구분 |
| OCP | 공통 규약을 유지하며 새로운 전략 추가 |
| LSP | 구체 전략이 공통 Strategy의 계약을 충족 |
| DIP | 구체 전략 대신 인터페이스 또는 추상 클래스에 의존 |
| KISS | 현재 요구사항에 필요한 수준의 구조 선택 |
| YAGNI | 사용하지 않을 확장 구조의 사전 구현 방지 |

전략 패턴을 적용한다고 모든 설계 원칙이 자동으로 충족되는 것은 아닙니다.

Context가 구체 전략의 타입을 검사하여 서로 다른 행동을 직접 처리한다면 새로운 전략을 추가할 때 기존 Context의 수정이 필요할 수 있습니다.

또한 클래스별 책임을 분리하더라도 전체 시스템의 연결 및 관리 비용이 지나치게 증가하지 않도록 주의해야 합니다.

## 장점과 한계

| 장점 | 한계 |
| --- | --- |
| 런타임 알고리즘 교체 | 클래스 수 증가 |
| 전략별 독립적인 확장 | 전략 선택 책임 필요 |
| 조건 분기 감소 | 간접 참조에 따른 추적 비용 |
| 알고리즘 재사용 | 런타임 상태 관리 필요 |
| 독립적인 테스트 가능 | 단순한 기능에는 과도한 구조가 될 수 있음 |

전략의 개수만으로 패턴의 필요성을 결정하기보다는 각 알고리즘의 복잡성, 재사용성, 변경 가능성을 고려해야 합니다.

## 오버엔지니어링에 대한 고민

이번 학습에서는 설계 A의 문제를 해결하기 위해 설계 D를 적용했지만, 실제 구현 과정에서 새로운 객체 관리 비용이 발생했습니다.

이러한 경험을 통해 하나의 문제를 해결하기 위해 추가한 구조가 또 다른 문제를 발생시키고 있지는 않은지 확인하는 것이 중요하다고 생각했습니다.

| 요구사항 | 설계 방향 |
| --- | --- |
| 알고리즘이 하나뿐임 | 일반 메서드 |
| 단순한 수치 차이 | 데이터 및 ScriptableObject |
| 간단한 행동 분기 | 조건문 |
| 교체 가능한 복잡한 행동 | Strategy Pattern |
| 사용자별 공통적인 런타임 상태 | Context에서 관리 |
| 다수의 개별 스킬 상태 | 런타임 상태 객체 검토 |
| 전략 객체 자체의 독립적인 상태 | 개별 인스턴스 검토 |

앞으로 객체의 책임을 배치할 때는 다음 기준을 우선 고려할 계획입니다.

1. 이 데이터는 누구에게 속하는가?
2. 동일한 데이터가 여러 객체에서 공유되어야 하는가?
3. 어떤 시점에 생성되고 초기화되어야 하는가?
4. 런타임에 변경되는가?
5. 새로운 구조가 해결하는 문제는 무엇인가?
6. 추가되는 관리 비용을 감당할 만큼 이점이 존재하는가?

좋은 설계는 특정 클래스의 응집도나 확장성을 최대한 높이는 것이 아니라 시스템 전체의 복잡성을 적절하게 관리하는 것이라고 판단했습니다.

## 개인 프로젝트 적용 방향

이전에 제작한 2D 로그라이크 프로젝트에서는 IAttack과 IMonsterAI를 활용하여 몬스터의 공격 방식과 이동 행동을 분리했습니다.

해당 구조를 통해 상속에만 의존하지 않고 행동을 독립적으로 구성하는 전략 패턴과 유사한 설계 원리를 확인할 수 있었습니다.

향후 제작할 2D 모바일 게임에서는 다음과 같은 기능에 전략 패턴을 활용하는 방안을 고려했습니다.

| 시스템 | 전략 구성 |
| --- | --- |
| 스킬 시스템 | 공격, 회복, 보호막, 빙결 |
| 몬스터 공격 | 근접, 원거리, 범위 공격 |
| 몬스터 이동 | 추적, 순찰, 거리 유지 |
| 무기 시스템 | 단발, 연속, 확산 발사 |
| 경로 탐색 | 상황에 따른 탐색 알고리즘 |

개인 프로젝트의 규모와 개발 기간을 고려하여 처음부터 범용적인 스킬 프레임워크를 구현하기보다는 공유 설정과 개별 실행 상태를 분리하는 단순한 구조에서 시작할 계획입니다.

필요한 기능이 증가할 경우 별도의 런타임 상태 객체와 인터페이스를 도입하는 방향으로 확장할 수 있습니다.

## 학습 정리

Strategy Pattern을 통해 행동을 독립적으로 분리하고 런타임에 교체하는 구조를 학습했습니다.

ScriptableObject 기반 스킬 시스템의 쿨다운을 구현하면서 데이터의 소유권, 공유 범위, 객체의 생명주기에 따라 적절한 설계가 달라질 수 있다는 점을 확인했습니다.

설계 A와 D를 검토하고 구현 과정에서 발생하는 문제를 분석한 뒤, 현재 요구사항에는 공유 설정과 개별 실행 상태를 분리하는 B안이 더 적절하다고 판단했습니다.

또한 Update, Coroutine, Event의 실행 특성을 비교하고, 마지막 사용 시간 대신 다음 사용 가능 시간을 저장하는 방식으로 데이터 표현을 개선하는 방향을 고려했습니다.

이번 학습을 통해 정리한 주요 설계 관점은 다음과 같습니다.

- 행동의 수행 책임과 실행 상태의 소유권은 반드시 동일한 클래스에 존재할 필요가 없습니다.
- 클래스 분리뿐만 아니라 인스턴스의 공유 범위를 변경하는 것도 하나의 설계 방법입니다.
- Update 자체보다 실행되는 작업의 비용을 고려해야 합니다.
- 데이터의 차이와 행동의 차이를 구분해야 합니다.
- 하나의 문제를 해결하기 위해 도입한 구조가 전체 시스템의 복잡성을 증가시키는지 확인해야 합니다.

앞으로는 디자인 패턴을 적용하는 것 자체를 목적으로 삼기보다 실제 요구사항에 적합한 구조를 선택하고, 필요에 따라 개선하는 방향으로 개발할 계획입니다.

## 참고 자료

- [Unity — Game Programming Patterns Demo](https://github.com/Unity-Technologies/game-programming-patterns-demo)
- [Unity — Level up your code with game programming patterns](https://resources.unity.com/games/level-up-your-code-with-game-programming-patterns)
