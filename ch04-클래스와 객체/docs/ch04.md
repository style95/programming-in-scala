# 4장. 클래스와 객체

## 4.1 클래스, 필드, 메소드
```scala
class ChecksumAccummulator {
  var sum = 0
}

val acc = new ChecksumAccummulator
val csa = new ChecksumAccummulator
```

- 멤버 : 클래스 정의 안에 있는 필드와 메소드
- 클래스를 인스턴스화(instantiate)할 때 스칼라 런타임은 해당 객체의 상태를 담아둘 메모리 확보

![메모리에서 객체 모양](assets/ch4-90ec8.png)

```scala
acc.sum = 3
```

![메모리 객체 모양 변화](assets/ch4-f4416.png)

- 그림에서 보던지 객체를 인스턴스와 할때마다 sum이라는 변수가 생기는데 이것을 인스턴스 변수라고 함
- 인스턴스 변수들은 인스턴스마다 생성되기 때문에 다른 인스턴스에 전혀 영향을 안줌
- 위 예제에서 acc가 val이지만 acc가 참조하는 객체의 내부를 변경할 수 있다는 것도 포인트임
- 다만 acc가 val이므로 다음과 같이 시도하면 실패함

```scala
acc = new ChecksumAccummulator
```

객체에 필드를 비공개로 만들기 위해서는 private 키워드를 사용
```scala
class ChecksumAccummulator {
  private var sum = 0
}
```

- 참고 : 스칼라에서 멤버를 공개하려면 어떠한 접근 수식자도 지정하지 않으면 됨. 스칼라의 기본 접근 수준은 전체 공개(자바의 public임)

```scala
class ChecksumAccummulator {
  private var sum = 0
  def add(b: Byte): Unit = {
    sum += b
  }
  def checksum(): Int = {
    return ~(sum & 0xFF) + 1
  }
}
```
- 메소드의 파라미터들은 val이다.


조금더 간결한 표현방법
```scala
class ChecksumAccumulator {
  private var sum = 0
  def add(b: Byte): Unit = sum += b
  def checksum(): Int = ~(sum & 0xFF) + 1
}
```
- 메소드가 오직 하나의 표현식만을 계산하는 경우 {}를 생략 가능


- 프로시저 : 오직 부수 효과를 얻기 위해서만 사용하는 메소드
  - 외부의 상태를 변경하거나 IO를 수행하는 것 등
  - 위의 표현식에서는 add가의 그런 형태
  - 이런 경우 타입을 생략하고 등호도 없애면 기존의 프로시저 처럼 보이게됨

```scala
class ChecksumAccumulator {
  private var sum = 0
  def add(b: Byte) { sum += b }
  def checksum(): Int = ~(sum & 0xFF) + 1
}
```
- 함수 본문앞에 등호를 빼면, 결과 타입이 Unit으로 바뀜
- 만일 Unit이 아닌 값을 반환하기 위해서는 등호를 넣어주어야 함

```scala
scala> def h() = { "this String gets returned!" }
h: ()java.lang.String
scala> h
res0: java.lang.String = this String gets returned!
```

## 4.2 세미콜론 추론
- 스칼라는 보통 문장의 끝에 세미콜론을 생략 가능
- 만일 한줄에 여러문장을 넣으려면 중간에 세미콜론을 넣어야함

```scala
val s = "hello"; println(s)
```

- 만일 세미 콜론과 관계 없이 여러줄에 하기 위해서는 괄호 사용

```scala
(x
+ y)
```

- 그렇지 않은경우는 연산자를 마지막에(위에서는 +) 넣을 수 있다.

```scala
x +
y +
z
```

## 4.3 싱글톤 객체
- 스칼라 클래스에는 정적 멤버가 없다. 대신에 싱글톤 객체를 제공한다.

```scala
import scala.collection.mutable.Map

object ChecksumAccumulator {
  private val cache = Map[String, Int]()
  def calculate(s: String): Int =
    if (cache.contains(s))
      cache(s)
    else {
      val acc = new ChecksumAccumulator
        for (c <- s)
          acc.add(c.toByte)
      val cs = acc.checksum()
      cache += (s -> cs)
      cs
  }
}
```
- 싱글톤 객체의 이름이 어떤 클래스 이름과 같을 때 그 객체를 클래스의 동반 객체(여기서는 위에 싱글톤 객체)라고 한다.
- 클래스와 동반 객체는 같은 소스파일에 저장해야함
- 해당 클래스를 싱글톤 객체의 동반 클래스라고 한다.
- 클래스와 동반 객체는 상대방의 비공개 멤버에 접근할 수 있다.


- 자바에서는 싱글톤을 자바의 정적 메소드에 담아둔다.
- 호출 방법은 일반적인 자바 싱글톤 객체와 같음
- 싱글톤 객체는 1급 계층임

![싱글톤](assets/ch4-8b15c.png)
- 싱글톤 객체 정의는 타입을 정의하지 않음
- ChecksumAccumulator라는 타입은 싱글톤 객체의 동반 클래스를 정의해야만 생김


- 클래스와 싱글톤 객체의 한가지 차이는 싱글톤 객체는 파라미터를 받을 수 없음
  - 그 이유는 싱글톤은 new로 인스턴스화 하지 않기 때문


- 독립 객체(Standalone object) : 동반 클래스가 없는 싱글톤 객체
  - 필요한 도구 메소드를 모아두거나, 스칼라 어플리케이션의 진입점으로 만들 때 사용

## 4.4 스칼라 어플리케이션
- 어플리케이션 시작점으로 사용

```scala
import ChecksumAccumulator.calculate

object Summer {
  def main(args: Array[String]) {
    for (arg <- args)
      println(arg +": "+ calculate(arg))
  }
}
```
- 타입이 맞는 메인 메소드만 있으면 어떠한 독립객체이든 애플리케이션의 시작점 역할을 수행 가능
- 스칼라에서는 공개 클래스와 클래스 이름이 같은 이름일 필요 없음
- 그러나 스크립트가 아닌 경우 왠만하면 같이 써라


### 스칼라 컴파일 방법
- 스칼라 컴파일러 사용
```
$ scalac ChecksumAccumulator.scala Summer.scala
```
- 빠른 스칼라 컴파일러 사용
```
$ fsc ChecksumAccumulator.scala Summer.scala
```

- 둘의 차이점은 스칼라는 컴파일러를 시작할 때 마다, 소스 코드를 처리하기도 전에 jar 파일의 내용을 검사하고 다른 초기화 작업을 수행하느라 많은 시간이 걸리는데 fsc를 사용하면 미리 데몬이 실행 중이기 때문에 이 속도가 줄어든다

## 4.5 Application 트레이트
```scala
import ChecksumAccumulator.calculate

object FallWinterSpringSummer extends App {
  for (season <- List("fall", "winter", "spring"))
    println(season +": "+ calculate(season))
}
```

- 스칼라 2.11부터는 Application이 아닌 App 트레이트를 사용
- 명령행 인자를 사용시 사용할 수 없음
- 비교적 단순하고 단일 스레드로 실행하는 경우에만 사용
