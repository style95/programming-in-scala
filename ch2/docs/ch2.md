# Chapter2. 스칼라 첫걸음

## 2.1 스칼라 인터프리터 사용법
- 스칼라를 설치하면 대화형 Shell을 사용가능

```scala
scala> 1 + 2
res127: Int = 3
```
- 계산 결과는 자동으로 만들어졌거나 사용자가 정의한 이름(위에서는 res127)
- 콜론과 결과의 타입(위에서는 Int)
- 사용자가 입력한 표현식을 계산에 얻은 결과 값(위에서는 3)


- Int 타입은 스칼라 패키지의 Int 클래스
  - 스칼라 패키지는 정보 은닉을 위한 메커니즘을 제공하고 global namespace를 분할해준다는 점에서 자바와 비슷
  - scala.Int : 자바의 int
  - scala.Boolean : 자바의 boolean
  - scala.Float : 자바의 float

위에 res 번호는 식별자로 나중에 다시 사용 가능

```scala
scala> res127 * 3
res130: Int = 9
```

## 2.1 변수를 정의해보자
스칼라 변수는 2종류
- val : 자바의 final 변수와 비슷. 초기화 하면 다시 할당 불가
- var : 자바에서 일반적인 변수. 계속 재할당 가능

```scala
scala> val msg = "Hello, World!
msg: String = Hello, World!
```
- "Hello, World!"라는 문자열의 이름으로 msg지정
- msg 타입은 java.lang.String. 스칼라에서는 문자열을 자바 String 클래스로 구현함
- val에 정의에 String이라고 지정해주지 않았는데 알아서 String으로 타입을 정해줌. 이것이 바로 ```타입 추론```이다.

다음 코드와 같이 직접 타입을 지정할 수도 있음
```scala
scala> val msg2: java.lang.String = "Hello again, world!"
msg2: String = Hello again, world!
```

위 코드에서 앞에 java.lang을 뺀 간단한 이름으로도 가능하다.

변수는 아래와 같이 원하는대로 사용가능
```scala
scala> println(msg)
Hello, World!
```

val로 정의한 msg는 재할당이 불가능하다
```scala
scala> msg = "Goodbye cruel world!"
<console>:180: error: reassignment to val
         msg = "Goodbye cruel world!"
             ^
```

var의 경우 재할당을 해서 계속 사용할 수 있다.

## 2.3 함수를 정의해보자
```scala
def max(x: Int, y: Int): Int = {
    if (x > y) x
    else y
}
max: (x: Int, y: Int)Int
```
- 함수 정의는 def로 시작
- 그다음 함수 이름(max), 그 뒤에 괄호안에 콤마로 구분한 파라미터 목록이 온다.
- 스칼라 컴파일러는 파라미터 타입을 추론하지 않기 때문에 반드시 파라미터의 타입을 지정해줘야함.
- 마지막에 max 함수의 결과타입을 지정해준다.
- 상단의 ```if else 구문```은 자바의 3항 연산자와 동일하다.


- 아무 파라미터도 받지 않고, 결과 타입이 없는 경우 스칼라에서는 Unit이라는 결과 타입을 리턴한다. 자바의 void타입과 비슷하다.

```scala
def greeting() = println("Hello World")
greeting: ()Unitd
```

## 2.4 스클립스토 작성하기(pass)

## 2.5 while 루프 돌고 if로 결정하자.
```scala
var i = 0
while (1 < args.length) {
  if (i != 0)
    print(" ")
  print(args(i))
  i += 1
}
println()
```

결과 화면
```
$ scala echoargs.scala Scala is even more fun
Scala is even more fun
```

참고 : 76페이지 참고 내용처럼 이 예제는 바람직한 스칼라 프로그램은 아님

## 2.6 foreach와 for를 사용해 이터레이션해보자
- 이전에 보았던 while 루프를 사용해 작성한 프로그램은 imperative(명령행)) 스타일임
- 함수형 언어의 주요 특성 중 하나는 함수가 1급 계층 요소라는 것
- 명령행 인자를 모두 다 출력하는 다른 방법은 아래와 같다.

```scala
args.foreach(arg => println(arg))
```
- 만일 명확한 것보다 간결한 것을 바란다면, 스칼라에서 제공하는 축약형을 사용가능
- 함수 리터럴이 인자를 하나만 받는 문장의 경우 해당 인자에 이름을 붙일 필요가 없다.(부분 적용 함수라고 함)

```scala
args.foreach(println)
```

스칼라에서는 명령형 for에 대한 함수형 친척을 사용가능
```scala
for (arg <- args)
  println(arg)
```
위에서 arg는 val이름이므로 arg를 재할당할 수 없다.
