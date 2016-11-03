# 8장 함수와 클로저

## 8.1 메소드
- 메소드 : 객체의 멤버인 함수
- 일반적인 메소드 사용 예제

```scala
import scala.io.Source
  object LongLines {
    def processFile(filename: String, width: Int) {
      val source = Source.fromFile(filename)
      for (line <- source.getLines)
        processLine(filename, width, line)
    }
    private def processLine(filename: String,
        width: Int, line: String) {
      if (line.length > width)
        println(filename +": "+ line.trim)
  }
}
```
```scala
object FindLongLines {
    def main(args: Array[String]) {
      val width = args(0).toInt
      for (arg <- args.drop(1))
        LongLines.processFile(arg, width)
    }
}
```
- 실행법
```bash
$ scala FindLongLines 45 LongLines.scala
```

## 8.2 지역 함수
- 재사용을 위해 함수를 클래스와 오브젝트로 패키징 하려면 클래스를 사용하는 측에 대해 도우미 함수들을 감추는 것이 바람직함.
- 자바에서는 도우미 함수들을 private 메소드를 이용해 이러한 목적을 달성
- 스칼라에서는 함수 안에 함수를 정의해서 이러한 도우미 함수를 정의하기도 함
- 지역 변수와 마찬가지로 함수 안에 정의한 지역 함수도 그 정의를 감싸고 있는 블럭 내에서만 실행 가능

```scala
def processFile(filename: String, width: Int) {
    def processLine(filename: String,
        width: Int, line: String) {
      if (line.length > width)
        print(filename +": "+ line)
}
    val source = Source.fromFile(filename)
    for (line <- source.getLines) {
      processLine(filename, width, line)
    }
}
```

- 지역 함수는 감싸고 있는 블록의 파라미터에 접근할 수 있기 때문에 아래와 같이 수정 가능

```scala
import scala.io.Source
object LongLines {
  def processFile(filename: String, width: Int) {
    def processLine(line: String) {
      if (line.length > width)
        print(filename +": "+ line)
    }
    val source = Source.fromFile(filename)
    for (line <- source.getLines)
      processLine(line)
  }
}
```

## 8.3 1급 계층(first-class) 함수
- 1급 계층 함수
  - 함수 정의하고 호출 가능
  - 이름 없이 리터럴로 표기해 값처럼 주고 받을 수 있음
  - 함수 리터럴은 클래스로 컴파일하는데, 해당 클래스를 실행 시점에 인스턴스화 화면 함수 값이 됨.
- 함수 리터럴 예시

```scala
(x: Int) => x + 1
```

- 함수 값은 객체 이기 때문에 변수에 저장 가능
- 함수 값은 엄연히 함수이기도 하다.

```scala
scala> var increase = (x: Int) => x + 1
increase: (Int) => Int = <function>
scala> increase(10)
res0: Int = 11
```
- increase는 var이기 때문에 다른 함수 값을 재할당 가능

```scala
scala> increase = (x: Int) => x + 9999
increase: (Int) => Int = <function>
scala> increase(10)
res2: Int = 10009
```

- 함수 리터럴의 본문에 둘 이상의 문장이 필요하다면 본문을 중괄호로 감싸서 블록을 만들면 됨
- 메소드와 마찬가지로 함수 값을 호출할 때는 본문의 모든 구문을 실행하고, 함수의 반환 값은 마지막 줄에 있는 표현식이 만들어내는 값임

```scala
scala> increase = (x: Int) => {
           println("We")
           println("are")
           println("here!") x+1
       }
increase: (Int) => Int = <function>
scala> increase(10)
We
are
here!
res4: Int = 11
```

- 함수 리터럴과 함수 값의 사용 예
- 모든 컬렉션에서 foreach 메소드 사용 가능
```scala
scala> val someNumbers = List(-11, -10, -5, 0, 5, 10)
someNumbers: List[Int] = List(-11, -10, -5, 0, 5, 10)
scala> someNumbers.foreach((x: Int) => println(x))
-11
-10
-5
0
5
10
```
- 컬렉션에는 filter라는 메소드가 존재
```scala
scala> someNumbers.filter((x: Int) => x > 0)
res6: List[Int] = List(5, 10)
```

## 8.4 간단한 형태의 함수 리터럴
- 인자의 타입 제거(위 예제에서 인자의 타입을 제거하면 더욱 간단해짐)
```scala
scala> someNumbers.filter((x) => x > 0)
  res7: List[Int] = List(5, 10)
```
- 스칼라 컴파일러는 함수 리터럴의 인자 x가 정수라는 사실을 아는데 이를 ```target typing```이라고 함
- 타입 추론이 이루어진 인자를 둘러싸는 괄호를 제거 가능
```scala
scala> someNumbers.filter(x => x > 0)
res8: List[Int] = List(5, 10)
```

## 8.5 위치 표시자 문법
- 밑줄(\_)하나 이상의 파라미터에 대한 위치 표시자로 사용가능
  - 단, 함수 리터럴에서 각 인자는 한 번씩만 나타나야함.
  - 예를 들어, \_ > 0은 값이 0보다 큰지 검사하는 함수를 매우 짧게 표기

```scala
scala> someNumbers.filter(_ > 0)
res9: List[Int] = List(5, 10)
```
- 밑줄은 쉽게 ```채워 넣어야할 빈칸```이라고 생각해도 됨
- 함수 리터럴 ```_ >``` 0의 좀 더 긴 표현방법은 ```x => x > 0```과 같음


- 밑줄을 인자의 위치 표시자로 사용할 때 컴파일러가 타입 정보를 못찾는 경우의 예
```scala
scala> val f = _ + _
<console>:4: error: missing parameter type for expanded
function ((x$1, x$2) => x$1.$plus(x$2))
val f = _ + _
        ˆ
```
- 이 경우에는 타입을 명시해주면 됨
```scala
scala> val f = (_: Int) + (_: Int)
f: (Int, Int) => Int = <function>
scala> f(5, 10)
res11: Int = 15
```
- ```_ + _```을 해석하면 인자를 2개 받는 함수의 리터럴임
- 여러 밑줄은 하나의 인자를 반복해서 사용하는게 아니라 여러 개의 인자를 의미
- 첫번째 밑줄은 첫 번째 인자, 두번째 밑줄은 두번째 인자

## 8.6 부분 적용 함수
- 전체 파라미터 목록을 밑줄로 바꿀 수 있음

```scala
someNumbers.foreach(println _)
```

```scala
someNumbers.foreach(x => println(x))
```

- 위에 것은 아래 것은 축약 형태
- 함수 이름과 밑줄 사이에는 공백이 있어야함!(안그럼 스칼라 컴파일러가 println_ 이라는 존재하지 않는 이름으로 해석할 수 있음)
- **apply** : 스칼라에서 함수를 호출하면서 필요한 어떤 인자를 전달하는 것을 함수를 해당 인자에 적용한다(apply)라고 말함.

```scala
scala> def sum(a: Int, b: Int, c: Int) = a + b + c
sum: (Int,Int,Int)Int
```
- 위와 같은 함수가 있다고 할때, 인자 1, 2, 3을 이 함수 sum에 적용하면 아래와 같다.

```scala
scala> sum(1, 2, 3)
res12: Int = 6
```

- **부분 적용 함수** : 함수에 필요한 인자를 전부 적용하지 않는 표현식
  - 인자를 아무것도 제공하지 않거나 일부만 제공

```scala
scala> val a = sum _
a: (Int, Int, Int) => Int = <function>
```
- 위와 같이 코드를 작성하면, 스칼라 컴파일러는 부분 적용 함수 표현식 sum \_ 에서 빠진 인자 3개를 받는 함수를 인스턴스화 함.
- 이 새로운 함수 값 a에 3개의 인자를 전달하면, 그 함수 값은 결국 전달받은 세 인자를 그대로 사용해 sum을 호출

```scala
scala> a(1, 2, 3)
res13: Int = 6
```

- 부분 적용함수의 다른 예
```scala
scala> val b = sum(1, _: Int, 3)
b: (Int) => Int = <function>
```
- 첫 번째와 마지막 인자는 sum에서 제공하지만 두 번째 인자는 제공하지 않음
- 하나의 인자만 빠져 있기 때문에 스칼라 컴파일러는 인자를 하나만 받는 apply 메소드가 들어있는 새로운 함수 클래스를 만듦
- 만들어진 함수에 하나의 인자를 전달해 수행하면 해당 함수의 apply 메소드는 전달한 인자 1, 3을 가지고 sum을 호출

```scala
scala> b(2)
res15: Int = 6
scala> b(5)
res16: Int = 9
```

- \_을 생략할 수 있는 경우는 foreach 처럼 함수가 필요한 시점뿐 다른 경우는 컴파일 오류를 냄

```scala
scala> val c = sum
<console>:5: error: missing arguments for method sum...
follow this method with `_' if you want to treat it as
   a partially applied function
       val c = sum
               ˆ
scala> val d = sum _
d: (Int, Int, Int) => Int = <function>
scala> d(10, 20, 30)
res17: Int = 60
```

## 8.7 클로저
- 함수 리터럴에서 전달 받은 인자 외에 다른 곳에서 정의한 변수를 참조 가능

```scala
(x: Int) => x + more  // how much more?
```
- more는 함수 리터럴에서 의미를 부여한 것이 아니기 때문에 자유 변수(free variable)이라 함
- 이와는 반대로 변수 x는 주어진 함수 문맥에서만 의미가 있으므로 바운드 변수(bound variable)이라고 함
- more라는 이름에 접근할 수 있으면 동일한 함수 리터럴이 이상 없이 동작함

```scala
scala> var more = 1
more: Int = 1
scala> val addMore = (x: Int) => x + more
addMore: (Int) => Int = <function>
scala> addMore(10)
res19: Int = 11
```

#### 클로저(Closure)
- 주어진 함수 리터럴로부터 실행 시점에 만들어낸 객체인 함수 값
- 닫힌 코드 조각(closed term) : ```(x: Int) => x + 1```
  - 자유 변수가 없는 함수 리터럴
- 열린 코드 조각(open term) : ```(x: Int) => x + more```
  - 자유 변수가 있는 함수 리터럴
- 실행 시점에 만들어내는 함수 값은 정의에 따라 자유 변수인 more를 포획해야 하는데 그렇게 만들어진 함수 값에는 포획한 more 변수에 대한 참조가 들어있기 때문에 클로저라 부름
- 열린 코드 조각 ```(x: Int) => x + more```을 닫는 행위의 최종 결과물이 클로저임

```scala
def makeIncreaser(more: Int) = (x: Int) => x + more
```
- 위 함수를 호출할 때마다 새로운 클로저가 생김
- 각 클로저는 생성 시점에 활성화되어 있던 more변수에 접근

```scala
scala> val inc1 = makeIncreaser(1)
inc1: (Int) => Int = <function> // 이게 하나의 클로저임
scala> val inc9999 = makeIncreaser(9999)
inc9999: (Int) => Int = <function>
```
- makeIncreaser(1)을 호출하면, 클로저가 하나 생기고 그 안에 more를 1로 바인딩함
- 마찬가지로 makeIncreaser(9999)를 호출하면 more에 9999가 들어있는 클로저를 반환함

```scala
scala> inc1(10)
res24: Int = 11
scala> inc9999(10)
res25: Int = 10009
```

## 8.8 특별한 형태의 함수 호출
#### 반복 파라미터
- 함수의 마지막 파라미터를 반본 가능하다고 지정할 수 있음
  - 이를 이용하면 길이가 변하는 인자 목록을 함수에 전달할 수 있음
  - 반복 가능 인자를 표기할 때 \*을 사용

```scala
scala> def echo(args: String*) =
         for (arg <- args) println(arg)
echo: (String*)Unit
```

```scala
scala> echo()
scala> echo("one")
one
scala> echo("hello", "world!")
hello
world!
```
- 함수 내부에서 반복 파라미터의 타입은 지정한 타입의 배열임
- 위의 echo 함수 내부에서 String*로 선언한 args의 타입은 실제로 Array[String]임

```scala
scala> val arr = Array("What's", "up", "doc?")
arr: Array[java.lang.String] = Array(What's, up, doc?)
scala> echo(arr)
<console>:7: error: type mismatch;
 found   : Array[java.lang.String]
 required: String
  echo(arr)
       ˆ
```
- 배열을 반복 인자로 전달하면 컴파일 오류 발생
  - 이 겅유 \_\* 기호를 추가 해야 함

```scala
scala> echo(arr: _*)
What's
up
doc?
```

#### 이름 붙인 인자
- 일반적은 함수 호출에서 인자는 함수 정의의 파라미터 순서와 맞아야함

```scala
def speed(distance: Float, time: Float): Float =
  distance / time
```
- 이름 붙인 인자를 이용해 호출하면 순서를 바꾸어 전달해도 호출의 의미가 변하지 않음

```scala
scala> speed(time = 10, distance = 100)
res30: Float = 10.0
```

#### 디폴트 인자 값
- 파라미터에 디폴트 값을 지정 가능
- 디폴트 값을 지정한 파라미터는 함수 호출 시 해당 인자를 생략 가능

```scala
def printTime2(out: java.io.PrintStream = Console.out,
               divisor: Int = 1) =
                 out.println("time = " + System.currentTimeMillis() / divisor)
```

- 직접 디폴트 값에 다른 값을 넣고 싶으면 다음과 같이 호출 하면 됨

```scala
printTime2(out = Console.err)
```

## 8.9 꼬리 재귀
- 계산한 어림값이 충분히 좋아질 때까지 추정을 반복하는 재귀 함수

```scala
def approximate(guess: Double): Double =
  if (isGoodEnough(guess)) guess
  else approximate(improve(guess))
```

- while 루프를 활용해서 속도 개선(?)
```scala
def approximateLoop(initialGuess: Double): Double = {
  var guess = initialGuess
  while (!isGoodEnough(guess))
    guess = improve(guess)
  guess
}
```
- 실제 수행 시간을 보면 둘다 거의 비슷
- 그 이유는 스칼라 컴파일러가 중요한 최적화를 적용하기 때문임
- approximate 함수처럼 마지막에 자신을 재귀 호출하는 경우를 **꼬리재귀(tail recursive)** 이라고 함
- 스칼라 컴파일러는 꼬리 재귀를 감지해 다음에 사용할 새로운 값과 함께 함수의 첫 부분으로 돌아가는 내용으로 변경
- 꼬리 재귀 함수는 재귀 호출마다 새로운 스택을 만들지 않고, 같은 스택 프레임을 재활용 함
- 꼬리 재귀 최적화를 하지 않으려면 스칼라 컴파일러에 ```-g:notailcalls``` 옵션을 주면 됨

- 꼬리 재귀 최적화는 메소드나 중첩 함수가 마지막 연산으로서 자신을 직접 호출하는 경우에만 이루어짐
