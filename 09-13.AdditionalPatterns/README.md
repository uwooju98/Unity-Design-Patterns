# 09–13. Additional Design Patterns

게임 개발에서 발생하는 메모리 사용량, 연산 비용, 객체 간 통신, 의존성 관리, 시스템 복잡성에 관한 다섯 가지 디자인 패턴을 학습했습니다.

이번 학습에서는 세부적인 구현보다 각 패턴이 해결하는 문제와 실제 개발에서의 적용 기준을 중심으로 정리했습니다.

## 09. Flyweight Pattern

### 핵심 개념

여러 객체에서 중복되는 데이터를 공유하여 메모리 사용량을 줄이는 구조 패턴입니다.

| 구성 요소 | 역할 |
| --- | --- |
| Intrinsic State | 여러 객체에서 공유 가능한 내재 상태 |
| Extrinsic State | 각 객체에서 독립적으로 관리하는 외재 상태 |

```mermaid
flowchart TD
    A[공유 데이터 - ScriptableObject]
    B[Monster A] --> A
    C[Monster B] --> A
    D[Monster C] --> A
    B --> E[개별 체력]
    C --> F[개별 체력]
    D --> G[개별 체력]
```

Unity에서는 ScriptableObject를 활용하여 공통 설정과 개별 런타임 상태를 분리할 수 있습니다.

### 적용 및 판단 기준

- 동일한 데이터를 사용하는 객체가 다수 존재하는 경우
- 몬스터, 아이템, 스킬, 타일 등의 공통 설정 관리
- 공유 데이터가 의도하지 않게 변경되지 않도록 주의
- 실제로 중복되는 데이터의 크기와 객체 수를 고려

Object Pool이 객체 자체를 재사용하는 방식이라면, Flyweight는 여러 객체에서 데이터를 공유하는 방식입니다.

**핵심: 공통 데이터를 공유하여 공간적 비용을 줄입니다.**

---

## 10. Dirty Flag Pattern

### 핵심 개념

데이터의 변경 여부를 기록하고 필요한 시점에만 연산을 수행하여 불필요한 반복 연산을 줄이는 패턴입니다.

| 구성 요소 | 역할 |
| --- | --- |
| IsDirty | 갱신 필요 여부 |
| MarkDirty | 데이터 변경 표시 |
| Clean | 갱신 완료 표시 |
| Cache | 이전 계산 결과 저장 |

```csharp
if (isDirty)
{
    Recalculate();
    isDirty = false;
}

return cachedResult;
```

데이터가 변경되지 않았다면 이전 계산 결과를 재사용합니다.

변경 즉시 갱신하거나 실제 결과가 필요한 시점까지 연산을 지연할 수 있습니다.

### 적용 및 판단 기준

- 캐릭터의 최종 능력치 계산
- 인벤토리 및 UI 갱신
- 씬 스트리밍 및 로딩 상태 관리
- 동일한 계산 결과를 반복적으로 사용하는 경우

변경 빈도보다 조회 빈도가 높고 계산 비용이 클수록 적용 가치가 높아집니다.

반면 변경 여부를 관리하는 비용이 실제 연산 비용보다 크다면 불필요한 구조가 될 수 있습니다.

모든 변경 경로에서 Dirty Flag를 설정하고, 갱신이 정상적으로 완료된 후 해제해야 합니다.

**핵심: 변경 여부를 기준으로 연산 시점을 관리하여 반복 연산 비용을 줄입니다.**

---

## 11. Event Bus Pattern

### 핵심 개념

Observer Pattern을 중앙 이벤트 채널로 일반화하여 발행자와 구독자 사이의 직접 참조를 제거하는 패턴입니다.

| 구성 요소 | 역할 |
| --- | --- |
| Event | 발생한 사건 및 관련 데이터 |
| Publisher | 이벤트 발행 |
| EventBus | 구독자 관리 및 이벤트 전달 |
| Subscriber | 이벤트 구독 및 처리 |

```mermaid
flowchart LR
    A[Publisher] -->|Publish| B[EventBus]
    B --> C[UI]
    B --> D[Achievement]
    B --> E[Statistics]
```

제네릭 클래스의 정적 필드가 타입마다 독립적으로 존재하는 특성을 활용하여 이벤트 타입별 채널을 구성할 수 있습니다.

```csharp
public static class EventBus<T>
{
    private static event Action<T> OnEvent;

    public static void Subscribe(Action<T> handler)
        => OnEvent += handler;

    public static void Unsubscribe(Action<T> handler)
        => OnEvent -= handler;

    public static void Publish(T data)
        => OnEvent?.Invoke(data);
}
```

### 적용 및 판단 기준

- 몬스터 사망 및 업적 진행
- 스테이지 클리어 알림
- 여러 시스템에 전달해야 하는 핵심 사건
- 발행자가 동적으로 생성되고 제거되는 경우

특정 객체의 상태 변화는 Observer만으로도 충분히 처리할 수 있습니다.

Event Bus를 남용하면 직접 참조는 감소하지만 실행 흐름을 추적하기 어려운 전역 이벤트 스파게티가 발생할 수 있습니다.

또한 정적 이벤트의 구독 해제 및 초기화 시점을 관리해야 합니다.

**핵심: 객체 간 직접 연결을 중앙 이벤트 채널을 통한 통신으로 변경합니다.**

---

## 12. Service Locator Pattern

### 핵심 개념

필요한 서비스 객체를 중앙 레지스트리에 등록하고, 타입을 기준으로 조회하여 사용하는 패턴입니다.

| 구성 요소 | 역할 |
| --- | --- |
| Service Interface | 서비스 기능의 공통 계약 |
| Concrete Service | 실제 기능 구현 |
| Service Locator | 서비스 등록 및 조회 |
| Bootstrapper | 초기 서비스 구성 및 등록 |
| Client | 필요한 서비스 조회 및 사용 |

```mermaid
flowchart TD
    A[Bootstrapper] -->|Register| B[ServiceLocator]
    C[Client] -->|Get| B
    B --> D[IAudioService]
    E[AudioService] -->|구현| D
    F[SilentAudioService] -->|구현| D
```

Dictionary<Type, object>를 활용하여 타입별 서비스 참조를 관리할 수 있습니다.

```csharp
ServiceLocator.Register<IAudioService>(audioService);

ServiceLocator.Get<IAudioService>()
    .PlaySoundEffect(clip);
```

### 적용 및 판단 기준

- 오디오, 저장, 설정 등의 공통 서비스
- 플랫폼에 따른 서비스 구현체 교체
- 서버 개발 이전의 가상 서비스
- 테스트용 구현체 등록

Singleton의 전역 접근점을 하나로 통합하고 인터페이스 기반 조회를 통해 구현체 교체를 쉽게 만들 수 있습니다.

다만 숨겨진 의존성과 전역 접근 문제는 여전히 존재합니다.

서비스 등록은 Bootstrap에서 관리하고, 조회 실패 시 명확한 예외를 발생시키는 방식을 학습했습니다.

서비스의 생성과 생명주기 관리까지 자동으로 해결되는 것은 아닙니다.

**핵심: 필요한 서비스의 접근 경로를 통합하고 구현체 교체를 용이하게 만듭니다.**

---

## 13. Facade Pattern

### 핵심 개념

복잡한 서브시스템을 감싸고 외부에 사용하기 쉬운 고수준 메서드를 제공하는 구조 패턴입니다.

| 구성 요소 | 역할 |
| --- | --- |
| Client | 고수준 기능 요청 |
| Facade | 서브시스템 호출 및 조율 |
| Subsystem | 실제 세부 기능 수행 |

```mermaid
flowchart LR
    A[Client] --> B[PlayerFacade]
    B --> C[PlayerMovement]
    B --> D[PlayerHealth]
    B --> E[PlayerEffects]
```

```csharp
public void Respawn(Vector3 spawnPoint)
{
    movement.Teleport(spawnPoint);
    health.ResetHealth();
    health.SetInvincible(2f);
    effects.PlayRespawnEffects();
}
```

호출자는 내부 시스템의 구성과 실행 순서를 알 필요 없이 하나의 메서드를 호출합니다.

```csharp
player.Respawn(spawnPoint);
```

### 적용 및 판단 기준

- 캐릭터의 공격, 사망, 리스폰
- 데이터 저장 및 불러오기
- 씬 전환 및 로딩 연출
- 외부 SDK 사용 방식 단순화

동일한 호출 시퀀스가 여러 곳에서 반복되는 경우, 기능을 조합하는 지식을 한곳에서 관리할 수 있습니다.

다만 Facade가 실제 세부 로직까지 직접 구현하면 God Object 문제가 발생할 수 있습니다.

기존 Controller가 이미 해당 역할을 수행하고 있다면 별도의 Facade 클래스를 추가할 필요는 없습니다.

**핵심: 내부 복잡성을 제거하는 것이 아니라 외부의 사용 방법을 단순화합니다.**

---

## 패턴 비교

| 패턴 | 해결하는 문제 | 핵심 방법 |
| --- | --- | --- |
| Flyweight | 메모리 사용량 | 데이터 공유 |
| Dirty Flag | 불필요한 연산 | 변경 여부 추적 |
| Event Bus | 객체 간 직접 참조 | 중앙 이벤트 채널 |
| Service Locator | 서비스 접근 및 구현체 의존성 | 중앙 레지스트리 |
| Facade | 복잡한 시스템 사용 방법 | 고수준 기능 제공 |

### 기존 패턴과의 관계

| 비교 대상 | 구분 기준 |
| --- | --- |
| Object Pool / Flyweight | 객체 재사용 / 데이터 공유 |
| Observer / Dirty Flag | 변경 사실 전달 / 갱신 필요 여부 관리 |
| Observer / Event Bus | 객체 중심 구독 / 채널 중심 구독 |
| Singleton / Service Locator | 단일 인스턴스 관리 / 서비스 조회 |
| Service Locator / DI | 직접 조회(Pull) / 외부 주입(Push) |
| Event Bus / Facade | 사건 전달 / 기능 호출 및 조율 |
| Facade / Adapter / Decorator | 단순화 / 호환 / 기능 확장 |

각 패턴은 서로 다른 문제를 해결하며, 하나의 시스템에서 함께 활용할 수도 있습니다.

---

## 실제 게임 개발 적용 방향

| 시스템 | 고려할 패턴 |
| --- | --- |
| 몬스터 및 스킬 공통 데이터 | Flyweight |
| 캐릭터 최종 능력치 계산 | Dirty Flag |
| 스테이지 클리어 및 업적 | Event Bus |
| 오디오 및 저장 서비스 | Service Locator |
| 씬 전환 및 전투 초기화 | Facade |

패턴을 적용하기 전에 실제로 해결해야 할 문제가 존재하는지 확인하고, 기존 구조로 충분히 처리할 수 있다면 불필요한 추상화를 추가하지 않을 계획입니다.

## 학습 정리

이번 학습에서는 최적화와 시스템 복잡성 관리에 활용할 수 있는 다섯 가지 패턴의 개념과 구현 원리를 학습했습니다.

Flyweight와 Dirty Flag는 메모리 및 연산 비용을 관리하는 데 목적이 있으며, Event Bus와 Service Locator는 객체 사이의 통신 및 의존성 관리에 활용할 수 있습니다.

Facade는 여러 시스템을 사용하는 방법을 단순화하고, 기능을 조합하는 책임을 명확하게 관리하는 데 활용할 수 있습니다.

디자인 패턴은 서로 다른 문제를 해결하기 위한 설계 수단입니다.

패턴의 적용 자체를 목적으로 삼기보다 현재 요구사항과 추가되는 복잡성, 유지보수 비용을 종합적으로 고려하는 것이 중요하다고 판단했습니다.

## 참고 자료

- Unity — Game Programming Patterns Demo
- Unity — Level up your code with game programming patterns
