# 01. Factory Pattern

객체를 사용하는 코드와 객체를 생성하고 초기화하는 코드를 분리하는 생성 패턴입니다.

## 사용 목적

게임에서 새로운 캐릭터나 아이템을 추가할 때 호출부가 구체 프리팹 선택, Instantiate, 초기화까지 모두 담당하면 생성 규칙이 여러 위치에 흩어질 수 있습니다.

팩토리는 객체 생성 책임을 별도의 클래스로 이동시켜 호출부가 공통 규약을 통해 생성 결과를 사용하도록 합니다.

## Factory Method

| 구성 | 역할 |
| --- | --- |
| Product | 생성된 객체의 공통 규약 |
| Concrete Product | 실제 생성되는 객체 |
| Factory | 생성 메서드의 공통 규약 |
| Concrete Factory | 구체적인 생성 및 초기화 담당 |
| Client | 팩토리에 생성을 요청하고 결과 사용 |

팩토리 메서드는 하위 클래스에서 구체적인 생성 방식을 결정할 수 있도록 하는 패턴입니다. 단순히 조건문으로 객체를 생성하는 모든 팩토리가 GoF의 Factory Method에 해당하는 것은 아닙니다.

## 동작 과정

```mermaid
flowchart LR
    A[Client] --> B[Factory]
    B --> C[Concrete Factory]
    C --> D[Prefab Instantiate]
    D --> E[초기화]
    E --> F[Product 반환]
```

## 적용 예제 — 전투 유닛 생성

공통 생성 규약을 가진 팩토리에서 전투 유닛의 프리팹을 생성하고 팀 정보를 초기화하는 예제입니다.

```csharp
using UnityEngine;

public class BattleUnit : MonoBehaviour
{
    public int TeamId { get; private set; }

    public void Initialize(int teamId)
    {
        TeamId = teamId;
    }
}

public abstract class UnitFactory : MonoBehaviour
{
    public abstract BattleUnit Create(Vector3 position, int teamId);
}

public class AllyFactory : UnitFactory
{
    [SerializeField] private BattleUnit prefab;

    public override BattleUnit Create(Vector3 position, int teamId)
    {
        BattleUnit unit = Instantiate(prefab, position, Quaternion.identity);
        unit.Initialize(teamId);
        return unit;
    }
}
```

호출부는 구체 팩토리가 어떤 프리팹을 사용하는지 몰라도 생성 요청을 할 수 있습니다. Unity에서 사용하는 각 MonoBehaviour는 클래스 이름과 일치하는 파일로 분리합니다.

## 학습 중 확인한 내용

- 팩토리가 배열에 등록되어 있고 호출부가 그중 하나를 선택한다면 한 번의 요청으로 선택된 팩토리만 동작합니다.
- 새로운 제품과 팩토리를 추가해도 기존 호출부의 생성 로직을 수정하지 않을 수 있습니다. 단, 새 팩토리를 등록하는 설정은 필요합니다.
- 한 객체에 색상, 사운드, 이펙트를 모두 적용하려는 요구는 여러 팩토리 중 하나를 선택하는 것과 다릅니다. 독립적인 기능 조합이 필요하면 합성을 고려합니다.
- 생성되는 프리팹이 3D Mesh라면 SpriteRenderer가 아니라 MeshRenderer 등 실제 컴포넌트 구조에 맞춰 초기화해야 합니다.

## 장점과 한계

| 장점 | 한계 |
| --- | --- |
| 생성과 사용의 책임 분리 | 생성 유형별 클래스 증가 |
| 생성 초기화 로직 관리 | 단순한 프리팹 생성에는 구조가 과해질 수 있음 |
| OCP 및 DIP를 적용하기 쉬움 | 팩토리 선택 및 등록 책임은 별도로 필요 |

## 개인 프로젝트 적용 방향

편성 화면에서 선택한 캐릭터 데이터를 기반으로 전투 씬에서 유닛을 생성하는 시스템에 활용할 수 있는 방안을 고려했습니다. 생성 대상과 초기화 방식이 실제로 다양해지는 시점에 적용하고, 프리팹 하나를 생성하는 기능에는 일반 Instantiate로 충분한지 먼저 판단합니다.

## 학습 정리

팩토리 패턴의 핵심은 Instantiate를 감싸는 것 자체가 아니라 객체의 생성 및 초기화 책임을 사용하는 코드에서 분리하는 것입니다.
