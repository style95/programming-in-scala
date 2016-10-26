# 기본 타입과 연산
## 기본 타입

* 정수적인 타입: Byte, Short, Int, Long, Char
* 수 타입: 정수적인 타입 + Float, Double

String을 제외하면 모두 scala 패키지의 멤버
자동으로 import됨

## 리터럴

상수 값을 코드에 직접 적는 방법

#### 정수 리터럴

정수 리터럴은 Int, Long, Short, Byte에 사용
10진, 16진, 8진 리터럴이 있음

정수 리터럴의 시작 부분이 진법을 결정

1. 0x나 0X로 시작하면 16진수
각 자리에 0~9, A~F 까지의 문자를 사용

```scala
scala> val hex = 0x00ff
hex: Int = 255
scala> hex
res0: Int = 255
```

진법과 상관 없이, 스칼라는 항상 10을 밑으로 하는 정수를 출력
(0x00ff가 255로 변환됨)

2. 0으로 시작하면 8진수
각 자리에 0~7까지의 숫자만 사용

```scala
scala> val oct = 035
<console>:1: error: Decimal integer literals may not have a leading zero. (Octal syntax is obsolete.)
val oct = 035
```

3. 0으로 시작하지 않고, 추가 장식이 없으면 10진수

4. 정수 리터럴이 l이나 L로 끝나면 Long

```scala
scala> val prog = 0XCAFEBABEL
prog: Long = 3405691582
```

5. Int 리터럴을 Short나 Byte 변수에 할당하면 해당 타입으로 인식

```scala
scala> val little: Short = 367
little: Short = 367

scala> val littler: Byte = 38
littler: Byte = 38

scala> val littler: Byte = 367
<console>:11: error: type mismatch;
 found   : Int(367)
 required: Byte
       val littler: Byte = 367
                           ^
```

#### 부동소수점 리터럴

```scala
scala> val big = 1.2345
big: Double = 1.2345

scala> val bigger = 1.2345e1 // 지수 부분은 10의 지수부 제곱을 곱한다는 의미
bigger: Double = 12.345      // 1.2345 x 10의 1제곱을 의미

scala> val biggerStill = 123E45 // 123 x 10의 45제곱
biggerStill: Double = 1.23E47   // 1.23 x 10의 47제곱
```


```scala
scala> val little = 1.2345F   // Float 형임을 명시
little: Float = 1.2345

scala> val littleBigger = 3e5f  // 3 x 10의 5제곱이면서 Float 형임을 명시
littleBigger: Float = 300000.0

scala> val notherDouble = 3e5   // 기본적으로는 Double형
notherDouble: Double = 300000.0

scala> val yetAnother = 3e5D    // D로 Double형임을 명시
yetAnother: Double = 300000.0
```

#### 문자 리터럴

```scala
scala> val a = 'A'
a: Char = A

scala> val c = '\101' // 8진수를 이용한 문자 표현 (deprecated)
warning: there was one deprecation warning; re-run with -deprecation for details
c: Char = A

scala> val d = '\u0041' // 16진수를 이용한 문자 표현
d: Char = A

scala> val f = '\u0044'
f: Char = D

scala> val B\u0041\u0044 = 1  // 식별자 이름에 유니코드 넣기
BAD: Int = 1

scala> val backslash = '\\'   // backslash를 esacping 하는 방법
backslash: Char = \
```

#### 문자열 리터럴

큰 따옴표(")로 둘러싼 문자들

Raw 문자열: 큰따옴표 3개(""")로 사용, 개행문자, 따옴표, 큰따옴표, 특수문자 등 큰따옴표 3개를 제외한 모든 문자를 넣을 수 있음

```scala
scala> val hello = "hello"
hello: String = hello

scala> val esacpes = "\\\"\'"
esacpes: String = \"'

scala> println("""Welcome to Ultamix 3000.
     |        Type "HELP" for help.""")
Welcome to Ultamix 3000.
       Type "HELP" for help.

scala> println("""Welcome to Ultamix 3000.
     |        |Type "HELP" for help.""")
Welcome to Ultamix 3000.
Type "HELP" for help.
```

#### 심볼 리터럴

작은 따옴표 뒤에 식별자가 옴: 'ident처럼 사용
알파벳과 숫자를 혼합한 식별자라면 무엇이든 가능

scala.Symbol 클래스에 매핑

```'symbol```을
```Symbol("symbol")``` 이라는 팩토리 메소드 호출로 바꿈


 ex) 데이터베이스의 레코드를 변경하는 메소드를 정의하고 싶은 경우

```scala
def updateRecordByName(r: Symbol, value: Any) {

}
```

이 메소드는 레코드 필드의 이름을 지정하는 심볼과 레코드에서 그 필드에 새로 들어갈 값을 인자로 받는다.

동적으로 타입을 정하는 언어라면, 선언하지 않은 필드 식별자를 이 메소드에 전달에 연산을 수행할 수 있었을 것임
하지만 스칼라에서는 이런 코드를 컴파일 할 수 없고, 이런 경우, Symbol을 쓴다.

```scala
scala> def updateRecordByName(r: Symbol, value: Any) {
     |
     | }
updateRecordByName: (r: Symbol, value: Any)Unit

scala> updateRecordByName(favoriteAlbum, "OK Computer")
<console>:13: error: not found: value favoriteAlbum
       updateRecordByName(favoriteAlbum, "OK Computer")
                          ^

scala> updateRecordByName('favoriteAlbum, "OK Computer")
```

심볼의 이름을 찾는 것 외에 심볼로 할 수 있는 일은 그리 많지 않음

```scala
scala> val s = 'aSymbol
s: Symbol = 'aSymbol

scala> s.name
res8: String = aSymbol
```

심볼을 인턴(intern)하기에, 만약 같은 심볼 리터럴을 두번 사용하면, 두 표현식 모두 완전히 동일한 Symbol 객체를 참조함

#### 불리언 리터럴

Boolean 타입에는 ```true```와 ```false``` 리터럴이 있음

## 연산자는 메소드다

```scala
scala> val sum = 1 + 2
sum: Int = 3

scala> val sumMore = (1).+(2)   // 명시적인 호출 법
sumMore: Int = 3

scala> val longSum = 1 + 2L     // Int에는 +가 오버로드 되어 있음
longSum: Long = 3
```

연산자 표기법은 어떤 메소드에도 적용가능
```+```는 중위 연산자임

```scala
scala> val s = "Hello World!"
s: String = Hello World!

scala> s indexOf 'o'  // indexOf 메소드는 문자열 안에서 인자로 받은 문자가 위치한 최초의 위치를 반환, 없으면 -1 반환
res10: Int = 4

scala> s indexOf ('o', 5) // 인자가 2개 이상이면 괄호로 묶어야함
res11: Int = 7
```

모든 메소드는 연산자가 될 수 있음
프로그래머가 메소드를 사용하는 방법에 따라 결정됨

```s.indexOf('o')``` 라고 쓰면 연산자가 아니지만, ```s indexOf 'o'``` 라고 쓰면 연산자 표기법을 썻으므로
연산자 이다.

```중위(infix)``` 연산자라는 말은 ```7 + 2```처럼 연산자가 객체와 파라미터 사이에 위치한다는 의미임

전위(prefix)나 후위(postfix) 연산자도 있으며, 이들은 단항(unary) 연산자임

전위 연산자: ```-2.0, !found, ~0xFF``` 등

전위 연산자도 중위 연산자와 마찬가지로 메소드 호출을 간략하게 적는 방법임
하지만 이 경우에는 메소드 기호 앞에 ```unary_```를 붙임

```scala
scala> -2.0
res12: Double = -2.0

scala> (2.0).unary_-
res13: Double = -2.0
```

전위 연산자로 쓰일 수 있는 식별자는 ```+, -, !, ~``` 네 가지뿐임

후위 연산자는 인자를 취하지 않는 메소드를 '.'이나 괄호 없이 호출하는 경우임

스칼라에서는 메소드 호출 시, 빈 괄호를 생략할 수 있음
관례상 메소드에 부수효과가 있다면 괄호를 넣고, 그렇지 않다면 괄호를 사용하지 않는다.

```scala
scala> val s = "Hello World!"
s: String = Hello World!

scala> s.toLowerCase
res14: String = hello world!

scala> s toLowerCase
warning: there was one feature warning; re-run with -feature for details
res15: String = hello world!
```

scala.language.postfixOps을 import 해서 명시적으로 후위 연산자 사용을 활성화하는 것을 권장

```scala
scala> import scala.language.postfixOps
import scala.language.postfixOps

scala> s toLowerCase
res16: String = hello world!
```


## 산술 연산

모든 수 타입에 대해 +, -, *, /, %를 중위 연산자로 사용해 계산할 수 있음

%로 구할 수 있는 부동소수점 나머지는 IEEE 754 표준과는 다름
IEEE 754 표준에서는 나머지 계산시 반올림 나눗셈을 사용
IEEE 754 나머지가 정말 필요하다면, 다음과 같이 사용 가능

```scala
scala> math.IEEEremainder(11.0, 4.0)
res17: Double = -1.0

scala> 11.0 % 4.0
res18: Double = 3.0
```

수타입에 대해서는 단항 전위 연산자인 +(unary_+)와 -(unary_-) 메소드를제공
수가 음수인지 양수인지를 표시

```scala
scala> val neg = 1 + -3
neg: Int = -2

scala> val y = +3
y: Int = 3

scala> -neg
res19: Int = 2
```

## 관계 및 논리 연산

수 타입을 크다(>), 작다(<), 크거나 같다(>=), 작거나 같다(<=)라는 관계 연산자를 사용해 비교 가능하다.
각 결과는 Boolean 값을 결과로 출력
단항 ! 연산자(unary_!)메소드를 사용해 Boolean 값의 역을 취할 수 있다.

```scala
scala> 1 > 2
res16: Boolean = false
scala> 1 < 2
res17: Boolean = true
scala> 1.0 <= 1.0
res18: Boolean = true
scala> 3.5f >= 3.6f
res19: Boolean = false
scala> 'a' >= 'A'
res20: Boolean = true
scala> val thisIsBoring = !true
thisIsBoring: Boolean = false
scala> !thisIsBoring
res21: Boolean = true
```

논리 연산으로는 논리곱(logical-and &&), 논리합(logical-or ||)가 있음
각각 두 Boolean 피연산자를 취하며 Boolean 값을 출력함

```scala
scala> val toBe = true
toBe: Boolean = true
scala> val question = toBe || !toBe
question: Boolean = true
scala> val paradox = toBe && !toBe
paradox: Boolean = false
```

논리곱과 논리합 연산자는 자바와 마찬가지로 쇼트 서킷(short circuit) 연산임
결과를 결정하기 위해 필요한 부분만 값을 계산

```scala
scala> def salt() = { println("salt"); false }
salt: ()Boolean
scala> def pepper() = { println("pepper"); true }
pepper: ()Boolean
scala> pepper() && salt()
pepper
salt
res22: Boolean = false
scala> salt() && pepper()
salt
res23: Boolean = false
```

첫 &&표현식은 pepper와 salt를 모두 후출,
두번째 &&에는 salt만 호출

스칼라 메소드에는 인자 계산을 밀는 기능이 있음
심지어 사용할 필요가 없으면 인자를 전혀 계산하지 않음
이런 기능을 이름에 의한 호출(call by name) 파라미러타 부르면 9.5절에서 설명 예정

## 비트 연산

비트 연산자는 비트곱(bitwise-and &), 비트합(bitwise-or |), 비트 배타합(bitwise-xor ^)이 있음
단항 비트연산자(~, unary_~ 메소드)는 피 연산자의 각 비트의 0과 1을 반대로 바꿈

```scala
scala> 1 & 2      // 0001 & 0010
res24: Int = 0  
scala> 1 | 2      // 0001 | 0010
res25: Int = 3
scala> 1 ˆ 3      // 0001 | 0011
res26: Int = 2
scala> ~1         // ~(0001) -> 11111111111111111111111111111110 이라는 2진수 , -2
res27: Int = -2
```

스칼라의 정수 타입은 세가지 시프트(shift) 메소드를 제공

왼쪽 시프트(<<), 오른쪽 시프트(>>), 부호가 없는 오른쪽 시프트(>>>)

```scala
scala> -1 >> 31   // 11111111111111111111111111111111 >> 31 이며, 왼쪽에 부호인 1을 채워 넣음
res28: Int = -1
scala> -1 >>> 31  // 마찬가지이지만 여기서는 부호1 대신 0을 채워 넣음, 따라서 1
res29: Int = 1
scala> 1 << 2     // 00000000000000000000000000000100 부호 0을 채워넣음
res30: Int = 4
```

## 객체 동일성

두 객체가 같은지 비교할때, ==, 같지 않은지 비교할 때, != 사용

```scala
scala> 1 == 2
res31: Boolean = false
scala> 1 != 2
res32: Boolean = true
scala> 2 == 2
res33: Boolean = true
```

모든 객체에 적용할 수 있으며, 리스트의 비교에 사용 가능

```scala
scala> List(1, 2, 3) == List(1, 2, 3)
res34: Boolean = true
scala> List(1, 2, 3) == List(4, 5, 6)
res35: Boolean = false
```

서로 각기 다른 타입도 비교 가능

```scala
scala> 1 == 1.0
res36: Boolean = true
scala> List(1, 2, 3) == "hello"
res37: Boolean = false
```

객체를 null과 비교하거나, 역으로 null을 객체와 비교할 수도 있음

```scala
scala> List(1, 2, 3) == null
res38: Boolean = false
scala> null == List(1, 2, 3)
res39: Boolean = false
```

먼저 좌항이 null인지 검사하고, null이 아니라면, 해당 객체의 equals 메소드를 호출

실제 어떤 비교를 수행할지는, 왼쪽 인자의 타입에 따라 달라짐
자동으로 null을 체크하며, 직접 null을 검사할 필요가 없음

```scala
scala> ("he"+"llo") == "hello"
res24: Boolean = true
```

자바에서 == 는 원시 타입의 경우 값을 비교, 참조타입의 경우 참조가 같은지를 비교함
스칼라에서 참조가 같은지를 비교하는 메소드는 eq, ne 메소드 임


## 연산자 우선순위와 결합 법칙

표현식에서 어떤 부분을 더 먼저 실행할 지를 결정할 때, 연산자 우선순위(precedence)를 사용함

```scala
scala> 2 + 2 * 7
res25: Int = 16

scala> (2 + 2) * 7
res26: Int = 28
```

스칼라는 메소드의 첫 글자를 보고 우선순위를 결정
(한가지 예외가 있음)

*는 + 보다 우선순위가 높음,
***도 +++보다 우선순위가 높음

| 표5.3 연산자 우선순위 |
| ----------------- |
| * / % |
| + - |
| : |
| =! |
| < > |
| & |
| ^ |
| &#124; |
|(모든 문자) |
| (모든 할당 연산자) |

```scala
scala> 2 << 2 + 2   // 2 << (2 + 2)
res27: Int = 32
```

한가지 예외는 할당 연산자, 즉 등호로 끝나는 연산자의 경우(<=, >=, ==, != 가 아닌 경우)
다른 모든 연산자보다 우선순위가 낮음

x *= y + 1 // x *= (y + 1)

*가 + 보다 우선순위가 높지만, *=를 할당 연산자로 분류해서 +보다 우선순위를 낮게 부여한다.

연산자의 결합법칙: 우선순위가 같은 연산자가 표현식에 나란히 오는 경우
스칼라는 마지막 글자를 기준으로 결합 법칙을 정함

:의 경우 오른쪽 피연산자를 응답 대상 객체로, 왼쪽 피연산자를 인자로 호출

```scala
1 :: twoThree // twoThree.::(1)
```

연산자 결합 법칙과 관계 없이, 각 연산자의 피연산자를 계산할 때는, 항상 왼쪽을 오른쪽 보다 먼저 계산

```scala
a ::: b ->  { val x = a; b.:::(x)}
```

메소드 이름이 ':'으로 끝나면 오른쪽부터 왼쪽으로 짝을 지어 나가고,
':'이 아닌 글자로 끝나면 왼쪽에서 오른쪽으로 짝을 지어 나감

```scala
a ::: b ::: c -> a ::: (b ::: c)
a * b * c -> (a * b) * c
```

괄호를 통해 명확히 우선순위를 표현하는 게 좋음

## 풍부한 래퍼
스칼라의 기본타입에 대해 호출할 수 있는, 암시적 변환이라는 기법을 통해 사용가능한 메소드가 있음

기본 타입에 대해 풍부한 래퍼가 있어서 추가 메소드를 제공함

| 코드 | 결과 |
|-----|----|
|0 max 5| 5|
|0 min 5 |0|
|-2.7 abs |2.7|
|-2.7 round |-3L|
|1.5 isInfinity |false|
|(1.0 / 0) isInfinity |true|
|4 to 6 |Range(4, 5, 6)|
|"bob" capitalize |"Bob"|
|"robert" drop 2 |"bert"|



| 기본 타입 | 풍부한 래퍼 |
| ------- | -------- |
|Byte |scala.runtime.RichByte|
|Short |scala.runtime.RichShort|
|Int |scala.runtime.RichInt|
|Char |scala.runtime.RichChar|
|Float |scala.runtime.RichFloat|
|Double |scala.runtime.RichDouble|
|Boolean |scala.runtime.RichBoolean|
|String |scala.collection.immutable.StringOps|
