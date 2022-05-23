## 1. 인텔리제이

- `Optimize import (cmd + option + L)` : 클래스 내부 전체 Code를 Reformat한다. (사용하지 않는 import 또한 자동 제거)
- 기본적으로 인텔리제이에서 제공하는 Code Style 을 사용한다.
- 패키지 구조는 `도메인 단위의 패키지 구조` 로 작성한다.

## 2. General Naming Convention
- `카멜 케이스` 를 준수한다.
- 간결하게 짓되 약어를 사용하지 않고 최대한 그 사용의도를 알 수 있게 해야한다.

### 2-1. Class Naming Convention
- `Controller`, `Service`, `Repository`, `DTO` 클래스는 이름 뒤에 각 계층을 명시한다.
- 클래스는 `명사` 여야 한다.

### 2-2. Method Naming Convention
- 메서드는 `동사` 여야 한다.

### 2-3. Variable Naming Convention
- 누가 보더라도 의미를 알 수 있게 지어야 한다.
- 일회성 변수가 아니라면, 한 글자로 되어 있으면 안된다.
- 사용 범위가 넓은 변수는 이름을 길게 짓고, 사용 범위가 짧은 변수는 이름을 짧게 짓는다.

## 3. Specific Naming Conventions
- 어떤 것을 계산하는 경우에는 `compute` 키워드를 메서드 앞에 붙인다.
- object나 어떤 확정적인 작업의 초기화를 할 경우에는 `initialize` 키워드를 메서드 앞에 붙인다.
- object의 갯수를 나타낼 경우에는 `n 키워드`를 변수 앞에 붙인다. (nLines, nPoints ...)
- 리턴 타입이 void인 메서드(procedures)의 경우에는 `무엇을 처리하는 지` 를 이름에 쓰는 것이 좋다.
