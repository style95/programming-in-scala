# 스칼라 두 번째 걸음

## 7단계: 배열에 타입 파라미터를 지정해보자

스칼라에서 객체를 인스턴스화할 때, 값과 타입을 파라미터로 넘길 수 있다.

파라미터화: 인스턴스를 생성할 때, 그 인스턴스를 설정(configure) 한다는 뜻이다.

값 파리미터화

```
val big = new java.math.BigInteger("12345")
big: java.math.BigInteger = 12345
```

타입 파라미터화
```
val greetStrings = new Array[String](3)
greetStrings(0) = "Hello"
greetStrings(1) = ", "
greetStrings(2) = "world\n"

for (i <- 0 to 2)
  print(greetStrings(i))
```

명시적인 배열 선언

```
val greetStrings: Array[String] = new Array[String](3)
```


val로 변수를 선언했을 때, 변수 자체는 재할당이 불가능하지만,
그 변수가 가리키는 객체는 변경 가능하다.
따라서 배열은 mutable 하다.

greetStrings에 새로운 배열을 할당할 수 없음

```
scala> greetStrings = new Array[Int](3)
<console>:12: error: reassignment to val
       greetStrings = new Array[Int](3)
                    ^
```

메소드가 파라미터를 하나만 요구하는 경우, 점(.)과 괄호 없이 호출할 수 있다.

0 to 2의 실제 의미

```
(0).to(2)
```

호출 대상 객체를 명시적으로 지정할때만 이런 문법을 사용할 수 있음

```
println 10 (x)
Console println 10 (o)
```

* 배열을 [] 대신 ()로 접근하는 이유

스칼라에서 변수 뒤에 하나 이상의 값을 괄호로 둘러싸서 호출하면,
apply라는 메소드를 호출하는 것으로 바뀜
(해당 객체에 apply 함수가 있어야함)

```
greetStrings(i) -> greetStrings.apply(i)
```

마찬가지로 괄호로 둘러싼 인자들이 있는 표현식에 할당을 하면,
update 메소드를 호출함

```
greetStrings(0) = "Hello" -> greetStrings.update(0, "Hello")
```

즉, 배열의 사용법은 특별한 케이스가 아니고, 일반적인 규칙에 따른 것임
따라서 자바의 원시타입(int, boolean 등)과는 다르게, 스칼라는 예외 케이스를 기억할 필요가 없음


스칼라의 배열 만들기 및 초기화

```
val numNames = Array("zero", "one", "two")
```

실제로는 apply라는 이름의 팩토리 메소드가 호출되며,
apply 메소드는 임의 개수의 인자를 받을 수 있으며,
Array의 동반객체(companion object)에 정의되어 있다.

```
Array.apply(1,2,3)
res8: Array[Int] = Array(1, 2, 3)
```


## 8단계: 리스트를 사용해보자

배열은 변경 가능한 시퀀스이고, 리스트는 변경 불가능한 시퀀스이다.
변경이 불가능하다는 점에서 scala.List 는 java.util.List와 다르다.

```
val oneTwoThree = List(1,2,3)
```

List는 변경 불가능 하기에, 리스트의 내용을 변경하는 것처럼 보이지만,
실제로는 새로운 리스트를 만들어 반환한다.

```
scala> oneTwoThree(0)
res9: Int = 1

scala> oneTwoThree(0) = 2
<console>:13: error: value update is not a member of List[Int]
       oneTwoThree(0) = 2
```

::: 메소드는 두 리트스를 이어 붙인다.

```
val oneTwo = List(1,2)
val threeFour = List(3,4)
val oneTwoThreeFour = oneTwo ::: threeFour

scala> println(oneTwo + " and " + threeFour + " were not mutated.")
List(1, 2) and List(3, 4) were not mutated.

scala> println(oneTwoThreeFour)
List(1, 2, 3, 4)
```

:: 콘즈(cons) 메소드
리스트의 맨 앞에 새원소를 추가한 리스트를 반환

```
val twoThree = List(2,3)
val newOneTwoThree = 1 :: twoThree
newOneTwoThree: List[Int] = List(1, 2, 3)
```

일반적인 연산자는 왼쪽 피연산자의 메소드를 호출하지만,
콜론(:)으로 끝나는 경우 오른쪽 피연산자의 메소드를 호출한다.

연산자 결합 법칙
```
a * b -> a.*(b)

a :: b -> b.::(a)
```

빈 리스트 Nil
```
val nilList = 1 :: 2 :: 3 :: Nil
println(nilList)
List(1, 2, 3)
```

**88장 표 3.1 참고**

## 9단계: 튜플을 사용해보자

튜플은 리스트와 마찬가지로 변경 불가능하지만, 각기 다른 타입의 원소를 넣을 수 있다.

```
val pair = (99, "Luftbaloons")
println(pair._1)
println(pair._2)
```

튜플의 실제 타입은 내부에 들어있는 원소의 개수와, 각각의 타입에 따라 바뀐다.

튜플에서 ()를 통해 원소에 접근하지 못하는 이유는,
apply메소드는 항상 동일한 타입의 객체를 반환하는 반면,
튜플의 경우는 원소마다 타입이 다르기 때문

_N인덱스는 _0이 아닌 _1부터 시작

## 10단계: 집합과 맵을 써보자

스칼라에서는 배열은 항상 변경 가능, 리스트는 항상 변경 불가능
집합과 맵은 변경 가능한 것과 불가능한 것을 모두 제공함

scala.collection.Set 트레이트를 상속하여
scala.collection.immutable.Set과 scala.collection.mutable.Set 트레이트가 만들어짐

따라서 이름은 모두 Set이지만, 완전한 이름은 다르다.

```
var jetSet = Set("Boeing", "Airbus") // val로 정의할 경우 에러 발생
jetSet += "Lear"
println(jetSet.contains("Cessna"))
```

변경불가능한 Set가 기본 Set이며, 변경 불가능한 Set는 += 메소드를 제공하지 않는다.
따라서 ```jetSet += "Lear"```는 사실은 ```jetSet = jetSet + "Lear"```을 줄인 것이다.


```
import scala.collection.mutable.Set

val movieSet = Set("Hitch", "Poltergeist") // val로 정의할 경우 에러 발생
movieSet += "Shark"
println(movieSet)
```

변경 가능한 Set은 += 메소드를 제공하며, Set에 "Shark"를 추가하게 된다.
따라서 다음과 같이 쓸수도 있다.

```
movieSet.+=("Shark")
```


마찬가지로 Map도 변경 가능한 것과 불가능한 것이 있다.

```
import scala.collection.mutable.Map
val treasureMap = Map[Int, String]()
treasureMap += (1 -> "go to island.")
treasureMap += (2 -> "Find big X on ground.")
treasureMap += (3 -> "Dig.")
println(treasureMap(2))
```

```1 -> "go to island"``` 같은 것은 다음과 같이 바뀐다
```(1).->("go to island")```

스칼라에서 -> 메소드를 호출하면, 해당 객체를 키로 하고 인자로 받은 객체를 값으로 하는
원소 2개인 튜플을 만든다.

```
scala> 1 -> "hello"
res31: (Int, String) = (1,hello)
```

위의 Map 예제에서는 만들어진 원소 2개인 튜플을 맵 객체의 += 메소드에 넘긴 것이다.

## 11단계: 함수형 스타일을 인식하는 법을 배우자

자바버전
```
def printArgs(args: Array[String]): Unit = {
  var i =0
  while (i <args.length) {
    println(args(i))
    i +=1
  }
}
```

스칼라버전
```
def printArgs(args: Array[String]): Unit = {
  for (arg <- args)
    println(arg)    
}
```

스칼라버전2
```
def printArgs(args: Array[String]): Unit = {
  args.foreach(println)
}
```

더 명확하고 간결하며 오류 가능성이 낮다.
위 예제에서는 printArgs는 표준 출력 스트림에 글자를 찍는 부수효과를 가진다.


```
def formatArgs(args: Array[String]) = args.mkString("\n")
```

mkString은 interable 컬렉션(배열, 리스트, 집합, 맵)에서 호출 가능하며,
각 원소에 대해 toString을 호출해서 얻은 문자열 사이에 인자로 넘긴 문자열을 끼워 넣은
문자열을 반환한다.

이런 식으로 부수효과를 최소화하는 것이 좋다.

예를 들어,
위에서 printArgs의 경우, 세 가지 중 어느 하나라도 테스트 하려면,
println을 수정해서 인자로 들어온 출력을 원하는 값과 비교하도록 바꿔야 한다.

반면 formatArgs는 아래와 같이 테스트할 수 있다.

```
val res = formatArgs(Array("zero","one","two"))
assert(res == "zero\none\ntwo")
```

스칼라 프로그래머의 균형 잡힌 태도
val, 변경 불가능한 객체, 부수효과가 없는 메소드로 먼저 개발
그리고 var, 변경 가능한 객체, 부수효과가 꼭 필요한 경우에만 사용

## 12단계: 파일의 내용을 줄 단위로 읽자

```
import scala.io.Source
if (args.length >0) {
  for(line <- Source.fromFile(args(0)).getLines())
    println(line.length + " " + line)
}
else
  Console.err.println("Please enter filename")
```

```
style95-iMac:~ Naver$ scala test.scala test.scala
22 import scala.io.Source
21 if (args.length >0) {
50   for(line <- Source.fromFile(args(0)).getLines())
37     println(line.length + " " + line)
1 }
4 else
46   Console.err.println("Please enter filename")
```

이것을 오른쪽 정렬과 파이프 문자를 추가하고 싶을 때,

```
import scala.io.Source

def widthOfLength(s: String) = s.length.toString.length

if (args.length >0) {
  val lines = Source.fromFile(args(0)).getLines().toList
  val longestLine = lines.reduceLeft(
    (a, b) => if(a.length > b.length) a else b
    )
  val maxWidth = widthOfLength(longestLine)
  for(line <- lines) {
    val numSpaces = maxWidth - widthOfLength(line)
    val padding = " " * numSpaces
    println(padding + line.length + " | " + line)
  }
}
else
  Console.err.println("Please enter filename")
```

이터레이터는 모두 다 사용하고 나면 더이상 이터레이션 할 수 없기에 변수에 할당

reduceLeft 메소드는 전달받은 lines의 첫 두원소에 대해 호출하고,
그 호출 결과와 lines의 다음 원소에 대해 또 전달받은 함수를 호출하며,
이를 전체 리스트 원소에 대해 반복한다.



결과
```
style95-iMac:~ Naver$ scala test.scala test.scala
22 | import scala.io.Source
 0 |
55 | def widthOfLength(s: String) = s.length.toString.length
 0 |
21 | if (args.length >0) {
56 |   val lines = Source.fromFile(args(0)).getLines().toList
37 |   val longestLine = lines.reduceLeft(
46 |     (a, b) => if(a.length > b.length) a else b
 5 |     )
43 |   val maxWidth = widthOfLength(longestLine)
22 |   for(line <- lines) {
50 |     val numSpaces = maxWidth - widthOfLength(line)
33 |     val padding = " " * numSpaces
49 |     println(padding + line.length + " | " + line)
 3 |   }
 1 | }
 4 | else
46 |   Console.err.println("Please enter filename")
```


문자열 * 숫자
```
scala> " " * 3
res0: String = "   "
scala> "Hello World " * 3
res1: String = "Hello World Hello World Hello World "
```
