# 00. SOLID

객체지향 설계에서 변경에 유연하고 유지보수하기 쉬운 코드를 작성하기 위한 다섯 가지 원칙입니다. 모든 원칙을 처음부터 적용하기보다 실제 변경 요구와 클래스의 책임을 기준으로 판단합니다.

## OCP — 개방-폐쇄 원칙

확장에는 열려 있고 수정에는 닫혀 있어야 합니다.

예를 들어 피해 유형별 계산을 하나의 클래스에서 조건문으로 처리하면 새로운 피해 유형을 추가할 때마다 기존 계산 코드를 변경해야 합니다. 공통 규약을 두고 각 계산 방식이 자신의 책임을 가지도록 분리하면 호출부를 유지하면서 새로운 유형을 추가할 수 있습니다.

```csharp
public interface IDamageRule
{
    int Calculate(int baseDamage);
}

public class NormalDamage : IDamageRule
{
    public int Calculate(int baseDamage) => baseDamage;
}

public class CriticalDamage : IDamageRule
{
    public int Calculate(int baseDamage) => baseDamage * 2;
}

public class DamageCalculator
{
    public int Calculate(IDamageRule rule, int baseDamage)
        => rule.Calculate(baseDamage);
}
```

새로운 계산 규칙을 추가해도 `DamageCalculator` 자체를 수정할 필요가 없습니다. 다만 구체적인 규칙을 선택하는 위치는 여전히 필요합니다.

## LSP — 리스코프 치환 원칙

상위 타입을 사용하는 코드에서 하위 타입으로 교체하더라도 기존 계약이 깨지지 않아야 합니다.

모든 유닛이 이동할 수 있다고 가정한 상위 클래스를 만들면, 이동하지 못하는 고정형 오브젝트는 지원하지 않는 메서드를 강제로 구현하게 됩니다. 이동 가능한 객체만 이동 규약을 만족하도록 설계하는 것이 적절합니다.

핵심은 단순히 상속이 가능하다는 사실이 아니라 호출자가 기대하는 동작과 조건을 유지하는 것입니다.

## ISP — 인터페이스 분리 원칙

클래스는 사용하지 않는 기능에 의존하도록 강제되어서는 안 됩니다.

```csharp
public interface IDamageable
{
    void TakeDamage(int amount);
}

public interface IMovable
{
    void Move();
}

public interface IInteractable
{
    void Interact();
}
```

전투 캐릭터는 피해 처리와 이동 기능을 구현하고, 상호작용 오브젝트는 실제 필요한 인터페이스만 구현할 수 있습니다.

LSP가 타입을 치환했을 때의 동작 계약에 집중한다면, ISP는 클라이언트가 필요로 하는 기능 단위로 인터페이스를 분리하는 데 집중합니다.

## DIP — 의존성 역전 원칙

상위 수준의 정책과 하위 수준의 구현이 구체 클래스에 직접 의존하지 않고 추상화에 의존하도록 설계합니다.

```csharp
public interface IRewardReceiver
{
    void Receive(int amount);
}

public class StageReward
{
    private readonly IRewardReceiver receiver;

    public StageReward(IRewardReceiver receiver)
    {
        this.receiver = receiver;
    }

    public void Grant(int amount)
    {
        receiver.Receive(amount);
    }
}
```

스테이지 보상 로직은 실제 보상을 저장하는 클래스의 구현을 알 필요가 없습니다.

DIP는 의존 방향에 관한 원칙이며, DI(Dependency Injection)는 외부에서 의존 객체를 전달하는 구현 방식입니다. Unity 기본 Inspector에서는 인터페이스 필드가 일반적인 컴포넌트 참조처럼 직렬화되지 않으므로 초기화 및 참조 연결 방식을 고려해야 합니다.

## SRP — 단일 책임 원칙

클래스는 변경되는 이유가 하나여야 합니다.

플레이어의 입력 처리, 이동, 사운드를 한 클래스에 모두 작성하면 각각의 요구사항이 변경될 때 동일한 클래스가 영향을 받습니다.

| 클래스 | 책임 |
| --- | --- |
| PlayerInput | 입력 수집 |
| PlayerMovement | 이동 및 물리 처리 |
| PlayerAudio | 사운드 재생 |
| Player | 필요한 기능 연결 및 흐름 조정 |

단일 책임은 메서드를 하나만 가진다는 의미가 아닙니다. 함께 변경되는 기능은 같은 책임에 포함할 수 있습니다.

Unity에서 `RequireComponent`는 필요한 컴포넌트의 존재를 보장하는 데 도움을 주지만 필드에 참조를 자동 할당하지는 않습니다. 컴포넌트 간 초기화 시점과 호출 순서도 고려해야 합니다.

## 상속과 합성

| 관계 | 의미 | 적용 기준 |
| --- | --- | --- |
| IS-A | 상속 관계 | 공통된 타입과 동작 계약이 있는 경우 |
| HAS-A | 합성 관계 | 기능을 조합하거나 교체할 필요가 있는 경우 |
| CAN-DO | 인터페이스 | 객체가 수행할 수 있는 능력을 표현할 경우 |

상속으로 공통 구조를 정의하고, 인터페이스와 합성으로 변경 가능한 기능을 분리할 수 있습니다. 다만 구현이 하나뿐인 기능까지 무조건 추상화하지 않습니다.

## 게임 개발 적용

- 캐릭터의 입력, 이동, 공격 및 UI 책임을 구분합니다.
- 신규 캐릭터나 공격 유형 추가 시 기존 시스템의 수정 범위를 줄입니다.
- 서로 다른 능력을 가진 게임 오브젝트에 필요한 계약만 부여합니다.
- 실제로 변경되는 지점을 기준으로 추상화를 도입하는 방향을 정리했습니다.

## 학습 정리

SOLID는 클래스 수를 늘리기 위한 규칙이 아닙니다. 요구사항이 변경되었을 때 수정 범위를 줄이고 객체의 역할을 명확히 하기 위한 설계 기준입니다.
