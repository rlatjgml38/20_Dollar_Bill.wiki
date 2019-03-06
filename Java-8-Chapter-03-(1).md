# 3. 람다 표현식
* 이름이 없는 함수면서 메서드를 인자로 전달할 수 있음
## 3.1 람다란 무엇인가?
* 람다 표현식 : 메서드로 전달할 수 있는 익명 함수를 단순화 한 것
* 특징
  * 익명 : 이름이 없음
  * 함수 : 특정 클래스에 종속되지 않으나, 메서드처럼 파라미터 리스트 바디, 반환 양식, 가능한 예외 리스트를 포함
  * 전달 : 메서드 인수로 전달하거나 변수로 저장 가능
  * 간결성 : 많은 자질구레한 코드를 구현할 필요 없음
* 간결한 방식으로 코드를 전달 가능
~~~
// 기존 코드
Comparator<Apple> byWeight = new Comparatpr<Apple>() {
	public int compare(Apple a1, Apple a2) {
		return a1.getWeight().compareTo(a2.getWeight());
	}
};

// 람다를 이용한 코드
Comaparator<Apple> byWeight = (Apple a1, Apple a2) -> a1.getWeight().comapareTo(a2.getWeight());
~~~
* compare 메서드의 바디를 직접 전달하는 것처럼 코드를 전달 가능
* 람다의 부분
  * 파라미터 리스트 : 파라미터
  * 화살표(->) : 파라미터 리스트와 바디를 구분
  * 람다의 바디 : 람다의 반환값
  * (람다 파라미터) -> 람다 바디
* 유효한 람다 표현식
~~~
(String s) -> s.lenght() // String 형식의 파라미터, int 반환, return 함축
(Apple a) -> a.getWeight() > 150 // Apple 형식의 파라미터, boolean 반환
(int x, int y) -> { // int 형식의 파라미터 두 개, void 반환, 여러 행의 문장 포함 가능
	System.out.println("Result");
	System.out.println(x+y);
}
() -> 42 // 파라미터 없음, int 반환
(Apple a1, Apple a2) -> a1.getWeight().compareTo(a2.getWeight()) // Apple 형식의 파라미터 두 개, int 반환
~~~
> 퀴즈 3-1 람다 문법
~~~
() -> {} // 파라미터 없음, void 반환
() -> "Result" // 파라미터 없음, String 반환
() -> {return "Mario";} // 파라미터 없음, 명시적으로 String 반환
(Integer i) -> return "Alan" + i; // (Integer i) -> {return "Alan" + i;} or (Integer i) -> "Alan + i 는 안돼??
(String s) -> {"Iron Man"} // (String s) -> "Iron Man" or (String s) -> {return "Iron Man";}
~~~
## 3.2 어디에, 어떻게 람다를 사용할까?
### 3.2.1 함수형 인터페이스
* 하나의 추상 메서드를 지정하는 인터페이스
> 퀴즈 3-2 함수형 인터페이스
~~~
// 함수형 인터페이스
public interface Adder {
	int add(int a, int b);
}

// 두 추상 add 메서드(하나는 Adder에서 상속받음)를 포함
public interface SmartAdder extends Adder {
	int add(double a, double b);
}

// 추상 메서드가 없음
public interface Nothing {}
~~~
* 람다 표현식으로 함수형 인터페이스의 추상 메서드 구현을 직접 전달 가능하므로, 전체 표현식을 함수형 인터페이스의 인스턴스로 취급 가능
~~~
Runnable r1 = () -> System.out.println("Hello World 1"); // 람다 사용

Runnable r2 = new Runnable() {
	public void run() {
		System.out.println("Hello World 2"); // 익명 클래스 사용
	}
};

public static void process(Runnable r) {
	r.run();
}

process(r1); // Hello World 1
process(r2); // Hello World 2
process(() -> System.out.println("Hello World 3")); // 직접 전달된 람다 표현식 // Hello World 3
~~~
### 3.2.2 함수 디스크립터
* 시그너처
  * 함수형 인터페이스의 추상메서드
  * 람다 표현식의 시그너처를 가리킴
* 함수 디스크립터
  * 람다 표현식의 시그너처를 서술하는 메서드
  * ex) Runnable 인터페이스의 유일한 추상 메서드 run은 인수와 반환값이 없으므로 Runnable 인터페이스는 인수와 반환값이 없는 시그너처
* () -> void : 파라미터 리스트가 없으며 void를 반환하는 함수를 의미
* (Apple, Apple) -> int : 두 개의 Apple을 인수로 받아 int를 반환하는 함수
> 퀴즈 3-3 어디에 람다를 사용할 수 있는가?
~~~
execute(() -> {}); // () -> void
public void excute(Runnable r) {
	r.run(); // () -> void
}

public Collable<String> fetch() { // () -> String
	return () -> "Tricky example ;-)"; // () -> String
}

Predicate<Apple> p = (Apple a) -> a.getWeight(); // (Apple) -> boolean , (Apple) -> Integer
~~~
> @FunctionalInterface : 함수형 인터페이스임을 가리키는 어노테이션
## 3.3 람다 활용: 실행 어라운드 패턴
* 순환패턴
  * 자원처리(데이터 베이스의 파일 처리)에 사용
  * 자원을 열기, 처리, 닫기
* 실행 어라운드 패턴 : 실제 자원을 처리하는 코드를 설정과 정리 두 과정이 둘러싸는 형태
~~~
// try-with-resources 구문 : 명시적으로 닫을 필요가 없음
public static String processFile() throws IOException {
	try (BufferedReader br = new BufferedReader(new FileReader("data.txt"))) { // 한 행을 읽는 코드
		return br.readLine(); // 실제 작업을 하는 행
	}
}
~~~
### 3.3.1 1단계: 동작 파라미터화를 기억하라
* 설정, 정리 과정은 재사용
* processFile의 동작을 파라미터화
~~~
// 두 행을 출력하는 코드
String result = processFile((BufferedReader br) -> br.readLine() + br.readLine());
~~~
### 3.3.2 2단계: 함수형 인터페이스를 이용해서 동작 전달
* 함수형 인터페이스 자리에 람다를 사용
* BufferedReader -> String과 IOException을 던질 수 있는 시그너처와 일치하는 함수형 인터페이스를 만들어야 함
~~~
@FunctionalInterface
public interface BufferedReaderProcessor {
	String process(BufferedReader b) throws IOException;
}
~~~
### 3.3.3 3단계: 동작 실행!
* 람다 표현식으로 함수형 인터페이스의 추상 메서드 구현을 직접 전달 가능
* 전달된 코드는 함수형 인터페이스의 인스턴스로 전달된 코드와 같은 방식으로 처리
~~~
public static String processFile(BufferedReaderProcessor p) thorws IOException {
	try (BufferedReader br = new BufferedReader(new FileReader("data.txt"))) {
		return p.process(br); // BufferedReader 객체 처리
	}
}
~~~
### 3.3.4 4단계: 람다 전달
~~~
// 한 행을 출력하는 코드
String oneLine = processFile((BufferedReader br) -> br.readLine());

// 두 행을 출력하는 코드
String twoLines = processFile((BufferedReader br) -> br.readLine() + br.readLine());
~~~
## 3.4 함수형 인터페이스 사용
### 3.4.1 Predicate
* java.util.function.Predicate
* test 메서드 : 제네릭 형식 T의 객체를 인수로 받아 boolean을 반환
~~~
@FunctionalInterface
public interface Predicate<T> {
	boolean test(T t);
}

public static <T> List<T> filter(List<T>, list, Predicate<T> p) {
	List<T> results = new ArrayList<>();
	for (T s : list) {
		if(p.test(s)) {
			results.add(s);
		}
	}
	return results;
}

Predicate<String> nonEmptyStringPredicate = (String s) -> !s.isEmpty();
List<String> nonEmpty = filter(listOfStrings, nonEmptyStringPredicate);
~~~
> 이미 있는 인터페이스인데.. 쓸 때는 저렇게 다시 정의를 안해도 되는거겠지?
> static <T> List 에 있는 <T>는 왜 있는거지? 무슨 의미지?
### 3.4.2 Consumer
* java.util.function.Consumer<T>
* accept 메서드 : 제네릭 형식 T 객체를 받아서 void를 반환
~~~
@FunctionalInterface
public interface Consumer<T> {
	boolean accept(T t);
}

public static <T> List<T> forEach(List<T>, list, Consumer<T> p) {
	for (T i : list) {
		c.accept(i);
	}
	return results;
}

forEach(Arrays.asList(1, 2, 3, 4, 5), (Integer i) -> System.out.println(i));
~~~
### 3.4.3 Function
* java.util.function.Function<T, R>
* apply : 제네릭 형식 T를 인수로 받아서 제네릭 형식 R 객체를 반환
~~~
@FunctionalInterface
public interface Function<T, R> {
	R apply(T t);
}

public static <T, R> List<R> map(List<T> list, Function <T, R> f) {
	List<R> result = new ArrayList<>();
	for (T s : list) {
		result.add(f.apply(s));
	}
	return result;
}

// [7, 2, 6]
List<Integer> l = map(Arrays.asList("lambdas", "in", "action"), (String s) -> s.length());
~~~
### 기본형 특화
* 자바의 형식
  * 참조형 : Byte, Integer, Object, List
  * 기본형 : int, double, byte, char
  * 제네릭 파라미터(Consumer<T>의 T)에는 참조형만 사용
* 형식 변환
  * 박싱 : 기본형을 참조형으로
  * 언박싱 : 참조형을 기본형으로
  * 오토박싱 : 박싱과 언박싱이 자동으로
~~~
// int가 Integer로 박싱
List<Integer> list = new ArrayList<>();
for (int i=300; i<400; i++) {
	list.add(i);
}
~~~
* 형식 변환의 단점
  * 비용 소모
  * 박싱한 값은 기본형을 감싸는 래퍼이며, 힙에 저장
  * 박식한 값은 메모리를 더 소비
  * 기본형을 가져올 때도 메모리를 탐색하는 과정 필요
* 오토 박싱으로 피하는 함수형 인터페이스
  * 특정 형식을 입력으로 받는 함수형 인터페이스의 이름 앞에는 형식명이 붙음
  * DoublePredicate, IntConsumer, LongBinaryOperator, Intfunction ...
~~~
public interface IntPredicate {
	boolean test(int t);
}

// 박싱 없음
IntPredicate evenNumbers = (int i) -> i % 2 == 0;
evenNumbers.test(1000);

// 1000을 Integer로 박싱
Predicate<Integer> oddNumbers = (Integer i) -> i % 2 == 1;
oddNumbers.test(1000);
~~~
> 퀴즈 3-4 함수형 인터페이스
> * T -> R : Function<T,R>
> * (int, int) -> int : IntBinaryOperator
> * T -> void : Consumer<T>
> * () -> T : Supplier<T>
> * (T, U) -> R : BiFunction<T, U, R>
### 예외, 람다, 함수형 인터페이스의 관계
* 함수형 인터페이스는 확인된 예외를 던지는 동작을 허용하지 않음
* 확인된 예외를 선언하는 함수형 인페이스를 직접 정의
* 또는 람다를 try/catch 문으로 감싸야 함
~~~
Function<BufferedReader, String> f = (BufferedReader b) -> {
	try {
		return b.readLine();
	} catch (IOException e) {
		throw new RuntimeException(e);
	}
};
~~~