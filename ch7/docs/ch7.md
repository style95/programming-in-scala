# 7장 내장 제어 구문

* 스칼라가 제공하는 내장 제어 구문은 if, while, for, try, match, 함수 호출이 전부
* 설계 초기부터 함수 리터럴을 포함하여, 라이브러리에 제어 구문을 추가하도록 하였기 때문
* 스칼라의 제어 구문은 대부분 어떤 값을 결과로 내놓음
* 함수 언어적 접근을 채용한 결과임

## 7.1 if 표현식

명령형 스타일
```scala
var filename = "default.txt"
if (!args.isEmpty)
  filename = args(0)
```

전형적인 스칼라 조건별 초기화 구문
```scala
val filename =
  if(!args.isEmpty) args (0)
  else "default.txt"
```

var 대신 val을 사용한 것이 핵심
val을 사용하면 코드를 더 가독성 높고 리팩토링 하기 쉽게 해줌

동일성 추론

아래의 두 줄은 같은 의미
부수효과가 없다는 가정하에서, 어떤 변수는 그 값을 도출하는 표현식과 동등
```scala
println(filename)
println(if (!args.isEmpty) args(0) else "default.txt")
```

## 7.2 while 루프

while에는 조건과 본문이 하나씩 존재하며, 조건이 참인동안 본문을 반복 수행

```scala
def gcdLoop(x: Long, y: Long): Long = {
    var a = x
    var b = y
    while (a != 0) {
      val temp = a a=b%a
      b = temp
    }
    b
}
```

do-while 루프도 있음
```scala
var line = ""
  do {
    line = readLine()
    println("Read: "+ line)
  } while (line != "")
```


while과 do-while은 수행 결과가 특정 값이 아니기 때문에 표현식이라고 하지 않고 루프라고 부름

루프의 결과는 그 타입이 Unit임

Unit 타입에는 유니트 값 밖에 없고, 이를 빈 괄호 ()로 표기
()라는 값이 존재한다는 점에서 자바의 void와는 다름

```scala
scala> def greet() { println("hi") }
greet: ()Unit

scala> greet() == ()
<console>:13: warning: comparing values of types Unit and Unit using `==' will always yield true
       greet() == ()
               ^
warning: there was one deprecation warning; re-run with -deprecation for details
hi
res1: Boolean = true
```


문제가 생기는 while문

```scala
var line = ""
  while ((line = readLine()) != "") // This doesn’t work!
    println("Read: "+ line)
```

자바에서 할당의 결과는 할당한 값이지만,
스칼라에서 할당의 결과는 유니트 값인()임

따라서 유니트 값()와 ""는 같아질 수 없으므로 무한루프가 됨

while 루프는 결과가 특정한 값이 아니기 때문에, 순수 함수형 언어에서는 이를 종종 제외
스칼라는 while 루프가 존재 -> 가독성이 더 뛰어나기 때문(재귀에 비해)

while 루프는 var 변수와 마찬가지로 최대한 적게 사용하기를 권장

## 7.3 for 표현식

##### 컬렉션 순회

```scala
val filesHere = (new java.io.File(".")).listFiles
  for (file <- filesHere)
    println(file)
```

제너레이터 라고 부르는 file <- filesHere 문법을 이용해 배열을 순회
각 반복 단계마다 file이라는 새로운 val을 각 원소의 값으로 초기화

컴파일러는 filesHere의 타입이 Array[File] 이기 때문에 file의 타입이 File임을 추론

```scala
for (i <- 1 to 4)
  println("Iteration "+ i)

for (i <- 1 until 4)  // 최대값은 제외
  println("Iteration "+ i)
```

##### 필터링

컬렉션의 모든 원소를 순회하고 싶지 않은 경우, for 표현식에 필터를 추가할 수 있음

```scala
val filesHere = (new java.io.File(".")).listFiles
  for (file <- filesHere if file.getName.endsWith(".scala"))
    println(file)

for (file <- filesHere)
    if (file.getName.endsWith(".scala"))
      println(file)
```

여러개의 필터 추가 가능

```scala
for (
    file <- filesHere
    if file.isFile;
    if file.getName.endsWith(".scala")
) println(file)
```


##### 중첩 순회
여러 개의 <- 절을 추가하면 중첩루프 작성 가능

```scala
def fileLines(file: java.io.File) =
    scala.io.Source.fromFile(file).getLines.toList
  def grep(pattern: String) =
    for (
      file <- filesHere
      if file.getName.endsWith(".scala");
      line <- fileLines(file)
      if line.trim.matches(pattern)
    ) println(file +": "+ line.trim)
  grep(".*gcd.*")
```

정규표현식에서 .은 아무 문자 * 는 0개 이상을 나타냄 따라서 gcd 앞뒤의 모둔 문자열과 매칭됨

##### for 중에 변수 바인딩하기

```scala
def grep(pattern: String) =
    for {
      file <- filesHere
      if file.getName.endsWith(".scala")
      line <- fileLines(file)
      trimmed = line.trim
      if trimmed.matches(pattern)
    } println(file +": "+ trimmed)
grep(".*gcd.*")
```

line.trim 결과를 val 변수처럼 선언하고 사용, val 키워드는 사용하지 않음

##### 새로운 컬렉션 만들어 내기

```scala
def scalaFiles =
    for {
      file <- filesHere
      if file.getName.endsWith(".scala")
    } yield file
```
본문앞에 yield 키워드를 통해, 결과를 배열에 저장하는 예제

여기서 for 표현식의 본문을 수행할 때마다, file이라는 값이 생성되고,
for 전체 결과 값은 각 순회마다 yield에서 나온 값이 모두 들어있는 컬렉션임

yield는 전체 본문 앞에 위치
중괄호가 있는 경우 중괄호 앞에 위치해야함.

```scala
for (file <- filesHere if file.getName.endsWith(".scala")) {
    yield file  // Syntax error!
}
```

중괄호 앞의 yield
```scala
scala> val list = for (i <- 1 to 3) yield { i}
list: scala.collection.immutable.IndexedSeq[Int] = Vector(1, 2, 3)
```

Array[File]을 Array[Int]로 변환
```scala
 val forLineLengths =
    for {
      file <- filesHere
      if file.getName.endsWith(".scala")
      line <- fileLines(file)
      trimmed = line.trim
      if trimmed.matches(".*for.*")
} yield trimmed.length
```

## 7.2 try 표현식으로 예외 다루기

예
```scala
throw new IllegalArgumentException
```

##### 예외 발생시키기

스칼라에서는 throw가 결과 타입이 있는 표현식 임
```
val half =
if (n % 2 == 0) n/2 
else throw new RuntimeException("n must be even")
```

예외는 Nothing이라는 타입을 가짐
그래서 throw를 표현식처럼 사용할 수 있음

##### 발생한 예외 잡기

```scala
import java.io.FileReader
import java.io.FileNotFoundException
import java.io.IOException
try {
  val f = new FileReader("input.txt")
  // Use and close file
} catch {
  case ex: FileNotFoundException => // Handle missing file
  case ex: IOException => // Handle other I/O error
}
```

예외가 발생하면 catch 절을 차례로 시도
예외가 이 두가지 타입이 아니라면, try-catch가 끝나고 예외가 계속 전파됨


##### finally 절

```scala
import java.io.FileReader
val file = new FileReader("input.txt")
try {
  // Use the file
} finally {
  file.close()  // Be sure to close the file
 }
```

##### 값 만들어내기

```scala
import java.net.URL
import java.net.MalformedURLException
def urlFor(path: String) =
  try {
    new URL(path)
  } catch {
    case e: MalformedURLException =>
      new URL("http://www.scala-lang.org")
}
```


```scala
scala> def f(): Int = try { return 1 } finally { return 2 }
f: ()Int

scala> f()
res2: Int = 2

scala> def g(): Int = try { 1 } finally { 2 }
<console>:11: warning: a pure expression does nothing in statement position; you may be omitting necessary parentheses
       def g(): Int = try { 1 } finally { 2 }
                                          ^
g: ()Int

scala> g
res3: Int = 1
```

finally절 안에서 return 문을 사용하면, 원래의 결과를 덮어 씌움

따라서 finally 절에서는 값을 반환하지 않는게 최선임



## 7.5 match 표현식


```scala
val firstArg = if (args.length > 0) args(0) else ""
  firstArg match {
    case "salt" => println("pepper")
    case "chips" => println("salsa")
    case "eggs" => println("bacon")
    case _ => println("huh?")
}
```

디폴트로 _ 사용

자바에서는 case문에 enum값이나 정수값만 사용할 수 있지만,
스칼라의 case문에는 어떤 종류의 상수라도 사용할 수 있음
break문이 암묵적으로 존재

match 표현식의 결과가 값임

```scala
val firstArg = if (!args.isEmpty) args(0) else ""
  val friend =
    firstArg match {
      case "salt" => "pepper"
      case "chips" => "salsa"
      case "eggs" => "bacon"
      case _ => "huh?"
    }
  println(friend)
```

음식 선택과 출력의 두가지 코드로 나뉘었음

## 7.6 brerak와 continue 문 없이 살기

continue 문은 if로, break문은 boolean 변수로 대체

자바 예
```java
int i = 0;                // This is Java
boolean foundIt = false;
while (i < args.length) {
  if (args[i].startsWith("-")) {
    i = i + 1;
    continue;
  }
  if (args[i].endsWith(".scala")) {
    foundIt = true;
    break;
  }
  i = i + 1;
}
```

스칼라 예

```scala
var i = 0
var foundIt = false
while (i < args.length && !foundIt) {
  if (!args(i).startsWith("-")) {
    if (args(i).endsWith(".scala"))
      foundIt = true
  }
  i=i+1
}
```

재귀적으로 변경한 예

```scala
def searchFrom(i: Int): Int =
    if (i >= args.length) -1
    else if (args(i).startsWith("-")) searchFrom(i + 1)
    else if (args(i).endsWith(".scala")) i
    else searchFrom(i + 1)
val i = searchFrom(0)
```


scala.util.control.Breaks 클래스에는 break 메소드를 제공함

```scala
import scala.util.control.Breaks._
import java.io._

val in = new BufferedReader(new InputStreamReader(System.in))

breakable {
  while (true) {
    println("? ")
    if (in.readLine() == "") break`
  }
}
```

breakable 블락 밖으로 나갈 수 있음



## 7.7 변수 스코프

중괄호를 사용하면 새로운 스코프가 생기고, 그 안에 정의한 것은 중괄호를 닫으면 모두 스코프를 벗어나 사라짐

```scala
def printMultiTable() {
  var i = 1
  // only i in scope here
  while (i <= 10) {
    var j = 1
    // both i and j in scope here
    while (j <= 10) {
      val prod = (i * j).toString
      // i, j, and prod in scope here
      var k = prod.length
      // i, j, prod, and k in scope here
      while (k < 4) {
        print(" ")
        k += 1
      }
      print(prod)
      j += 1
    }
    // i and j still in scope; prod and k out of scope
    println()
    i += 1
  }
  // i still in scope; j, prod, and k out of scope
}
```

지역변수, 변수를 shadow한다는 개념

인터프리터에서 가리는(shadow)것이 가능한 이유는 인터프리터는 개념적으로 작성한 구문마다 새로운 스코프를 만들기 때문

## 7.8 명령형 스타일 코드 리팩토링

```scala
def makeRowSeq(row: Int) =
  for (col <- 1 to 10) yield {
    val prod = (row * col).toString
    val padding = " " * (4 - prod.length)
    padding + prod
}
// Returns a row as a string


def makeRow(row: Int) = makeRowSeq(row).mkString
// Returns table as a string with one row per line

def multiTable() = {
  val tableSeq = // a sequence of row strings
    for (row <- 1 to 10)
    yield makeRow(row)
  tableSeq.mkString("\n")
}
```

makeRow와 makeRowSeq이라는 도우미 함수(helper function)을 사용

각 문자열 사이에 "\n"이 들어감
