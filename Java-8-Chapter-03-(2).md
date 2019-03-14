# 3. 람다 표현식
## 3.5 형식 검사, 형식 추론, 제약
* 람다 표현식 자체에는 람다가 어떤 함수형 인터페이스를 구현하는지 표현X
### 3.5.1 형식 검사
* 콘텍스트를 이용해서 람다의 형식 추론
* 콘텍스트
  * 람다가 전달될 메서드 파라미터
  * 람다가 할당되는 변수
* 대상 형식 : 콘텍스트에서 기대되는 람다 표현식의 형식
~~~
List<Apple> heavierThan150g = filter(inventory, (Apple a) -> a.getWeight() >150);
=> filter(inventory, Predicate<Apple> p)
=> booean test(Apple apple)
=> Apple -> boolean
~~~
### 3.5.2 같은 람다, 다른 함수형 인터페이스
~~~
Callable<Integer> c = () -> 42;
PrivilegedAction<Integer> p = () -> 42;
~~~
> ### 특별한 void 호환 규칙
> * List.add는 Consumer의 콘텍스트가 기대하는 void 대신 boolean을 반환하지만 유효한 코드이다.
> ~~~
> // 반환값 : boolean
> Predicate<String> p = s -> list.add(s);
> // 반환값 : void
> Consumer<String> b = s -> list.add(s);
> ~~~
> 왜??

> 퀴즈 3-5 형식 검사 문제
> ~~~
> Object o = () -> {System.out.println("Tricky example"); };
> ~~~
> * Object는 함수형 인터페이스가 아니기 때문에 () -> void 형식의 함수 디스크립터를 갖는 대상 형식(ex. Runnable)으로 바꿔야 함
### 3.5.3 형식 추론
1. 자바 컴파일러는 람다 표현식이 사욛된 콘텍스트를 이용해서 람다 표현식과 관련된 함수형 인터페이스를 추론
2. 대상 형식(콘텍스트)을 이용해서 함수 디스크립터를 알 수 있음
3. 람다의 시그너처도 추론 가능
4. 람다 문법에서 파라미터 형식 생략 가능
~~~
// 형식 추론 X 
Comparator<Apple> c = (Apple a1, Apple a2) -> a1.getWeight().compareTo(a2.getWeight());
// 형식 추론 O 
Comparator<Apple> c = (a1, a2) -> a1.getWeight().compareTo(a2.getWeight());
~~~
* 명시적으로 형식을 포함하는 것이 좋을 때도 있고, 배제하는 것이 좋을 때도 있음
### 3.5.4 지역 변수 사용
* 람다 캡처링 : 외부에서 정의된 자유 변수를 활용
* 제약 : 지역 변수는 명시적으로 final선언이 되어있거나, 실질적으로 final 선언된 변수와 똑같이 사용되어야 함 (한 번만 할당)
~~~
int portNumber = 1337;
Runnable r = () -> System.out.println(portNumber);
~~~
## 3.6 메서드 레퍼런스
* 특정 람다 표현식을 축약한 것
### 3.6.1 요약
* 활용
  * 메서드명 앞에 구분자(::)를 붙임
  * Apple::getWeight
    * Apple클래스에 정의된 getWeight의 메서드 레퍼런스
    * (Apple a) -> a.getWeight()를 축약
  * 실제로 메서드를 호출하는 것은 아님 => 괄호 필요 X
* 메서드 레퍼런스를 만드는 방법
  * 유형
    1. 정적 메서드 레퍼런스
       * Integer::parseInt : Integer의 parseInt 메서드
    2. 다양한 형식의 인스턴스 메서드 레퍼런스
       * String::toUpperCase : String의 toUpperCase 메서드
       * (String s) -> s.toUpperCase()
    3. 기존 객체의 인스턴스 메서드 레퍼런스
       * expensiveTransaction::getValue : Transaction expensiveTransaction 지역 변수의 getValue 메서드
       * () -> expensiveTransaction.getValue()
  * 메서드 레퍼런스는 콘텍스트의 형식과 일치해야 함
> 퀴즈 3-6 메서드 레퍼런스
> 1. Fucntion<String, Integer> stringToInteger = (String s) -> Integer.parseInt(s);
>    * Integer::parseInt
> 2. BiPredicate<List<String>, String> contains = (list, element) -> list.contains(element);
     * List::contains
### 3.6.2 생성자 레퍼런스
* Class명::new
* 인수가 없는 생성자
~~~
Supplier<Apple> c1 = Apple::new;
Supplier<Apple> c1 = () -> new Apple();
~~~
* 인수가 하나인 생성자
~~~
Function<Integer. Apple> c2 = Apple:new;
Function<Integer, Apple> c2 = (weight) -> new Apple(weight);
~~~
* 인수가 두 개인 생성자
~~~
BiFunction<String, Integer, Apple> c3 = Apple::new;
BiFunction<String, Integer, Apple> c3 = (color, weight) -> new Apple(color, weight);
~~~
> 퀴즈 3-7 생성자 레퍼런스
> * Color(int, int, int)의 생성자 레퍼런스 : Color::new
## 3.7 람다, 메서드 레퍼런스 활용하기!
* 사과 리스트의 정렬
### 3.7.1 1단계: 코드 전달
~~~
public class AppleComparator implements Comparator<Apple> {
	public int compare(Apple a1, Apple a2) {
		return a1.getWeight().compareTo(g2.getWeight());
	}
}

inventory.sort(new AppleComparator());
~~~
### 3.7.2 2단계: 익명 클래스 사용
~~~
inventory.sort(new Comparator<Apple>() {
	public int compare(Apple a1, Apple a2) {
		return a1.getWeight().compareTo(g2.getWeight());
	}
});
~~~
### 3.7.3 3단계: 람다 표현식 사용
~~~
inventory.sort((Apple a1, Apple a2) -> a1.getWeight().compareTo(g2.getWeight()));

inventory.sort((a1, a2) -> a1.getWeight().compareTo(g2.getWeight()));

// Comparator<Apple> c = Comparator.comparing((Apple a) -> a.getWeight()); // 비교에 사용할 키 추출
import static java.util.Comparator.comparing;
inventory.sort(comparing((a) -> a.getWeight()));
~~~
### 3.7.4 4단계: 메서드 레퍼런스 사용
~~~
inventory.sort(comparing(Apple::getWeight));
~~~
* Apple의 weight를 compare해서 inventory를 sort하라
## 3.8 람다 표현식을 조합할 수 있는 유용한 메서드
* 간단한 여러 개의 람다 표현식을 조합해서 복잡한 람다 표현식을 만들 수 있음
### 3.8.1 Comparator 조합
* 역정렬
  * 사과의 무게를 내림차순으로 정렬
  * reverse라는 디폴트 메서드 사용
  * Inventory.sort((comparing(Apple::getWeight().revered());
* Comparator 연결
  * thenComparing메서드로 두 번째 비교자 생성
  * 첫 번째 비교자를 이용해서 두 객체가 같다고 판단되면, 두 번째 비교자에 객체를 전달
  * inventory.sort((comparing(Apple::getWeight().reversed().thenComparing(Apple::getCountry));
### 3.8.2 Predicate 조합
* negate
  * 프레디케이트를 반전
  * Predicate<Apple> notRedApple = redApple.negate();
* and
  * 두 람다를 조합
  * Predicate<Apple> redAndHeavyApple = redApple.and(a -> a.getWeight() > 150);
* or
  * 다양한 조건 생성
  * Predicate<Apple> redAndHEavyAppleOrGreen = redApple.and(a -> a.getWeight() >150).or(a -> "green".equals(a.getColor()));
* a.or(b).and(c) == (a || b) && c
### 3.8.3 Function 조합
* andThen
  * 주어진 함수를 먼저 적용한 결과를 다른 함수의 입력으로 전달하는 함수를 반환
  * g(f(x))
~~~
Function<Integer, Integer> f = x -> x+1;
Function<Integer, Integer> g = x -> x*2;
Function<Integer, Integer> h = f.andThen(g);
~~~
* compose
  * 인수로 주어진 함수를 먼저 실행한 다음에 그 결과를 외부 함수의 인수로 제공
  * f(g(x))
~~~
Function<Integer, Integer> f = x -> x+1;
Function<Integer, Integer> g = x -> x*2;
Function<Integer, Integer> h = f.andThen(g);
~~~