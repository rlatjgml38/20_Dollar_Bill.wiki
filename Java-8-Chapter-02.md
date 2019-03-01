# 2. 동작 파라미터화 코드 전달하기
* 동작 파라미터화
  * 자주 바뀌는 요구사항에 효과적으로 대응 가능
  * 아직은 어떻게 실행할 것인지 결정하지 않은 코드 블록
  * 나중에 프로그램에서 코드 블록을 호출
  * 코드 블록에따라 메서드의 동작이 파라미터화 됨
  * 쓸데없는 코드가 늘어나나, 람다 표현식으로 해결
## 2.1 변화하는 요구사항에 대응하기
### 2.1.1 첫 번째 시도 : 녹색 사과 필터링
~~~
public static List<Apple> filterGreenApples(List<Apple> inventory) {
	List<Apple> result = new ArrayList<>();
	for (Apple apple : inventory) {
		if ("green".equals(apple.getColor())) {
			result.add(apple);
		}
	}
	
	return result;
}
~~~
### 2.1.2 두 번째 시도 : 색을 파라미터화 (+ 무게 추가)
~~~
public static List<Apple> filterApplesByColor(List<Apple> inventory, String color) {
	List<Apple> result = new ArrayList<>();
	for (Apple apple : inventory) {
		if (apple.getColor().equals(color)) {
			result.add(apple);
		}
	}
	
	return result;
}

public static List<Apple> filterApplesByWeight(List<Apple> inventory, int weight) {
	List<Apple> result = new ArrayList<>();
	for (Apple apple : inventory) {
		if (apple.getWeight() > weight) {
			result.add(apple);
		}
	}
	
	return result;
}
~~~
### 2.1.3 세 번째 시도 : 가능한 모든 속성으로 필터링 (형편없는 코드)
~~~
public static List<Apple> filterApplesByWeight(List<Apple> inventory, String color, int weight, boolean flag) {
	List<Apple> result = new ArrayList<>();
	for (Apple apple : inventory) {
		if ((flag && apple.getColor().equals(color)) || (!flag && apple.getWeight() > weight)) {
			result.add(apple);
		}
	}
	
	return result;
}
~~~
## 2.2 동작 파라미터화
* Predicate : 사과의 어떤 속성에 기초하여 boolean 값을 반환
~~~
// 선택 조건을 결정하는 인터페이스
public interface ApplePredicate {
	boolean test (Apple apple);
}

// 선택 조건을 대표하는 여러 버전의 ApplePredicate
public class  AppleHeavyWeightPredicate implements ApplePredicate {
	public boolean test(Apple apple) {
		return apple.getWeight() > 150;
	}
}

public class AppleGreenColorPredicate implements ApplePredicate {
	public boolean test(Apple apple) {
		return "green".equals(apple.getColor());
	}
}
~~~
* 전략 디자인 패턴
  * 각 알고리즘(전략)을 캡슐화 하는 알고리즘 패밀리를 정의한 뒤, 런타임에 알고리즘을 선택
  * 알고리즘 패밀리 : ApplePredicate
  * 전략 : AppleHeavyWeightPredicate, AppleGreenColorPredicate
* 동작 파라미터화 : 메서드가 다양한 동작(전략)을 받아서 내부적으로 다양한 동작을 수행
### 2.2.1 네 번째 시도 : 추상적 조건으로 필터링
~~~
public static List<Apple> filterApplesByWeight(List<Apple> inventory, ApplePredicate p) {
	List<Apple> result = new ArrayList<>();
	for (Apple apple : inventory) {
		if (p.test(apple)) {
			result.add(apple);
		}
	}
		
	return result;
}
~~~
> 퀴즈 2-1 유연한 prettyPrintApple 메서드 구현하기
~~~
// 알고리즘 패밀리
public interface ApplePrint {
	String printApple (Apple apple);
}

// 전략
public class PrintAppleWeight implements ApplePrint {
	public String printApple(Apple apple) {
		return apple.getWeight();
	}
}

// 전략
public class PrintAppleHeavy implements ApplePrint {
	public String printApple(Apple apple) {
		return apple.getWeight() > 150 ? "Heavy" : "Light";
	}
}

// prettyPrintApple 메서드
public static void prettyPrintApple(List<Apple> inventory, ApplePrint p) {
	for(Apple apple: inventory) {
		String output = p.printApple(apple);
		System.out.println(output);
	}
}
~~~
## 2.3 복잡한 과정 간소화
### 2.3.1 익명 클래스
* 익명 클래스
  * 자바의 지역 클래스 (내부에 선언된 클래스)와 비슷
  * 이름이 없는 클래스
  * 클래스 선언과 인스턴스화를 동시에 가능
  * 즉석에서 필요한 구현을 만들어서 사용 가능
### 2.3.2 다섯 번째 시도 : 익명 클래스 사용
~~~
List<Apple> result = filterApples(inventory, new ApplePredicate() {
	public boolean test(Apple apple) {
		return "red".equals(apple.getColor());
	}
});
~~~
* 익명 클래스의 부족한 점
  * 여전히 많은 공간(코드 줄)을 차지
  * 사용에 익숙하지 않음
> 퀴즈 2-2 익명 클래스 문제
~~~
// 다음 코드를 실행한 결과는 4, 5, 6, 42 중 어느 것일까?
public class MeaningOfThis {
	public final int value = 4;
	public void doIt() {
		int value = 6;
		Runnable r = new Runnable() {
			public final int value = 5;
			public void run() {
				int value = 10;
				System.out.println(this.value);
			}
		};
		r.run();
	}
	
	public static void main(String... args) {
		MeaningOfThis m = new MeaningOfThis();
		m.doIt();
	}
}
// 정답 : 5
~~~
### 2.3.3 여섯 번째 시도 : 람다 표현식 사용
~~~
List<Apple> result = filterApples(inventory, (Apple apple) -> "red".equals(apple.getColor)));
~~~
### 2.3.4 일곱 번째 시도 : 리스트 형식으로 추상화
~~~
public interface Predicate<T> {
	boolean test (T t);
}

public static <T> List<T> filter(List<T> list, Predicate<T> p) {
	List<T> result = new ArrayList<>();
	for (T e : list) {
		if (p.test(e)) {
			result.add(e);
		}
	}
	
	return result;
}

List<String> evenNumbers = filter(numbers, (Integer i) -> i % 2 = 0);
~~~