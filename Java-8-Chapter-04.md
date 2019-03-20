# 4. 스트림 소개
## 4.1 스트림이란 무엇인가?
* 선언형으로 컬렉션 데이터를 처리 가능
* 데이터 컬렉션 반복을 멋지게 처리하는 기능(이라고 생각하자)
* 멀티 스레드 코드를 구현하지 않아도 병렬로 처리 가능
~~~
// 저칼로리 요리명을 반환하고, 칼로리를 기준으로 요리 정렬

// java 7 코드
List<Dish> lowCaloricDishes = new ArrayList<>(); // 컨테이너 역할만 하는 중간 변수
for(Dish d: menu) {
	if(d.getCalories() < 400) {
		lowCaloricDishes.add(d)
	}
}

Collections.sort(lowCaloricDishes, new Comparator<Dish>() {
	public int compare(Dish d1, Dish d2) {
		return Integer.compare(d1.getCalories(), d2.getCalories());
	}
});

List<String> lowCaloricDishesName = new ArrayList<>();
for(Dish d: lowCaloricDishes) {
	lowCaloricDishesName.add(d.getName());
}

// java 8 코드
import static java.util.Comparator.comparing;
import static java.util.stream.Collectors.toList;

List<String> lowCaloricDishesName = menu.stream()
					.filter(d -> d.getCalories() < 400) // 400칼로리 이하의 요리 선택
					.sorted(comparing(Dish::getCalories)) // 칼로리로 요리 정렬
					.map(Dish::getName) // 요리명 추출
					.collect(toList()); // 요리명을 리스트에 저장

// stream을 parallelStream으로
List<String> lowCaloricDishesName = menu.parallelStream()
					.filter(d -> d.getCalories() < 400)
					.sorted(comparing(Dish::getCalories))
					.map(Dish::getName)
					.collect(toList());
~~~
* 스트림의 장점
  * 선언형으로 코드를 구현 가능
  * 위 코드에서 처럼 filter, sorted, map, collection 같은 여러 빌딩 블록 연산을 연결해서 복잡한 데이터 처리 파이프라인 생성 가능
    * filter메서드의 결과는 sorted메서드로, sorted의 결과는 map으로, map의 결과는 collect로 연결 됨
* filter(sorted, map, collection)와 같은 연산은 고수준 빌딩 블록으로 이루어져 있음
  * 특정 스레딩 모델에 제한되지 않음
  * 자유럽게 어떤 상황이든 사용 가능
  * 데이터 처리 과정을 병렬화하면서 스레드와 락을 걱정할 필요 없음
* 스트림 API의 특징
  * 선언형 : 더 간결하고 가독성이 좋아짐
  * 조립 가능 : 유연성이 좋아짐
  * 병렬화 : 성능이 좋아짐
## 4.2 스트림 시작하기
* 컬렉션 스트림
  * 스트림 중 가장 간단한 작업
  * stream 메서드 : 스트림을 반환
* 스트림의 정의
  * 데이터 처리 연산을 지원하도록 소스에서 추출된 연속된 요소
  * 연속된 요소
    * 특정 요소 형식으로 이루어진 연속된 값 집합의 인터페이스를 제공
    * 컬렉션의 주제는 데이터이고, 스트림의 주제는 계산
  * 소스
    * 데이터 제공 소스로부터 데이터를 소비
    * 정렬된 컬렉션으로 스트림을 생성하면, 정렬이 그대로 유지됨
  * 데이터 처리 연산
    * filter, map, reduce, find, match, sort 등
    * 데이터 조작 가능
    * 순차적으로 또는 병렬로 실행 가능
* 스트림의 특징
  * 파이프라이닝
    * 스트림 연산끼리 연결해서 커다란 파이프라인 구성 가능
    * laziness, short-circuiting과 같은 최적화도 얻을 수 있음
    * 데이터베이스 질의와 비슷
  * 내부 반복
    * 내부 반복을 지원
~~~
import static java.util.stream.Collectors.toList;

List<String> threeHighCaloricDishNames = 
	menu.stream() //  데이터 소스는 요리 리스트(menu). 데이터 소스는 연속된 요소를 스트림에 제공
	.filter(d -> d.getCalories() > 300)
	.map(Dish::getName)
	.limit(3)
	.collect(toList()); // 파이프라인을 처리하여 결과를 반환(List)
	// filter, map, limit, collect로 이어지는 데이터 처리 연산 적용 (서로 파이프라인 형성)
~~~
* filter
  * 람다를 인수로 받아 스트림에서 특정 요소를 제외
> 선택하는게 맞지 않나?
* map
  * 한 요소를 다른 요소로 변환하거나 정보를 추출
* limit
  * 스트림 크기를 축소
* collect
  * 스트림을 다른 형식으로 변환
## 4.3 스트림과 컬렉션
* 공통점
  * 연속된(순차적으로 값에 접근) 요소 형식의 값을 저장하는 자료구조의 인터페이스 제공
* 차이점 (데이터를 언제 계산하느냐)
  * 컬렉션
    * 자료구조가 포함하는 모든 값을 메모리에 저장
    * 컬렉션에 추가하기 전에 미리 요소 계산
    * 컬렉션에 요소를 추가하거나 삭제 가능
    * 연산을 수행할 때마다 컬렉션의 모든 요소를 메모리에 저장해야 함
  * 스트림
    * 요청할 때만 요소를 계산하는 고정된 자료구조
    * 스트림에 요소를 추가하거나 제거 불가능
    * 사용자가 요청하는 값만 스트림에서 추출
### 4.3.1 딱 한 번만 탐색할 수 있다!
* 스트림도 한 번만 탐색할 수 있음
* 탐색된 스트림의 요소는 소비됨
* 한 번 탐색한 요소를 다시 탐색하려면 초기 데이터 소스에서 새로운 스트림을 만들어야 함
* 만일 데이터 소스가 I/O 채널이라면, 소스를 반복 사용할 수 없으므로 새로운 스트림들 만들 수 없음
~~~
List<String> title = Arrays.asList("Java8", "In", "Action");
Stream<String> s = title.stream();
s.forEach(System.out::println);
s.forEach(System.out::println); // java.lang.IllegalStateException // 스트림이 이미 소비되었거나 닫힘
~~~
### 4.3.2 외부 반복과 내부 반복
* 컬렉션
  * 외부 반복 : 사용자가 직접 요소를 반복
* 스트림
  * 내부 반복 : 반복을 알아서 처리하고, 결과 스트림 값을 어딘가에 저장
~~~
// 예제 4-1 컬렉션 : for-each
List<String> names = new ArrayList<>();
for(Dish d: menu) {
	names.add(d.getName());
}

// 예제 4-2 컬렉션 : Iterator
List<String> names = new ArrayList<>();
Iterator<Dish> iterator = menu.iterator();
while(iterator.hasNext()) {
	Dish d = iterator.next();
	names.add(d.getName());
}

// 예제 4-3 스트림 : 내부 반복
List<String> names3 = menu.stream().map(Dish::getName).collect(Collectors.toList());
~~~
* 스트림 라이브러리의 내부 반복은 데이터 표현과 하드웨어를 활용한 병렬성 구현을 자동으로 선택
## 4.4 스트림 연산
* 중간 연산
  * 서로 연결되어 파이프라인 형성하는 스트림 연산
  * filter, map, limit
* 최종 연산
  * 파이프라인을 실행한 다음 스트림을 닫는 연산
  * collect
### 4.4.1 중간 연산
* 다른 스트림을 반환
* 최종 연산을 스트림 파이프라인에서 실행하기 전까지는 아무 연산도 수행하지 않음
* 중간 연산을 합친 다음 최종 연산으로 한 번에 처리
~~~
List<String> names4 = menu.stream()
			.filter(d -> {
				System.out.println("filtering "+d.getName());
				return d.getCalories() > 300;
				})
			.map(d -> {
				System.out.println("mapping "+d.getName());
				return d.getName();
				})
			.limit(3)
			.collect(Collectors.toList());
System.out.println(names4);

/**
 * 결과
 * filtering pork
 * mapping pork
 * filtering beef
 * mapping beef
 * filtering chicken
 * mapping chicken
 * [pork, beef, chicken]
 */
~~~
* 최적화 효과
  * limit연산, 쇼트서킷
  * 루프 퓨전 : filter와 map은 서로 다른 연산이지만, 한 과정으로 병합
### 4.4.2 최종 연산
* 스트림 파이프라인에서 결과를 도출
* List, Integer, void 등 스트림 이외의 결과가 반환
> 퀴즈 4-1 중간 연산과 최종 연산<br>
> long count = menu.stream()<br>
>                  .filter(d -> d.getCalories() >300) // 중간<br>
>                  .distinct() // 중간<br>
>                  .limit(3) // 중간<br>
>                  .count(); // 최종
### 4.4.3 스트림 이용하기
* 요약
  * 데이터 소스
  * 중간 연산
    * filter, map, limit, sorted, distinct
  * 최종 연산
    * forEach(void 반환), count(long 반환), collect(List, Map, Integer 등 Collection 반환)