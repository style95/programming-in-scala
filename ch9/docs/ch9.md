# 흐름 제어 추상화

## 9.1 코드 중복 줄이기
고차 함수: 함수를 전달받아 호출하는 함수

특정 단어로 끝나는 파일 찾기
```scala
object FileMatcher {
    private def filesHere = (new java.io.File(".")).listFiles
    def filesEnding(query: String) =
      for (file <- filesHere; if file.getName.endsWith(query))
        yield file
}
```

특정 단어가 포함된 파일 찾기
```
def filesContaining(query: String) =
    for (file <- filesHere; if file.getName.contains(query))
      yield file
```

정규표현식으로 찾기
```
def filesRegex(query: String) =
    for (file <- filesHere; if file.getName.matches(query))
      yield file
```

Matcher 도입
```
def filesMatching(query: String,
      matcher: (String, String) => Boolean) = {
    for (file <- filesHere; if matcher(file.getName, query))
      yield file
}
```

함수이므로 =>가 있고,
전달인자로 String 2개를 받으며, 결과로 Boolean을 리턴함

Matcher를 이용한 정의
```
def filesEnding(query: String) = filesMatching(query, _.endsWith(_))
def filesContaining(query: String) = filesMatching(query, _.contains(_))
def filesRegex(query: String) = filesMatching(query, _.matches(_))
```


```_.endsWith(_)```의 실제 모습

```
(fileName: String, query: String) => fileName.endsWith(query)
```

하지만 filesMatching이 문자열 2개를 인자로 받으므로 타입을 생략

```
(fileName, query) => fileName.endsWith(query).
```

각 인자를 함수 본문에서 한번씩만 사용하므로, 위치 표시자 문법 사용 가능
첫번째 _는 첫번째 인자를, 두번쨰_는 두번째 인자를 나타냄

```
_.endsWith(_)
```


코드의 중복을 없애기 위해, filesMatching과 Matcher에서 query를 없애기 위한 클로저 사용

```
object FileMatcher {
    private def filesHere = (new java.io.File(".")).listFiles
    private def filesMatching(matcher: String => Boolean) =
      for (file <- filesHere; if matcher(file.getName))
        yield file

    def filesEnding(query: String) = filesMatching(_.endsWith(query))
    def filesContaining(query: String) = filesMatching(_.contains(query))
    def filesRegex(query: String) = filesMatching(_.matches(query))
}
```


```_.endsWith(_)``` 이런 것들은 실행 시점에 클로저가 아닌 함수값을 만들어냄
자유변수를 하나도 캡처하지 않았기 때문임.
그래서 같은 코드에서 사용한 두 변수를 밑줄로 표현할 수 있었음
두 밑줄이 모두 바운드 변수

``````_.endsWith(query)```에서는 밑줄로 표현한 바운드 변수와, query라는 이름의 자유변수가 1개 있음
스칼라가 클로저를 지원하기 때문에 filesMatching에서 query를 제거할 수 있었음


## 9.2 클라이언트 코드 단순하게 만들기

고차 함수의 또다른 중요 용도는 API에 고차함수를 포함시켜 클라이언트 코드를 간결하게 만드는 것임


음수가 있는지 확인하는 예
```scala
def containsNeg(nums: List[Int]): Boolean = {
    var exists = false
    for (num <- nums)
      if (num < 0)
        exists = true
    exists
}
```

스칼라 컬렉션 타입에 들어있는 특별 루프 메소드

exists 고차함수 사용
```
def containsNeg(nums: List[Int]) = nums.exists(_ < 0)
```


exists는 스칼라 언어차원에서 지원하는 while이나 for와는 달리, 스칼라 라이브러리에서 제공하는
특수한 루프 구조임

스칼라 컬렉션 API에서 exists 메소드를 지원함으로써, 해당 API를 사용하는 클라이언트 코드를 줄여줄 수 있음


홀수를 찾는 예
```
def containsOdd(nums: List[Int]): Boolean = {
    var exists = false
    for (num <- nums)
      if (num % 2 == 1) exists = true
        exists
}
```

exists로 줄인 예
```
def containsOdd(nums: List[Int]) = nums.exists(_ % 2 == 1)
```

## 9.3 커링

본래 언어에서 지원하는 듯한 제어 추상화 구문을 만드는 방법을 이해하려면 커링currying을 이해해야함

인자를 더하는 커링하지 않은 예
```
scala> def plainOldSum(x: Int, y: Int) = x + y
plainOldSum: (Int,Int)Int

scala> plainOldSum(1, 2)
res4: Int = 3
```

커링하는 예
```
scala> def curriedSum(x: Int)(y: Int) = x + y
curriedSum: (Int)(Int)Int

scala> curriedSum(1)(2)
res5: Int = 3
```

이 과정은 실제로는 2개의 일반적인 함수를 연달아 호출한 것임

```
scala> def first(x: Int) = (y: Int) => x + y
first: (Int)(Int) => Int

scala> val second = first(1)
second: (Int) => Int = <function>

scala> second(2)
res6: Int = 3
```

curriedSum의 두번째 함수에 대한 참조를 얻는 방법
```
scala> val onePlus = curriedSum(1)_ // 이것은 println _ 과는 다름
onePlus: (Int) => Int = <function>

scala> onePlus(2)
res7: Int = 3  
```

## 9.4 새로운 제어 구조 작성

함수가 1급 계층인 언어에서는 언어의 문법이 고정되어 있더라도,
새로운 제어구조를 작성할 수 있음

함수를 인자로 받는 메소드만 작성하면 됨

```
scala> def twice(op: Double => Double, x: Double) = op(op(x))
twice: ((Double) => Double,Double)Double

scala> twice(_ + 1, 5)
res9: Double = 7.0
```


자원을 열고, 쓰고, 닫는 구조의 예
```
def withPrintWriter(file: File, op: PrintWriter => Unit) {
    val writer = new PrintWriter(file)
    try {
      op(writer)
    } finally {
      writer.close()
    }
}
```

활용하는 예
```
withPrintWriter(
    new File("date.txt"),
    writer => writer.println(new java.util.Date)
)
```

이 코드의 장점은 사용자 코드가 아니라, withPrintWriter가 파일 닫기를 보장한다는 장점이 있음

이러한 기법을 빌려주기 패턴(loan pattern)이라고 부름

제어 추상화를 하는 함수(withPrintWriter)가 자원을 열어 특정 함수에게 빌려주기 때문


코드를 더 내장 제어구조처럼 보이게 하는 방법 중 하나는, 인자 목록을 중괄호로 감싸는 것

```
scala> println("Hello, world!")
Hello, world!

scala> println { "Hello, world!" }
Hello, world!
```

중괄호의 사용은 인자를 한개만 전달할 때만 사용 가능

```
scala> val g = "Hello, world!"
g: java.lang.String = Hello, world!
scala> g.substring { 7, 9 }
<console>:1: error: ';' expected but ',' found.
       g.substring { 7, 9 }
```

인자 하나를 전달할 때, 중괄호를 대체해 사용할 수 있게 한 이유는
클라이언트 프로그래머가 중괄호 내부에 함수 리터럴을 사용하도록 하기 위함

whitPrintWriter는 인자 두개를 받는 함수이지만, 커링을 이용하면 중괄호 사용 가능


```
def withPrintWriter(file: File)(op: PrintWriter => Unit) {
    val writer = new PrintWriter(file)
    try {
      op(writer)
    } finally {
      writer.close()
    }
}
```

파라미터를 하나씩만 갖고 있는 파라미터 목록 2개를 사용한다는 차이만 있음


```
val file = new File("date.txt")
  withPrintWriter(file) {
    writer => writer.println(new java.util.Date)
}
```


## 9.5 이름에 의한 호출 파라미터

withPrintWriter는 if나 while 과는 다르게, PrintWriter 타입의 인자를 하나 필요로 함

그런데 만약 if 나 while과 비슷하게 중괄호 사이에 값을 전달하지 않는 형태로 구현하는 경우
이름에 의한 호출 파라미터를 사용해야함(by-name parameter)

```
var assertionsEnabled = true
  def myAssert(predicate: () => Boolean) =
    if (assertionsEnabled && !predicate())
      throw new AssertionError
```

쓸 때 조금 이상함
```
myAssert(() => 5 > 3)
```


이렇게 쓰고 싶음
```
 myAssert(5 > 3)
```


빈 파라미터 목록인 ()를 생략하는 기능인 이름에 의한 호출
```
def byNameAssert(predicate: => Boolean) =
    if (assertionsEnabled && !predicate)
      throw new AssertionError
```

사용 가능
```
byNameAssert(5 > 3)
```


이 기능은 이름으로 전달하는 변수나, 이름으로 전달하는 필드에는 존재하지 않음

Boolean을 직접 사용하는 예
```
def boolAssert(predicate: Boolean) =
    if (assertionsEnabled && !predicate)
      throw new AssertionError

boolAssert(5 > 3)
```

기능 자체는 동일
위 예에서 표현식 5 > 3은 boolAssert를 호출하기 전에 계산됨.

반면 byNameAssert에서 predicate은 => Boolean 타입이기 때문에, byNameAssert를 호출하기 전에 표현식을 계산하지 않음

대신에 5 > 3을 계산하는 내용의 apply 메소드가 들어간 함수값을 만들어 전달함

단언문을 사용하지 않도록 플래그를 설정해 놓아도, boolAssert는 괄호안의 표현식을 계산함

따라서 이에 따른 부수효과도 발생

하지만 byNameAssert는 플래그가 꺼져있다면, 표현식을 계산하지 않고, 부수효과도 발생하지 않음


```
scala> var assertionsEnabled = false
assertionsEnabled: Boolean = false
scala> boolAssert(x / 0 == 0)
java.lang.ArithmeticException: / by zero
         at .<init>(<console>:8)
        at .<clinit>(<console>)
        at RequestResult$.<init>(<console>:3)
        at RequestResult$.<clinit>(<console>)...

scala> byNameAssert(x / 0 == 0)
```
