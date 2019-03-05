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