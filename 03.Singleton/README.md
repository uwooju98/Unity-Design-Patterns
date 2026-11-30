# 03. Singleton Pattern

하나의 인스턴스를 유지하고 필요한 위치에서 접근할 수 있도록 하는 생성 패턴입니다. Unity에서는 씬 전환과 관리자 객체의 생명주기를 설계할 때 자주 고려됩니다.

## 기본 동작

1. Awake에서 기존 인스턴스가 있는지 확인합니다.
2. 없다면 현재 컴포넌트를 등록합니다.
3. 다른 인스턴스가 이미 있다면 중복 객체를 제거합니다.

static 필드는 모든 인스턴스에서 공유되는 참조일 뿐, 그 자체가 중복 생성까지 막아 주는 것은 아닙니다.

## 구현 단계

| 방식 | 특징 |
| --- | --- |
| Simple Singleton | 씬에 배치된 객체에서 단일 인스턴스를 등록 |
| Persistent Singleton | DontDestroyOnLoad로 씬 전환 후 유지 |
| Lazy Singleton | Instance 요청 시 기존 객체를 찾거나 필요한 객체 생성 |
| Generic Singleton | 여러 타입에서 공통 등록 및 중복 처리 로직 재사용 |

제네릭 타입의 정적 필드는 닫힌 타입별로 별도의 상태를 가집니다. 예를 들어 `Singleton<AudioManager>`와 `Singleton<GameSession>`은 서로 다른 인스턴스 참조를 관리합니다.

지연 생성 방식은 빈 GameObject에 컴포넌트를 추가할 수 있지만, Inspector에서 설정해야 하는 참조나 데이터가 자동으로 준비되지는 않습니다. 씬에 존재하는 인스턴스와 런타임에 생성되는 인스턴스의 초기화 및 유지 정책도 일치해야 합니다.

## 씬 전환과 객체 생명주기

싱글톤과 DontDestroyOnLoad는 서로 다른 개념입니다. 싱글톤이라고 해서 씬 전환 후 반드시 유지되는 것은 아니며, 씬 전환 후 유지되는 객체라고 반드시 싱글톤일 필요도 없습니다.

| 시스템 후보 | 관리 방향 |
| --- | --- |
| AudioManager | 씬 간 오디오 유지가 필요한 경우 유지 |
| GameSession | 선택한 스테이지 및 편성 데이터 유지 |
| SaveManager | 영구 저장과 세션 데이터 분리 |
| BattleController | 전투 씬에서 생성 및 정리 |
| BattleObjectPool | 전투 씬의 생명주기에 맞춰 관리 |
| BattleUI | 해당 씬에서 초기화 |

## 적용 예제 — 세션 데이터 유지

씬에서 명시적으로 배치한 세션 객체에 편성 정보를 보관하는 설계 예제입니다. 임의의 자동 생성이나 제네릭 기반 클래스를 도입하지 않고 필요한 기능만 구현합니다.

```csharp
using UnityEngine;

public sealed class GameSession : MonoBehaviour
{
    public static GameSession Instance { get; private set; }

    private int[] partyIds = System.Array.Empty<int>();

    private void Awake()
    {
        if (Instance != null && Instance != this)
        {
            Destroy(gameObject);
            return;
        }

        Instance = this;
        DontDestroyOnLoad(gameObject);
    }

    public void SetParty(int[] ids)
    {
        partyIds = (int[])ids.Clone();
    }

    public int[] GetParty()
    {
        return (int[])partyIds.Clone();
    }

    public void ClearParty()
    {
        partyIds = System.Array.Empty<int>();
    }

    private void OnDestroy()
    {
        if (Instance == this)
            Instance = null;
    }

    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
    private static void ResetStatic()
    {
        Instance = null;
    }
}
```

GameSession은 루트 GameObject에 배치하고 사용하는 코드보다 먼저 초기화되도록 구성합니다. 씬 전환 시 사라질 UI나 캐릭터 객체 대신 필요한 데이터만 보관하는 것이 목적입니다.

## Domain Reload

정적 필드는 씬이 아니라 스크립트 실행 환경에 속합니다. Unity 에디터에서 Domain Reload를 비활성화하면 Play Mode를 다시 실행해도 정적 값과 이벤트 상태가 남을 수 있습니다.

- 점수 및 카운터가 이전 실행의 값으로 유지될 수 있습니다.
- 정적 이벤트의 구독이 중복될 수 있습니다.
- 종료 여부를 나타내는 정적 플래그가 초기화되지 않을 수 있습니다.
- UnityEngine.Object의 null 비교는 파괴된 객체도 처리하지만 일반 C# 정적 상태까지 초기화하지는 않습니다.

`RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)`를 사용하여 Play Mode 시작 시 정적 상태를 명시적으로 초기화할 수 있습니다. 해당 콜백은 구체적인 비제네릭 클래스의 정적 메서드에 두는 방식으로 구성합니다.

Domain Reload와 Scene Reload를 모두 끈 환경에서는 남아 있는 씬 객체의 재등록 및 초기화 시점도 함께 확인해야 합니다.

## 장점과 한계

| 장점 | 한계 |
| --- | --- |
| 단일 관리자에 접근하기 쉬움 | 전역 접근으로 의존성이 숨겨질 수 있음 |
| 인스턴스 참조 재사용 | 테스트 간 상태 격리 어려움 |
| 씬 간 데이터 관리에 활용 가능 | 초기화 순서 및 상태 정리 필요 |

객체 하나만 유지해야 하는지, 전역 접근이 필요한지, 실제로 씬 전환 후에도 살아 있어야 하는지를 각각 판단합니다. 명시적인 참조 전달이나 DI가 더 적절한 경우도 있습니다.

## 개인 프로젝트 적용 방향

```mermaid
flowchart TD
    A[로비] --> B[편성 및 스테이지 선택]
    B --> C[GameSession 데이터 보관]
    C --> D[전투 씬 로드]
    D --> E[Factory로 전투 유닛 생성]
    E --> F[Object Pool로 투사체 및 이펙트 재사용]
    F --> G[전투 종료]
    G --> H[결과 및 보상 처리]
    H --> A
```

로비에서 사용한 캐릭터 오브젝트를 그대로 유지하는 대신 편성 ID만 저장하고 전투 씬에서 필요한 객체를 생성하는 방향을 고려했습니다. 로비 화면이나 전투 UI처럼 씬에 종속되는 객체는 새로 초기화합니다.

## 학습 정리

싱글톤을 적용하기 전에 무엇을 유지하고 무엇을 초기화할지 결정합니다. 전역 관리가 편리하다는 이유만으로 모든 시스템을 싱글톤으로 구성하지 않습니다.
