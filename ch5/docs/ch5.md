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

```
scala> val hex = 0x00ff
hex: Int = 255
scala> hex
res0: Int = 255
```
진법과 상관 없이, 스칼라는 항상 10을 밑으로 하는 정수를 출력
(0x00ff가 255로 변환됨)

2. 0으로 시작하면 8진수
각 자리에 0~7까지의 숫자만 사용

```
scala> val oct = 035
<console>:1: error: Decimal integer literals may not have a leading zero. (Octal syntax is obsolete.)
val oct = 035
```

3. 0으로 시작하지 않고, 추가 장식이 없으면 10진수

4. 정수 리터럴이 l이나 L로 끝나면 Long

```
scala> val prog = 0XCAFEBABEL
prog: Long = 3405691582
```

5. Int 리터럴을 Short나 Byte 변수에 할당하면 해당 타입으로 인식

```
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

```
scala> val big = 1.2345
big: Double = 1.2345

scala> val bigger = 1.2345e1 // 지수 부분은 10의 지수부 제곱을 곱한다는 의미
bigger: Double = 12.345      // 1.2345 x 10의 1제곱을 의미

scala> val biggerStill = 123E45 // 123 x 10의 45제곱
biggerStill: Double = 1.23E47   // 1.23 x 10의 47제곱
```


```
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

```
scala> val a = 'A'
a: Char = A

scala> val c = '\101'
warning: there was one deprecation warning; re-run with -deprecation for details
c: Char = A

scala> val d = '\u0041'
d: Char = A

scala> val f = '\u0044'
f: Char = D
```

## 연산자는 메소드다
## 산술 여산
## 관계 및 논리 연산
## 비트 연산
## 객체 동일성
## 연산자 우선순위와 결합 법칙
## 풍부한 래퍼
