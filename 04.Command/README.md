# 04. Command Pattern

행동에 필요한 정보와 실행 방법을 하나의 객체로 캡슐화하는 커맨드 패턴을 학습했습니다. 입력과 실행 책임을 분리하고, Stack을 활용하여 실행 취소(Undo)와 다시 실행(Redo)을 구현하는 방법을 정리했습니다.

## 사용 목적

메서드를 직접 호출하면 해당 행동을 실행한 이후 별도의 실행 기록이 남지 않습니다. 실행한 명령을 되돌리거나 다시 실행하려면 명령의 대상, 파라미터 및 이전 상태를 관리할 필요가 있습니다.

커맨드 패턴에서는 행동을 객체로 구성하기 때문에 명령을 즉시 실행하거나 컬렉션에 저장하여 필요한 시점에 실행할 수 있습니다.

| 활용 사례 | 사용 목적 |
| --- | --- |
| Undo / Redo | 이전 행동의 취소 및 재실행 |
| 입력 버퍼 | 입력 순서 기록 및 행동 예약 |
| 콤보 및 연계기 | 행동 시퀀스 관리 |
| 리플레이 | 저장된 명령 재생 |
| 턴제 전투 | 행동 선택과 실제 실행 시점 분리 |

## 기본 구성

| 구성 요소 | 역할 |
| --- | --- |
| Client | 입력에 따라 커맨드를 생성하고 필요한 데이터를 전달 |
| ICommand | 명령의 공통 실행 규약 |
| Concrete Command | 구체적인 실행 및 취소 방법 구현 |
| CommandInvoker | 명령 실행과 실행 이력 관리 |
| Receiver | 실제 행동이 적용되는 대상 |

```mermaid
classDiagram
    class ICommand {
        <<interface>>
        +Execute()
        +Undo()
    }
    class CommandInvoker {
        +ExecuteCommand(ICommand command)
        +UndoCommand()
        +RedoCommand()
    }
    class ConcreteCommand {
        +Execute()
        +Undo()
    }
    class Client
    class Receiver
    Client ..> ConcreteCommand : 생성
    Client ..> CommandInvoker : 실행 요청
    CommandInvoker --> ICommand : 실행 및 이력 관리
    ConcreteCommand ..|> ICommand
    ConcreteCommand --> Receiver : 행동 대상
```

호출자는 구체적인 행동을 알 필요 없이 공통 인터페이스를 통해 명령을 실행합니다. Undo 기능은 이번 실습의 요구사항이며 모든 커맨드 패턴에서 반드시 구현해야 하는 것은 아닙니다.

## Undo / Redo 동작 원리

Stack의 LIFO 특성을 활용하여 가장 최근에 실행한 명령부터 취소하고, 가장 최근에 취소한 명령부터 다시 실행하도록 구성했습니다.

```mermaid
flowchart TD
    A[새로운 명령] --> B[Execute]
    B --> C[Undo Stack에 Push]
    C --> D[Redo Stack 초기화]
    U[Undo 입력] --> P[Undo Stack에서 Pop]
    P --> Q[Undo 실행]
    Q --> R[Redo Stack에 Push]
    X[Redo 입력] --> Y[Redo Stack에서 Pop]
    Y --> Z[Execute 실행]
    Z --> W[Undo Stack에 Push]
```

새로운 명령을 실행할 때 Redo Stack을 비우는 이유는 이전 명령의 재실행 경로와 현재 명령의 실행 경로가 달라지기 때문입니다. A, B, C를 실행한 뒤 C를 취소하고 D를 실행했다면 기존 C의 재실행 기록을 제거합니다.

Undo와 Redo 과정에서는 새로운 커맨드 객체를 생성하는 것이 아니라 기존 객체의 참조를 두 Stack 사이에서 이동시킵니다. 따라서 커맨드가 저장한 대상과 실행 데이터가 유지됩니다.

## Unity에서의 적용 구조

격자 위에서 플레이어를 이동하고 이동 경로를 시각화하는 예제를 통해 각 클래스의 책임을 학습했습니다.

| 구성 | 책임 |
| --- | --- |
| ButtonInputs | 방향 입력, 이동 가능 여부 검사 및 커맨드 생성 |
| PlayerMover | 실제 이동 및 장애물 감지 |
| MoveCommand | 이동 대상과 이동 벡터를 저장하고 실행·취소 |
| PlayerPath | 이동 경로 시각화 |
| CommandInvoker | 명령 실행과 Undo / Redo 이력 관리 |

```mermaid
sequenceDiagram
    participant Input as ButtonInputs
    participant Player as PlayerMover
    participant Invoker as CommandInvoker
    participant Command as MoveCommand
    Input->>Player: 이동 가능 여부 검사
    alt 이동 가능
        Input->>Command: 대상과 이동 벡터 전달
        Input->>Invoker: 실행 요청
        Invoker->>Command: Execute()
        Command->>Player: 이동 및 경로 갱신
        Invoker->>Invoker: 실행 이력 저장
    end
```

격자 이동에서는 동일한 이동 벡터의 부호를 반대로 적용하여 위치를 복원할 수 있습니다. 경로 시각화 역시 실행 시 추가한 점을 취소 시 제거해야 합니다. 장애물이나 다른 객체의 상태가 변경될 수 있는 환경에서는 반대 방향 이동만으로 정확한 복원이 보장되지 않으므로 실행 이전 상태와 유효성 검사도 고려해야 합니다.

## C# 콘솔 실습 — 리스트 Undo / Redo

Unity 예제에서 학습한 구조를 C# 콘솔 환경에 적용하여 정수 리스트의 추가, 삭제, 전체 삭제와 실행 취소 및 재실행을 구현했습니다.

- 개발 환경: .NET 10 / C# 9.0
- 실행 대상: `List<int>`
- 실행 이력: `Stack<ICommand>` 두 개

### 클래스 구성

| 클래스 | Execute() | Undo() |
| --- | --- | --- |
| AddCommand | 마지막에 숫자 추가 | 마지막 요소 제거 |
| AddFirstCommand | 첫 번째 위치에 숫자 삽입 | 첫 번째 요소 제거 |
| RemoveCommand | 마지막 숫자 저장 후 제거 | 저장한 숫자를 마지막에 추가 |
| RemoveFirstCommand | 첫 번째 숫자 저장 후 제거 | 저장한 숫자를 첫 번째 위치에 삽입 |
| ClearCommand | 리스트 전체 삭제 | 이전 리스트 복원 |

```mermaid
classDiagram
    class ICommand {
        <<interface>>
        +Execute()
        +Undo()
    }
    class Program
    class CommandInvoker
    class AddCommand
    class AddFirstCommand
    class RemoveCommand
    class RemoveFirstCommand
    class ClearCommand
    class IntList["List~int~"]
    Program ..> CommandInvoker : 실행 요청
    Program --> IntList : 리스트 생성
    CommandInvoker --> ICommand : Undo / Redo
    AddCommand ..|> ICommand
    AddFirstCommand ..|> ICommand
    RemoveCommand ..|> ICommand
    RemoveFirstCommand ..|> ICommand
    ClearCommand ..|> ICommand
    AddCommand --> IntList
    AddFirstCommand --> IntList
    RemoveCommand --> IntList
    RemoveFirstCommand --> IntList
    ClearCommand --> IntList
```

### 1. ICommand와 CommandInvoker

`ICommand`를 구현한 객체를 동일한 Stack에서 관리하도록 구성했습니다.

```csharp
public interface ICommand
{
    public void Execute();
    public void Undo();
}
```

```csharp
public class CommandInvoker
{
    private static Stack<ICommand> UndoStack = new Stack<ICommand>();
    private static Stack<ICommand> RedoStack = new Stack<ICommand>();

    public static void ExecuteCommand(ICommand command)
    {
        command.Execute();
        UndoStack.Push(command);
        RedoStack.Clear();
    }

    public static void UndoCommand()
    {
        if (UndoStack.Count > 0)
        {
            ICommand command = UndoStack.Pop();
            command.Undo();
            RedoStack.Push(command);
        }
    }

    public static void RedoCommand()
    {
        if (RedoStack.Count > 0)
        {
            ICommand command = RedoStack.Pop();
            command.Execute();
            UndoStack.Push(command);
        }
    }
}
```

구체적인 명령이 리스트에 숫자를 추가하는지 삭제하는지와 관계없이 `CommandInvoker`는 실행 및 이력 관리만 담당합니다.

### 2. AddCommand — 실행에 필요한 데이터 저장

```csharp
internal class AddCommand : ICommand
{
    private readonly List<int> list;
    private readonly int number;

    public AddCommand(List<int> list, int number)
    {
        this.list = list;
        this.number = number;
    }

    public void Execute()
    {
        list.Add(number);
    }

    public void Undo()
    {
        list.RemoveAt(list.Count - 1);
    }
}
```

생성자에서 리스트의 참조와 추가할 숫자를 전달받고, 실행 시 해당 숫자를 추가하도록 구현했습니다. Undo에서는 가장 마지막에 추가된 요소를 제거합니다.

`AddFirstCommand`는 `Insert(0, number)`와 `RemoveAt(0)`를 사용하여 같은 원리를 리스트의 앞부분에 적용했습니다.

### 3. RemoveCommand — 삭제할 값 저장

```csharp
internal class RemoveCommand : ICommand
{
    private readonly List<int> list;
    private int removedNumber;

    public RemoveCommand(List<int> list)
    {
        this.list = list;
    }

    public void Execute()
    {
        removedNumber = list[list.Count - 1];
        list.RemoveAt(list.Count - 1);
    }

    public void Undo()
    {
        list.Add(removedNumber);
    }
}
```

삭제는 기존 값이 사라지는 행동이므로 삭제할 숫자를 `removedNumber`에 먼저 저장해야 합니다. Undo에서는 저장한 숫자를 원래 위치에 추가합니다.

`RemoveFirstCommand`는 첫 번째 요소를 저장한 후 `RemoveAt(0)`으로 제거하고, Undo에서 `Insert(0, removedNumber)`를 호출하도록 구현했습니다.

### 4. ClearCommand — 이전 상태 복사

전체 삭제는 숫자 하나가 아닌 리스트 전체의 상태가 사라지므로 기존 데이터를 별도의 리스트로 복사하도록 구현했습니다.

```csharp
internal class ClearCommand : ICommand
{
    private List<int> list;
    private List<int> previousList;

    public ClearCommand(List<int> list)
    {
        this.list = list;
        this.previousList = new List<int>(list);
    }

    public void Execute()
    {
        list.Clear();
    }

    public void Undo()
    {
        list.Clear();
        list.AddRange(previousList);
    }
}
```

`previousList = list`로 작성하면 두 필드가 동일한 리스트 객체를 참조하므로 Clear 실행 시 이전 데이터도 함께 사라집니다. `new List<int>(list)`를 사용하면 정수 요소를 별도의 리스트로 복사할 수 있습니다.

Undo에서 기존 리스트를 새 객체로 재할당하지 않고 Clear 및 AddRange로 복원하는 이유는 다른 커맨드와 Program이 참조하는 리스트 객체를 유지하기 위해서입니다.

현재 구현은 생성 직후 명령을 실행하므로 생성 시점에 복사한 상태를 사용합니다. 추후 명령을 Queue에 저장하여 지연 실행한다면 실제 Execute 직전의 상태를 저장하는 방식이 더 적절할 수 있습니다.

### 5. 콘솔 입력과 명령 연결

| 키 | 기능 |
| --- | --- |
| W → A / D | 앞 / 뒤에 숫자 추가 |
| S → A / D | 앞 / 뒤의 숫자 삭제 |
| C | 전체 삭제 |
| Z | Undo |
| X | Redo |
| E | 현재 리스트 조회 |
| Q | 종료 |

Program에서 사용자 입력을 받아 커맨드를 생성하고 `CommandInvoker.ExecuteCommand(command)`에 전달했습니다. 추가할 숫자는 `int.TryParse`로 검사하고 삭제 및 전체 삭제는 리스트가 비어 있는지 확인합니다.

### 6. 실행 흐름 예시

아래는 각 명령의 실행 이력을 기준으로 예상되는 상태 변화입니다.

| 행동 | 리스트 | Undo Stack (아래 → 위) | Redo Stack (아래 → 위) |
| --- | --- | --- | --- |
| Add(10) | [10] | Add(10) | - |
| AddFirst(20) | [20, 10] | Add(10), AddFirst(20) | - |
| RemoveLast | [20] | Add(10), AddFirst(20), RemoveLast | - |
| Undo | [20, 10] | Add(10), AddFirst(20) | RemoveLast |
| Redo | [20] | Add(10), AddFirst(20), RemoveLast | - |
| Undo | [20, 10] | Add(10), AddFirst(20) | RemoveLast |
| Add(30) | [20, 10, 30] | Add(10), AddFirst(20), Add(30) | - |

마지막 단계에서 새로운 AddCommand를 실행하므로 이전 RemoveLast의 재실행 기록은 제거됩니다.

## 학습 중 고민한 내용

### readonly 필드를 사용하는 이유

AddCommand와 AddFirstCommand의 리스트 참조와 추가할 숫자는 생성 시 결정된 이후 변경될 필요가 없으므로 readonly로 선언했습니다.

| 필드 | readonly 적용 | 이유 |
| --- | --- | --- |
| list | 적용 | 동일한 리스트 참조 유지 |
| number | 적용 | 동일한 숫자를 추가하는 명령 유지 |
| removedNumber | 미적용 | Execute 시 삭제할 값을 저장해야 함 |
| previousList | 현재 미적용 | 생성 시점에만 할당하는 방식이라면 readonly 적용 가능 |

```csharp
private readonly List<int> list;
private readonly int number;
```

readonly로 선언한 참조 타입의 필드는 다른 객체로 재할당할 수 없지만 참조 대상의 내부 상태는 변경할 수 있습니다. 따라서 list.Add(), list.RemoveAt(), list.Clear()는 실행할 수 있습니다.

커맨드의 입력 데이터와 실행 중 기록해야 하는 이전 상태를 구분하여 필드의 변경 가능성을 결정하는 것이 중요하다는 점을 학습했습니다.

### 실행 이력과 리스트의 상태 분리

현재 Program은 Undo와 Redo를 호출하기 전에 list.Count가 0보다 큰지 확인하도록 작성했습니다. 하지만 Undo와 Redo의 실행 가능 여부는 리스트의 요소 개수가 아니라 각각의 Stack에 명령이 남아 있는지에 따라 결정해야 합니다.

예를 들어 전체 삭제 후 리스트가 비어 있더라도 삭제 명령은 Undo Stack에 남아 있습니다. 현재 입력 조건에서는 이 명령의 실행 취소가 차단됩니다. 첫 번째 추가 명령을 취소하여 빈 리스트가 된 경우에도 Redo가 차단됩니다.

이를 개선하기 위해 CommandInvoker가 Undo / Redo 가능 여부를 프로퍼티로 제공하는 방향을 고려했습니다.

```csharp
// 개선 방향
public static bool CanUndo => UndoStack.Count > 0;
public static bool CanRedo => RedoStack.Count > 0;
```

리스트의 데이터 관리와 커맨드 실행 이력 관리를 별개의 책임으로 구분할 수 있습니다. 또한 빈 Stack에서는 성공 메시지를 출력하지 않도록 입력 처리와 연결할 필요가 있습니다.

### Undo의 정확한 대응 관계

AddCommand는 마지막 요소를 제거하여 Undo를 수행하고 RemoveCommand는 저장했던 값을 다시 삽입합니다. 이러한 방식은 리스트의 변경이 커맨드를 통해 이루어지고 가장 최근 실행부터 역순으로 취소된다는 전제에서 동작합니다.

다른 코드가 리스트를 직접 변경하거나 실행 도중 예외가 발생한다면 이력과 데이터가 어긋날 수 있습니다. 현재 Invoker는 Pop 이후 명령을 실행하므로 실행이 실패하는 경우 명령 기록을 보존할 방법도 고려할 수 있습니다.

## 확장 및 개선 방향

| 항목 | 적용 방향 |
| --- | --- |
| 커맨드 추가 | ICommand 구현체를 추가하여 기능 확장 |
| Stack | LIFO 기반 실행 취소 및 재실행 |
| Queue | FIFO 기반 행동 예약 |
| List | 인덱스 기반 실행 기록 조회 및 재생 |
| LinkedList 또는 원형 버퍼 | 오래된 실행 기록을 제거하여 크기 제한 |
| 인스턴스 기반 이력 | 플레이어나 시스템별 실행 기록 분리 |

현재 Invoker는 static Stack을 사용하여 모든 호출에서 동일한 이력을 공유합니다. Unity에 적용할 때는 씬 전환, Domain Reload 설정 및 파괴된 객체의 참조 정리도 고려해야 합니다.

리플레이에서는 초기 상태, 입력 시점, 랜덤 시드 등 재현에 필요한 데이터가 추가로 필요할 수 있습니다.

## SOLID 및 KISS와의 관계

| 원칙 | 적용 내용 |
| --- | --- |
| SRP | 입력, 구체적인 행동 및 실행 이력 관리 책임 분리 |
| OCP | 새로운 커맨드 구현체 추가 시 기존 Invoker 수정 최소화 |
| DIP | Invoker가 구체 클래스가 아닌 ICommand에 의존 |
| KISS | 실행 이력이나 실행 시점 제어가 필요할 때 패턴 도입 |

새로운 커맨드 추가 시 호출자의 생성 및 등록 로직은 변경될 수 있지만 실행 이력 관리 방식 자체는 유지할 수 있습니다.

## 장점과 한계

| 장점 | 한계 |
| --- | --- |
| 입력과 행동 실행 책임 분리 | 추가 클래스와 인터페이스에 따른 구조 증가 |
| 실행 취소 및 재실행 구현에 유리 | 이전 상태를 저장하는 메모리 비용 |
| 명령 저장 및 실행 시점 제어 | 복잡한 행동은 정확한 Undo 구현이 어려움 |
| 새로운 행동 유형 확장 | 단순한 일회성 호출에는 과도할 수 있음 |

## 개인 프로젝트 적용 방향

2D 모바일 턴제 전투에서 플레이어가 선택한 행동을 즉시 실행하는 대신 대상, 캐릭터 및 스킬 정보를 커맨드에 저장하고 전투 순서에 따라 실행하는 구조를 고려했습니다.

```mermaid
flowchart LR
    A[캐릭터 및 스킬 선택] --> B[SkillCommand 생성]
    B --> C[행동 예약 Queue]
    C --> D[전투 진행 관리]
    D --> E[실행 조건 검사]
    E --> F[스킬 실행]
```

전투가 진행된 이후의 모든 행동을 취소하는 기능까지 구현할 필요는 없습니다. 행동 확정 이전의 예약 취소와 실제 전투 실행을 구분하는 방향을 고려했습니다.

## 학습 정리

커맨드 패턴을 통해 메서드 호출을 객체로 표현하고, 실행에 필요한 데이터와 이전 상태를 관리하는 방법을 학습했습니다. C# 콘솔 실습에서는 리스트의 양 끝 추가·삭제와 전체 삭제에 대한 명령을 구현하여 Undo와 Redo의 구조를 확인했습니다.

특히 readonly로 실행 대상을 고정하는 것과 실행 중 변경되는 상태를 저장하는 것의 차이를 정리했습니다. 행동 기록 및 실행 시점 제어가 필요한 기능에 적용하고, 단순한 메서드 호출에는 불필요한 추상화를 피하는 것이 적절하다고 판단했습니다.

## 참고 자료

- [Unity — Game Programming Patterns Demo](https://github.com/Unity-Technologies/game-programming-patterns-demo)
- [Unity — Command Pattern](https://unity.com/how-to/use-command-pattern-flexible-and-extensible-game-systems)
