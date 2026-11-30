# 02. Object Pool Pattern

반복적으로 생성하고 제거하는 객체를 미리 준비하거나 필요에 따라 생성한 뒤, 사용이 끝나면 반환하여 재사용하는 방식입니다.

## 사용 목적

투사체, 몬스터, 피격 이펙트처럼 자주 생성되는 객체를 매번 Instantiate하고 Destroy하면 생성 및 해제 비용이 반복됩니다.

오브젝트 풀은 이미 생성한 객체를 재사용하여 이 비용을 줄이는 것을 목표로 합니다. 실제 성능 개선 여부는 Profiler를 통해 확인합니다.

## 기본 구성

| 구성 | 역할 |
| --- | --- |
| ObjectPool | 사용 가능한 객체 보관 및 대여·반환 |
| PooledObject | 자신이 속한 풀의 참조와 반환 동작 |
| Client | 필요한 시점에 객체 요청 |

```mermaid
flowchart LR
    A[객체 요청] --> B{사용 가능한 객체}
    B -->|있음| C[풀에서 꺼내기]
    B -->|없음| D[새 객체 생성]
    C --> E[초기화 및 활성화]
    D --> E
    E --> F[사용]
    F --> G[상태 정리 및 반환]
    G --> H[풀에 보관]
    H --> B
```

Stack을 사용한 구현에서는 Push로 객체를 보관하고 Pop으로 꺼낼 수 있습니다. 객체에 자신의 풀 참조를 전달하면 해당 객체가 어느 풀로 반환되어야 하는지 알 수 있습니다.

## this와 풀 참조

풀에서 새 객체를 생성한 후 `instance.Pool = this`로 초기화하면 현재 풀 인스턴스의 참조를 저장합니다. 풀의 복사본을 만드는 것이 아닙니다.

반대로 대여된 객체가 반환 메서드에서 `Pool.ReturnToPool(this)`를 호출하면 이때 this는 대여된 객체 자신을 의미합니다. 여러 풀이 존재해도 각각의 객체가 자신이 생성된 풀로 돌아갈 수 있습니다.

## Unity 내장 ObjectPool

Unity의 `UnityEngine.Pool.ObjectPool<T>`는 생성, 대여, 반환, 최대 보관량 초과 시 제거하는 동작을 콜백으로 관리할 수 있습니다.

| 인자 | 역할 |
| --- | --- |
| createFunc | 풀에 사용할 객체 생성 |
| actionOnGet | 대여 시 초기화 및 활성화 |
| actionOnRelease | 상태 정리 및 비활성화 |
| actionOnDestroy | 풀에 보관하지 않을 객체의 정리 |
| collectionCheck | 중복 반환 검사 옵션 |
| defaultCapacity | 내부 컬렉션의 초기 용량 |
| maxSize | 반환 후 풀에 보관할 비활성 객체의 최대 수 |

defaultCapacity를 설정하는 것만으로 실제 게임 오브젝트가 미리 생성되는 것은 아닙니다. maxSize 역시 동시에 활성화할 수 있는 객체의 최대 수를 의미하지 않습니다.

## Prewarming — 사전 생성

```csharp
using System.Collections.Generic;
using UnityEngine.Pool;

public static class PoolWarmup
{
    public static void Prepare<T>(IObjectPool<T> pool, int count)
        where T : class
    {
        var borrowed = new List<T>(count);

        for (int i = 0; i < count; i++)
            borrowed.Add(pool.Get());

        foreach (T item in borrowed)
            pool.Release(item);
    }
}
```

Get으로 필요한 수만큼 먼저 대여한 다음 일괄 반환합니다. 비어 있는 풀에서 Get과 Release를 한 번씩 반복하면 같은 객체만 계속 재사용될 수 있습니다.

직접 생성한 객체를 Release에 전달하면 풀이 관리하는 생성 수와 실제 객체 상태가 어긋날 수 있으므로, 내장 풀에서는 Get을 통한 대여와 Release를 통한 반환을 한 쌍으로 관리합니다. 사전 생성 수가 최대 보관량을 넘지 않도록 설정해야 합니다.

## 반환 시 고려할 상태

- Rigidbody의 속도 및 물리 상태
- 투사체 피해량, 수명, 대상 정보
- 몬스터의 체력과 애니메이션 상태
- 코루틴, 이벤트 구독 및 타이머
- 중복 반환 방지

## 장점과 한계

반복 생성 비용을 줄일 수 있지만 비활성 객체도 메모리를 사용하며, 상태 초기화가 누락되면 이전 사용의 데이터가 다음 사용에 남을 수 있습니다. 생성 빈도가 낮은 객체까지 풀링할 필요는 없습니다.

## 개인 프로젝트 적용 방향

2D 모바일 전투에서 스킬 투사체, 피격 이펙트처럼 반복적으로 등장하는 객체를 우선 적용 대상으로 고려했습니다. 전투 종료 시 함께 정리할 객체는 전투 씬의 생명주기에 맞춰 관리하고, 무조건 전역 풀로 구성하지 않습니다.

## 학습 정리

오브젝트 풀의 핵심은 객체 재사용뿐만 아니라 대여·반환 시점과 상태 초기화를 명확하게 관리하는 것입니다.
