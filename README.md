# Unity Design Patterns

Unity와 C#을 기반으로 게임 개발에 활용되는 객체지향 설계 원칙과 디자인 패턴을 학습했습니다.

패턴의 구현 방법뿐 아니라 어떤 문제를 해결하는지, 언제 적용해야 하는지, 실제 게임 시스템에서 어떻게 활용할 수 있는지를 정리했습니다.

## 학습 목록

| 분류 | 주제 | 핵심 내용 |
| --- | --- | --- |
| 설계 원칙 | [00. SOLID](./00.SOLID/) | 클래스 책임, 확장성, 의존성 관리 |
| 생성 패턴 | [01. Factory](./01.Factory/) | 객체 생성 책임 분리 |
| 생성 및 최적화 | [02. Object Pool](./02.ObjectPool/) | 객체 재사용과 생명주기 관리 |
| 생성 패턴 | [03. Singleton](./03.Singleton/) | 단일 인스턴스, 전역 접근, 씬 전환 |
| 행동 패턴 | [04. Command](./04.Command/) | 행동 객체화, 실행 이력, Undo 및 Redo |
| 행동 패턴 | [05. State](./05.State/) | 상태별 행동 분리 및 상태 전환 |
| 행동 패턴 | [06. Observer](./06.Observer/) | 이벤트 기반 통신 및 결합도 감소 |
| 아키텍처 패턴 | [07. MVP](./07.MVP/) | 데이터와 표현의 분리, UI 갱신 및 책임 관리 |
| 행동 패턴 | [08. Strategy](./08.Strategy/) | 알고리즘 교체, 데이터 소유권 및 실행 상태 관리 |
| 추가 패턴 | [09–13. Additional Patterns](./09-13.AdditionalPatterns/) | Flyweight, Dirty Flag, Event Bus, Service Locator, Facade |

## 설계 기준

- KISS: 가능한 한 단순한 구조로 시작합니다.
- YAGNI: 아직 필요하지 않은 기능과 추상화를 미리 구현하지 않습니다.
- DRY: 반복되는 지식과 로직을 관리하기 쉬운 구조로 정리합니다.
- 실제 요구사항과 문제를 기준으로 패턴을 선택하고, 필요한 시점에 리팩터링합니다.

## 참고 자료

- [Unity — Game Programming Patterns Demo](https://github.com/Unity-Technologies/game-programming-patterns-demo)
- [Unity — Level up your code with game programming patterns](https://resources.unity.com/games/level-up-your-code-with-game-programming-patterns)

공식 예제 프로젝트는 학습 참고 자료로 사용하며, 이 저장소에는 개념 정리와 독립적인 설명용 코드 예제를 기록했습니다.
