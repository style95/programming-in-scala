# 6장. 함수형 객체

이번장은 변경 가능한 상태를 전혀 갖지 않는 함수형 객체를 예제로 다룸

## 6.1 분수 클래스 명세
- 일반적으로 우리가 아는 분수의 연산을 제공하는 클래스

## 6.2 Rational 생성
- Rational 객체 설계
  - 변경 불가능한 객체임 => 인스턴스에 필요한 정보를 생성 시점에 제공

```scala
class Rational(n: Int, d: Int)
```
- 클래스 파라미터 : 클래스 뒤에 오는 n, d 식별자

> 변경 불가 객체의 장단점 비교
> - 장점
>   - 변경 불가능한 객체는 시간에 다라 변하는 상태 공간을 갖지 않기 때문에, 변경 가능 객체보다 추론이 쉬움
>   - 변경 불가 객체는 전달을 비교적 자유롭게 할 수 있음
>   - 두 스레드가 동시에 객체에 접근하는 경우라고 해도, 변경 불가 객체는 말 그대로 상태를 바꿀 수 없기 때문에 문제가 없음
>   - 변경 불가 객체는 안전한 해시 테이블 키임
> - 단점
>   - 상태를 변경하면 간단할 수도 있는데 거대한 객체 그래프(메모리에서 객체들의 참조 관계)를 복사 해야하는 문제 발생

- 스칼라 컴파일러는 아래의 코드를 주 생성자에 알아서 넣어줌
  - 클래스 내부에 있으면서 필드 혹은 메소드 정의에 들어있지 않는 코드를...

```scala
class Rational(n: Int, d: Int) {
    println("Created "+ n +"/"+ d)
}
```

## 6.3 toString 메소드 다시 구현하기
```scala
class Rational(n: Int, d: Int) {
    override def toString = n +"/"+ d
}
```

## 6.4 전제 조건 확인
- 분수의 분모는 0이 될 수 없음
- 그러나 주 생성자에 분모에 0을 전달할 수 있음
- 이러한 문제는 precondition(전제 조건)을 넣는 방법을 해결 가능
  - 전제 조건 : 메소드나 생성자가 전달받은 값에 대한 제약
  - 요구 조건 : 호출하는 이가 이를 지켜야함
  - 이러한 기능을 require문을 통해 만들 수 있음

```scala
class Rational(n: Int, d: Int) {
  require(d != 0)
  override def toString = n +"/"+ d
}
```
- require가 참이면 정상적으로 동작
- 거짓이면 IllegalArgumentException 예외 발생

## 6.5 필드 추가
- 변경 불가능한 객체로 유지해야 하는 제약이 있는 것을 생각해야됨
- 덧셈 기능 추가
  - add 메소드가 객체 자체의 값을 변경해 인자를 더하면 안되고 더한 결과를 담는 새로운 Rational 객체를 생성해 반환해야함

```scala
class Rational(n: Int, d: Int) { // This won’t compile
    require(d != 0)
    override def toString = n +"/"+ d
    def add(that: Rational): Rational =
      new Rational(n * that.d + that.n * d, d * that.d)
}
```
- 위와 같이 작성을 하면 될거 같지만 실제로는 컴파일 에러가 남

```bash
<console>:11: error: value d is not a member of Rational
             new Rational(n * that.d + that.n * d, d * that.d)
                                   ˆ
<console>:11: error: value d is not a member of Rational
             new Rational(n * that.d + that.n * d, d * that.d)
```

- add메소드의 호출 대상 객체와는 다른 Rational 객체에 접근했기 때문에 문제 발생
  - 다른 Rational 객체에 분모, 분자 값에 접근하기 위해서는 값들을 필드로 만들어야함(아래의 코드처럼)

```scala
class Rational(n: Int, d: Int) {
    require(d != 0)
    val numer: Int = n
    val denom: Int = d
    override def toString = numer +"/"+ denom
    def add(that: Rational): Rational =
      new Rational(
        numer * that.denom + that.numer * denom,
        denom * that.denom
      )
}
```

## 6.6 자기 참조
- 자기 참조(self reference) : 현재 실행 중인 메소드의 호출 대상 인스턴스에 대한 참조
- 아래의 예제는 this를 빼도 그냥 써도 정상 동작

```scala
def lessThan(that: Rational) =
    this.numer * that.denom < that.numer * this.denom
```

- 아래의 예제는 this 생략 불가(함수 호출을 위한 첫번째 this는 생략 가능)
```scala
def max(that: Rational) =
    if (this.lessThan(that)) that else this
```

## 6.7 보조 생성자
- 스칼라에서는 주생성자가 아닌 다른 생성자를 보조 생성자(auxiliary constructor)라고 함
- 분모가 1인 분수의 경우 분자만을 인자로 받는 생성자의 예

```scala
class Rational(n: Int, d: Int) {
  require(d != 0)
  val numer: Int = n
  val denom: Int = d
  def this(n: Int) = this(n, 1) // auxiliary constructor
  override def toString = numer +"/"+ denom
  def add(that: Rational): Rational =
    new Rational(
      numer * that.denom + that.numer * denom,
      denom * that.denom
    )
}
```
- 보조 생성자는 this 키워드 사용
- 모든 보조 생성자는 반드시 같은 클래스에 속한 다른 생성자를 호출하는 코드로 시작해야함. 즉 첫 구문은 this(...)이어야 함. 위 예제는 주 생성자를 호출.
  - 이러한 규칙은 스칼라의 모든 생성자 호출을 거슬러 올라가면 결국 주 생성자를 호출하게 만드는 효과가 있음. 즉 주생성자는 클래스의 유일한 진입점임

## 6.8 비공개 필드와 메소드
- 약분을 위한 최대공약수 기능 추가

```scala
class Rational(n: Int, d: Int) {
  require(d != 0)
  private val g = gcd(n.abs, d.abs)
  val numer = n / g
  val denom = d / g
  def this(n: Int) = this(n, 1)
  def add(that: Rational): Rational =
    new Rational(
      numer * that.denom + that.numer * denom,
      denom * that.denom
    )
  override def toString = numer +"/"+ denom
  private def gcd(a: Int, b: Int): Int = if (b == 0) a else gcd(b, a % b)
}
```

## 6.9 연산자 정의
- 연사자를 수학 기호로 변환

```scala
class Rational(n: Int, d: Int) {
  require(d != 0)
  private val g = gcd(n.abs, d.abs)
  val numer = n / g
  val denom = d / g
  def this(n: Int) = this(n, 1)
  def + (that: Rational): Rational =
    new Rational(
      numer * that.denom + that.numer * denom,
      denom * that.denom
    )
  def * (that: Rational): Rational =
    new Rational(numer * that.numer, denom * that.denom)
  override def toString = numer +"/"+ denom
  private def gcd(a: Int, b: Int): Int = if (b == 0) a else gcd(b, a % b)
}
```
- 연산자 우선 순위가 저절로 되어 있음(왜지?)

## 6.10 스칼라의 식별자
- 스칼라에서 식별자 만드는 방법
  - 영숫자 식별자(alphanumeric identifier)
    - 문자나 밑줄로 시작(단 $는 스칼라 내부에 예약되어서 사용되므로 사용하면 안됨)
    - 일반적으로 스칼라도 자바와 같이 낙타 표기법 사용
    - 스칼라에서는 상수의 경우 첫문자만 대문자로 쓰는 관례가 있음
      - 예) X_OFFSET(java style), XOffset(scala style)
  - 연산자 식별자(operator identifier)
    - 연산자 문자는 +, :, ?, ~, # 등의 출력 가능한 아스키 문자
  - 혼합 식별자(mixed identifier)
    - 영문자와 숫자로 이뤄진 식별자 뒤에 밑줄이 오고, 그 뒤에 연산자 식별자가 옴
    - ex) unary_+
  - 리터럴 식별자(literal identifier)
    - \`...\`과 같이 역따옴표로 둘러싼 임의의 문자열
    - ex) \`x\`, \`\<clinit\>\` 등
    - 역따옴표를 이용하여 스칼라의 예약어도 지정 가능
    - yield가 스칼라의 예약어 이므로 Thread.yield()와 같이 사용할 수 없지만 Thread.\`yield\`()로 지정해서 사용가능

## 6.11 메소드 오버로드
- 분수 연산 대상은 현재는 Rational만 가능
- 정수와 분수 연산 추가

```scala
class Rational(n: Int, d: Int) {
  require(d != 0)
  private val g = gcd(n.abs, d.abs)
  val numer = n / g
  val denom = d / g
  def this(n: Int) = this(n, 1)
  def + (that: Rational): Rational =
    new Rational(
      numer * that.denom + that.numer * denom,
      denom * that.denom
    )
  def + (i: Int): Rational =
    new Rational(numer + i * denom, denom)
  def - (that: Rational): Rational =
    new Rational(
      numer * that.denom - that.numer * denom,
      denom * that.denom
    )
  def - (i: Int): Rational =
    new Rational(numer - i * denom, denom)
  def * (that: Rational): Rational =
    new Rational(numer * that.numer, denom * that.denom)
  def * (i: Int): Rational =
    new Rational(numer * i, denom)
  def / (that: Rational): Rational =
    new Rational(numer * that.denom, denom * that.numer)
  def / (i: Int): Rational =
    new Rational(numer, denom * i)
  override def toString = numer +"/"+ denom
  private def gcd(a: Int, b: Int): Int = if (b == 0) a else gcd(b, a % b)
 }
```

## 6.12 암시적 타입변환
- r * 2와 같은 표현은 사용가능하나, 2 * r을 사용하면 오류 발생
- 필요시 정수를 분수로 변환하는 암시적 타입 변환을 지정하면 해결할 수 있음
- scala 인터 프리터에 다음을 수행
```bash
scala> implicit def intToRational(x: Int) = new Rational(x)
```
- 그러면 제대로 동작함
- 암시적 타입 변환 메소드를 Rational 클래스에 정의했다면 인터프리터 스코프에는 존재하지 않으므로 변환이 이루어지지 않음

## 6.13 주의 사항
- 연산자 메소드와 암시적 타입 변환 모두 사용자 코드를 읽고 이해하기 힘들게 만듦
- 타입 변환은 말 그대로 소스 코드에 명시적으로 지정하지 않은 것을 컴파일러가 암묵적으로 적용하기 때문에 어떤 암시적 변환이 적용될지 알 수가 없음
- 연산자 메소드가 일반적으로 클라이언트 코드를 간결하게 해주지만, 클라이언트 프로그래머가 해당 연산자를 이해하고 의미를 기억하는 경우에만 가독성이 높아짐
