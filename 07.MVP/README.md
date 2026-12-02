# 07. MVP (Model-View-Presenter)

Unity에서 게임 데이터와 시각적 표현을 분리하고, Presenter를 통해 두 요소를 연결하는 MVP 패턴을 학습했습니다.

데이터의 변경과 UI 갱신을 분리하는 구조를 정리하고, 책임 분리가 유지보수, 분업, 테스트에 미치는 영향을 학습했습니다.

## 사용 목적

게임 개발에서 데이터 관리, 사용자 입력, 게임 로직 및 UI 갱신을 하나의 클래스에서 처리하면 기능이 추가될수록 클래스의 책임이 증가할 수 있습니다.

MVP는 데이터와 표현, 두 요소를 연결하는 책임을 분리하여 각 구성 요소의 의존성을 관리하는 것을 목적으로 합니다.

UI의 표현 방식이 변경되더라도 게임 데이터와 핵심 규칙에 미치는 영향을 최소화할 수 있습니다.

## 기본 구성

| 구성 요소 | 역할 |
| --- | --- |
| Model | 데이터 및 관련 규칙 관리 |
| View | 데이터의 시각적 표현 및 사용자 입력 전달 |
| Presenter | Model과 View 연결 및 갱신 흐름 관리 |

```mermaid
flowchart LR
    M[Model] -->|데이터 변경 이벤트| P[Presenter]
    P -->|데이터 변경 요청| M
    P -->|UI 갱신| V[View]
    V -->|사용자 입력| P
```

Model은 View의 구체적인 구현을 알 필요가 없습니다.

Presenter는 Model의 데이터를 조회하고 View에 반영하며, 사용자 입력에 따른 작업을 Model에 요청합니다.

View는 게임 데이터의 원본을 직접 관리하지 않고 전달받은 데이터를 표현합니다.

## MVC와 MVP

MVP는 MVC(Model-View-Controller)에서 파생된 아키텍처 패턴입니다.

| 비교 항목 | MVC | MVP |
| --- | --- | --- |
| 데이터 관리 | Model | Model |
| 표현 | View | View |
| 중개 역할 | Controller | Presenter |
| 주요 책임 | 사용자 입력 및 Model 제어 | Model과 View 연결 |
| Model과 View의 관계 | 직접적인 연결이 존재할 수 있음 | 직접적인 연결을 최소화 |

MVC와 MVP는 구현 방식에 따라 세부적인 참조 관계가 달라질 수 있습니다.

이번 학습에서는 Presenter가 Model의 변경 사항을 전달받아 View를 갱신하는 구조를 중심으로 살펴봤습니다.

## Unity에서의 구현 구조

Unity의 uGUI를 활용한 체력 시스템을 통해 MVP의 동작 원리를 학습했습니다.

| 클래스 및 구성 요소 | 구현 유형 | 책임 |
| --- | --- | --- |
| Health | MonoBehaviour 구체 클래스 | 체력 데이터 및 변경 규칙 관리 |
| HealthPresenter | MonoBehaviour 구체 클래스 | Model과 View 연결 |
| Slider | Unity UI 컴포넌트 | 체력 비율 표현 |
| Text | Unity UI 컴포넌트 | 체력 수치 표현 |
| ClickDamage | MonoBehaviour 구체 클래스 | 입력 감지 및 데미지 요청 |

HealthPresenter는 Health와 UI 컴포넌트를 참조합니다.

Health는 HealthPresenter를 직접 참조하지 않고 이벤트를 통해 변경 사실을 전달합니다.

별도의 View 클래스를 작성하지 않고 Unity에서 제공하는 UI 컴포넌트를 View로 활용할 수 있습니다.

## 동작 원리

```mermaid
sequenceDiagram
    participant V as View
    participant P as Presenter
    participant M as Model

    V->>P: Damage 버튼 클릭
    P->>M: 데미지 처리 요청
    Note over M: 체력 변경 및 범위 검사
    M->>P: HealthChanged 이벤트
    P->>M: 현재 체력 조회
    M-->>P: 체력 데이터 반환
    P->>V: Slider 및 Text 갱신
```

사용자 입력에 따른 데이터 처리는 Model에 위임하고, 변경된 데이터의 표현은 Presenter를 통해 View에 반영합니다.

Presenter가 직접 게임 데이터를 수정하거나 계산하기보다는 Model에서 제공하는 메서드를 활용하도록 구성합니다.

## 적용 예제 — 플레이어 체력 시스템

학습한 구조를 바탕으로 체력 데이터와 UI를 분리하는 설명용 예제를 구성했습니다.

### PlayerHealth — Model

```csharp
using System;
using UnityEngine;

public class PlayerHealth : MonoBehaviour
{
    private const int MinHealth = 0;
    private const int MaxHealth = 100;

    private int currentHealth = MaxHealth;

    public event Action HealthChanged;

    public int MaximumHealth => MaxHealth;

    public int CurrentHealth
    {
        get => currentHealth;

        private set
        {
            int nextHealth = Mathf.Clamp(
                value, MinHealth, MaxHealth);

            if (currentHealth == nextHealth)
                return;

            currentHealth = nextHealth;

            HealthChanged?.Invoke();
        }
    }

    public void TakeDamage(int amount)
    {
        if (amount <= 0)
            return;

        CurrentHealth -= amount;
    }

    public void Heal(int amount)
    {
        if (amount <= 0)
            return;

        CurrentHealth += amount;
    }

    public void Restore()
    {
        CurrentHealth = MaxHealth;
    }
}
```

PlayerHealth는 현재 체력과 최대 체력, 체력 변경에 필요한 규칙을 관리합니다.

체력 데이터는 외부에서 직접 변경할 수 없도록 제한하고, TakeDamage(), Heal(), Restore() 메서드를 통해 변경하도록 구성했습니다.

### 프로퍼티를 활용한 변경 경로 통합

```csharp
private set
{
    int nextHealth = Mathf.Clamp(
        value, MinHealth, MaxHealth);

    if (currentHealth == nextHealth)
        return;

    currentHealth = nextHealth;

    HealthChanged?.Invoke();
}
```

프로퍼티의 setter를 활용하여 체력 범위 제한과 이벤트 발생 로직을 한곳에서 관리합니다.

체력의 실제 값이 변경되지 않았다면 이벤트를 발생시키지 않아 불필요한 UI 갱신을 방지할 수 있습니다.

### HealthPresenter — Presenter

```csharp
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class HealthPresenter : MonoBehaviour
{
    [SerializeField] private PlayerHealth playerHealth;
    [SerializeField] private Slider healthSlider;
    [SerializeField] private TMP_Text healthText;

    private void OnEnable()
    {
        playerHealth.HealthChanged += RefreshView;

        healthSlider.minValue = 0;
        healthSlider.maxValue =
            playerHealth.MaximumHealth;

        RefreshView();
    }

    private void OnDisable()
    {
        playerHealth.HealthChanged -= RefreshView;
    }

    public void Damage(int amount)
    {
        playerHealth.TakeDamage(amount);
    }

    public void Heal(int amount)
    {
        playerHealth.Heal(amount);
    }

    public void Restore()
    {
        playerHealth.Restore();
    }

    private void RefreshView()
    {
        healthSlider.value =
            playerHealth.CurrentHealth;

        healthText.text =
            $"{playerHealth.CurrentHealth} / " +
            $"{playerHealth.MaximumHealth}";
    }
}
```

HealthPresenter는 Model의 이벤트를 구독하고, 변경된 체력 데이터를 UI에 반영합니다.

OnEnable과 OnDisable을 통해 객체의 활성 상태에 따른 이벤트 구독 및 해제를 관리합니다.

재활성화 시에는 비활성화 상태에서 변경된 데이터를 반영할 수 있도록 RefreshView()를 호출합니다.

이 예제는 Inspector에서 필요한 참조가 연결되어 있다는 전제로 구성했습니다.

### View — Unity UI

| UI 컴포넌트 | 역할 |
| --- | --- |
| Slider | 현재 체력 표현 |
| TMP_Text | 체력 수치 표현 |
| Button | 데미지, 회복 및 초기화 요청 |

Button의 OnClick에 Presenter의 메서드를 연결하여 사용자 입력을 처리할 수 있습니다.

## Observer Pattern과의 관계

MVP에서는 Model의 변경 사항을 Presenter에 전달하기 위해 Observer Pattern을 활용할 수 있습니다.

```csharp
public event Action HealthChanged;
```

```csharp
playerHealth.HealthChanged += RefreshView;
```

```csharp
HealthChanged?.Invoke();
```

Model은 변경 사실을 전달하고 Presenter는 해당 이벤트를 구독하여 View를 갱신합니다.

| 패턴 | 주요 목적 |
| --- | --- |
| Observer | 변경 사실 전달 및 응답 분리 |
| MVP | 데이터와 표현의 책임 분리 |

Observer만으로도 단순한 데이터 변경과 UI 갱신을 분리할 수 있습니다.

사용자 입력 처리와 표현 로직이 복잡해지는 경우 Presenter를 활용하여 책임을 추가로 분리할 수 있습니다.

## UI Toolkit을 활용한 구현

강의에서는 uGUI 외에도 ScriptableObject 기반 Model과 UI Toolkit을 활용한 MVP 구현 사례를 살펴봤습니다.

| 구성 | uGUI 예제 | UI Toolkit 예제 |
| --- | --- | --- |
| Model | Health 컴포넌트 | HealthModel 에셋 |
| View | Slider, Text | ProgressBar, Label |
| Presenter | MonoBehaviour | UI Toolkit 요소를 제어하는 객체 |

두 구현은 Model의 데이터 관리와 View의 표현을 Presenter를 통해 연결한다는 설계 원리를 공유합니다.

ScriptableObject를 Model로 활용할 때는 동일한 에셋을 여러 객체에서 참조할 경우 런타임 데이터도 공유될 수 있다는 점을 고려해야 합니다.

## 학습 중 고민한 내용

### 1. 데이터와 시각적 표현의 분리

게임 로직의 판단 기준은 UI가 아닌 실제 게임 데이터가 되어야 합니다.

```csharp
// UI 값을 기준으로 판단
if (healthSlider.value <= 0)
{
    Die();
}
```

체력 바에 보간 애니메이션을 적용하면 실제 체력과 UI에 표시되는 체력이 일시적으로 달라질 수 있습니다.

따라서 실제 체력 데이터를 기준으로 판단하는 것이 적절합니다.

```csharp
// Model의 데이터를 기준으로 판단
if (playerHealth.CurrentHealth <= 0)
{
    Die();
}
```

UI는 게임 데이터를 표현하는 수단이며 데이터의 원본이 아닙니다.

데이터의 원본을 명확하게 유지하는 Single Source of Truth의 개념과 연결하여 학습했습니다.

### 2. 분업 및 협업

데이터와 표현을 분리하면 개발자의 작업 범위를 구분하기 쉬워집니다.

```mermaid
flowchart TD
    A[게임 시스템] --> B[Model]
    A --> C[Presenter]
    A --> D[View]

    B --> E[데이터 및 게임 로직]
    C --> F[입력과 데이터 연결]
    D --> G[UI 및 시각적 표현]
```

데이터 담당자는 UI의 세부적인 디자인을 알 필요가 없으며, UI 담당자는 데이터의 내부 계산 방식을 직접 관리할 필요가 없습니다.

사전에 정의한 데이터 규약과 인터페이스를 기준으로 독립적인 작업을 진행할 수 있습니다.

다만 같은 씬이나 프리팹을 동시에 수정한다면 충돌이 발생할 수 있으므로, 코드 설계뿐만 아니라 작업 범위 및 리소스 관리 방식도 함께 고려해야 합니다.

### 3. 테스트 용이성

Model과 View를 분리하면 UI 환경을 직접 구성하지 않고도 데이터의 동작을 검증할 수 있습니다.

체력 시스템에서는 다음과 같은 기능을 검증할 수 있습니다.

- 데미지에 따른 체력 감소
- 회복에 따른 체력 증가
- 최소 및 최대 체력 제한
- 데이터 변경 이벤트 발생
- 초기화 및 복원

MonoBehaviour 기반 Model은 Unity 환경에 대한 의존성이 존재합니다.

Unity와 독립적인 테스트가 필요하다면 Model을 일반 C# 클래스로 구성하는 방법을 고려할 수 있습니다.

### 일반 C# Model 예제

```csharp
using System;

public class HealthModel
{
    public int MaxHealth { get; }

    public int CurrentHealth { get; private set; }

    public HealthModel(int maxHealth)
    {
        if (maxHealth <= 0)
            throw new ArgumentOutOfRangeException(
                nameof(maxHealth));

        MaxHealth = maxHealth;
        CurrentHealth = MaxHealth;
    }

    public void TakeDamage(int damage)
    {
        if (damage <= 0)
            return;

        CurrentHealth = Math.Max(
            0, CurrentHealth - damage);
    }
}
```

UnityEngine을 참조하지 않는 일반 C# 클래스로 구성하면 엔진과 독립적인 데이터 테스트가 가능합니다.

다만 위 예제는 데이터 처리의 독립성을 설명하기 위한 간단한 구조로, 실제 UI와 연결할 때는 이벤트 및 상태 변경 규칙을 추가할 수 있습니다.

### 4. 게임 개발에서의 테스트 한계

게임 개발에서는 모든 기능을 자동화된 테스트로 검증하기 어렵습니다.

| 테스트 대상 | 자동화 적합성 |
| --- | --- |
| 체력 및 데미지 계산 | 높음 |
| 인벤토리 데이터 처리 | 높음 |
| 던전 생성 규칙 | 높음 |
| 상태 전환 조건 | 높음 |
| 애니메이션의 자연스러움 | 제한적 |
| 조작감 | 제한적 |
| 시각적 연출의 완성도 | 제한적 |
| 게임의 재미 | 플레이 테스트 필요 |

게임의 재미와 조작감, 연출의 완성도와 같은 요소는 실제 플레이를 통한 검증이 필요합니다.

자동화된 테스트를 작성하고 유지하는 데에도 비용이 발생하므로 기능의 특성과 테스트의 필요성을 기준으로 판단해야 합니다.

테스트가 가능한 구조를 만드는 것과 모든 기능을 테스트하는 것은 서로 다른 문제라고 판단했습니다.

### 5. Presenter의 책임 집중

Model과 View를 분리하더라도 모든 기능을 Presenter에 집중시키면 새로운 책임 집중 문제가 발생할 수 있습니다.

```text
HealthPresenter
 ├─ 체력 관리
 ├─ 데미지 계산
 ├─ 방어력 계산
 ├─ 사망 처리
 ├─ 아이템 효과 처리
 └─ UI 갱신
```

Presenter는 데이터와 표현 사이의 연결을 중심으로 책임을 유지해야 합니다.

게임의 핵심 계산과 규칙은 Model 또는 해당 기능을 담당하는 별도의 객체에서 관리하는 것이 적절합니다.

이러한 책임 집중 문제는 Fat Presenter 또는 God Presenter라고도 표현할 수 있습니다.

책임 분리를 위해 도입한 패턴이 새로운 책임 집중 문제를 발생시키지 않도록 주의해야 합니다.

## SOLID 및 설계 원칙

| 원칙 | 적용 내용 |
| --- | --- |
| SRP | 데이터, 표현, 연결 책임 분리 |
| OCP | 공통 규약을 유지하며 표현 방식 확장 |
| DIP | 필요에 따라 Model과 View를 추상 타입으로 분리 |
| SoC | 서로 다른 관심사 분리 |
| KISS | 필요한 수준의 구조만 적용 |
| YAGNI | 사용하지 않을 추상화의 사전 구현 방지 |

MVP를 적용한다고 모든 SOLID 원칙이 자동으로 충족되는 것은 아닙니다.

Presenter가 구체적인 UI 컴포넌트에 직접 의존한다면 View 교체 시 Presenter의 수정이 필요할 수 있습니다.

필요에 따라 View를 인터페이스로 분리하여 구체적인 표현 구현에 대한 의존성을 줄일 수 있습니다.

## 확장 및 개선 방향

### 인터페이스 기반 View

UI의 구현 방식이 자주 변경되거나 Presenter의 독립적인 테스트가 필요한 경우 View를 인터페이스로 분리할 수 있습니다.

```csharp
public interface IHealthView
{
    void DisplayHealth(int current, int max);
}
```

```csharp
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class HealthView : MonoBehaviour, IHealthView
{
    [SerializeField] private Slider slider;
    [SerializeField] private TMP_Text label;

    public void DisplayHealth(int current, int max)
    {
        slider.maxValue = max;
        slider.value = current;

        label.text = $"{current} / {max}";
    }
}
```

Presenter는 구체적인 Slider와 TMP_Text를 직접 제어하는 대신 IHealthView의 메서드를 호출할 수 있습니다.

```mermaid
flowchart LR
    P[Presenter] --> I[IHealthView]
    V[HealthView] -. 구현 .-> I
    V --> U[Unity UI Components]
```

View의 교체나 테스트용 구현체를 활용하기 쉬워지지만 인터페이스와 연결 코드가 추가됩니다.

모든 UI에 인터페이스를 도입하기보다는 실제 교체 가능성과 테스트 요구사항을 고려해야 합니다.

## 장점과 한계

| 장점 | 한계 |
| --- | --- |
| 데이터와 표현의 분리 | 클래스 및 연결 코드 증가 |
| 클래스별 책임 명확화 | 초기 설계 비용 |
| UI 변경에 따른 수정 범위 감소 | Presenter의 책임 집중 가능성 |
| 분업 및 유지보수 편의성 | 이벤트 구독 및 해제 관리 |
| 데이터 중심의 테스트 용이성 | 시각적 결과에 대한 테스트 한계 |

MVP는 데이터 중심의 UI 시스템에서 유용하지만 모든 게임 오브젝트를 Model, View, Presenter로 구분해야 하는 것은 아닙니다.

## 오버엔지니어링에 대한 고민

단순한 UI 갱신 기능에 여러 클래스와 인터페이스를 도입하면 오히려 유지보수 비용이 증가할 수 있습니다.

| 요구사항 | 설계 방향 |
| --- | --- |
| 단순한 UI 제어 | 직접 호출 |
| 데이터 변경에 따른 UI 갱신 | Observer |
| 복잡한 데이터와 UI 연결 | MVP |
| View 교체 및 독립적인 테스트 | 인터페이스 기반 MVP |

위 구조들은 반드시 순차적으로 적용해야 하는 발전 단계가 아닙니다.

기능의 복잡성, 팀의 작업 방식, 변경 가능성, 테스트의 필요성에 따라 적절한 구조를 선택해야 합니다.

책임 분리를 통해 얻는 이점이 추가되는 클래스 및 의존성 관리 비용보다 큰지를 판단하는 것이 중요합니다.

## 개인 프로젝트 적용 방향

이전에 제작한 2D 로그라이크 프로젝트에서는 DungeonData를 통해 던전의 방 좌표와 연결 정보를 관리하고, 미니맵에서 해당 정보를 시각적으로 표현했습니다.

당시 구조를 반드시 MVP라고 할 수는 없지만, 데이터와 표현을 분리한다는 동일한 설계 원리를 발견할 수 있었습니다.

향후 제작할 2D 모바일 게임에서는 다음과 같은 시스템에 MVP를 활용하는 방안을 고려했습니다.

| 시스템 | Model | View | Presenter |
| --- | --- | --- | --- |
| 체력 UI | 체력 데이터 | 체력 바 | HealthPresenter |
| 인벤토리 | 아이템 데이터 | 아이템 슬롯 | InventoryPresenter |
| 캐릭터 정보 | 능력치 | 능력치 UI | CharacterPresenter |
| 스킬 시스템 | 스킬 상태 | 스킬 슬롯 | SkillPresenter |
| 전투 결과 | 전투 기록 | 결과 화면 | ResultPresenter |

전투 데이터와 UI의 표현을 독립적으로 관리하고, 기능의 규모에 따라 필요한 수준의 책임 분리를 적용할 계획입니다.

## 학습 정리

MVP 패턴을 통해 데이터와 시각적으로 표현되는 부분을 분리하는 구조를 학습했습니다.

Observer Pattern과 연계하여 Model의 변경 사항을 Presenter에 전달하고, 변경된 데이터를 View에 반영하는 방식을 정리했습니다.

책임 분리는 유지보수뿐만 아니라 팀 프로젝트의 분업과 데이터 중심의 테스트에도 도움이 됩니다.

다만 클래스의 증가, Presenter의 책임 집중, 게임 개발에서의 테스트 한계 등을 함께 고려해야 합니다.

좋은 설계는 클래스를 최대한 많이 분리하는 것이 아니라 서로 다른 책임을 필요한 만큼 분리하는 것이라고 판단했습니다.

앞으로 실제 프로젝트에서는 기능의 요구사항과 변경 가능성을 기준으로 적절한 구조를 선택할 계획입니다.

## 참고 자료

- [Unity — Game Programming Patterns Demo](https://github.com/Unity-Technologies/game-programming-patterns-demo)
- [Unity — Level up your code with game programming patterns](https://resources.unity.com/games/level-up-your-code-with-game-programming-patterns)
