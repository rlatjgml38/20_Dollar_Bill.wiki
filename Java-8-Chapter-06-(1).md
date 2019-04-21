# 6 스트림으로 데이터 수집
* 스트림의 연산
  * 중간연산
    * filter, map
    * 한 스트림을 다른 스트림으로 변환
    * 여러 연산을 연결
    * 스트림 파이프라인을 구성
    * 스트림의 요소를 소비하지 않음
  * 최종연산
    * count, findFirst, forEach, reduce
    * 스트림의 요소를 소비
    * 최종 결과 도출
    * 스트림 파이프라인을 최적화하면서 계산 과정을 짧게 생략
* collect
  * 다양한 요소 누적 방식을 인수로 받아서 스트림을 최종 결과로 도출하는 리듀싱 연산 수행 가능
## 6.1 컬렉터란 무엇인가?
* groupingBy를 이용해서 '각 키 버킷, 각 키 버킷에 대응하는 요소 리스트를 값으로 포함하는 Map을 생성'
### 6.1.1 고급 리듀싱 기능을 수행하는 컬렉터
* 컬렉터
  * collect로 결과를 수집하는 과정을 간단하면서도 유연한 방식으로 정의할 수 있음
  * 함수를 요소로 변환할 때 적용
  * 최종 결과를 저장하는 자료구조에 값을 누적
* Collectors 유틸리티 클래스
  * 자주 사용하는 컬렉터 인스턴스를 손쉽게 생성할 수 있는 정적 팩토리 메서드 제공
  * toList() : 스트림의 모든 요소를 리스트로 수집
### 6.1.2 미리 정의된 컬렉터
* Collectors 메서드의 기능
  * 리듀싱, 요약 : 트랜잭션 리스트에서 트랜잭션 총합을 찾는 등 다양한 계산 수행
  * 요소 그룹화 : 다수준으로 그룹화하거나, 각각의 결과에 추가로 리듀싱 연산을 적용할 수 있도록 다양한 컬렉터 조합
  * 요소 분할 : 프레디케이트를 그룹화 함수로 사용 (한 개의 인수를 받아 boolean을 반환)
## 6.2 리듀싱과 요약
~~~
// 메뉴에서 요리 수를 계산
long howManyDishes = menu.stream().collect(Collectors.counting());
long howManyDishes = menu.stream().count();
~~~
~~~
// 앞으로는 모두 임포트 한 것으로 가정
import static java.util.stream.Collectors.*;
~~~
### 6.2.1 스트림값에서 최댓값과 최솟값 검색
* Collectors.maxBy, Collectors.minBy
  * 스트림의 최댓값, 최솟값 계산
  * Comparator를 인수로 받음
~~~
Comparator<Dish> dishCaloriesComparator = Comparator.comparingInt(Dish::getCalories);
Optional<Dish> mostCaloriesDish = menu.stream().collect(maxBy(dishCaloriesComparator));
~~~
* Optional : 값을 포함하거나 포함하지 않을 수 있는 컨테이너
### 6.2.2 요약 연산
* summingInt
  * 객체를 int로 매핑하는 함수를 인수로 받음
  * 인수로 전달된 함수는 객체를 int로 매핑한 컬렉터를 반환
  * 요약
  * summingLong, summingDouble
~~~
int totalCalories = menu.stream().collect(summingInt(Dish::getCaloiries));
~~~
* 숫자 집합의 평균 계산
  * averagingInt, averagingDouble, averagingLong
~~~
int avgCalories = menu.stream().collect(averagingInt(Dish::getCalories));
~~~
* summarizingInt
  * 요소 수, 요리의 칼로리 합계, 평균, 최댓값, 최솟값 등 계산
  * IntSummaryStatistics 클래스로 모든 정보가 수집
  * summarizingLong, summarizingDouble
  * LongSummaryStatistics, DoubleSummaryStatistics
~~~
IntSummaryStatistics menuStatistics = menu.stream().collect(summarizingInt(Dish::getCalories));
~~~
### 6.2.3 문자열 연결
* joining
  * 스트림의 각 개체에 toString 메서드를 호출해서 추출한 모든 문자열을 하나의 문자여롤 연결해서 반환
  * 연결된 두 요소 사이에 구분자 삽입 가능
~~~
String shortMenu = menu.stream().map(Dish::getName).collect(joining());

// Dish 클래스가 요리명을 반환하는 toString 메서드를 포함한 경우
String shortMenu = menu.stream().collect(joining());

// 구분자 삽입
String shortMenu = menu.stream().collect(joining(", "));
~~~
### 6.2.4 범용 리듀싱 요약 연산
* reducing
  * 지금까지의 모든 컬렉터를 정의 가능
  * 범용 팩토리 메서드
  * 이전 예제에서는 프로그래밍적 편의성과 가독성 떄문에 특화된 컬렉터 사용
  * 세 개의 인수를 받음
    1. 연산의 시작값 (스트림에 인수가 없을 떄는 반환값)
    2. 요리를 칼로리 정수로 변환하는 변환 함수
    3. 같은 종류의 두 항목을 하나의 값으로 더하는 BinaryOperator
~~~
int totalCalories = menu.stream().collect(reducing(0, Dish::getCalories, (i, j) -> i + j));
~~~
* 한 개의 인수를 갖는 reducing
  * 스트림의 첫 번째 요소를 첫 번째 인수로 받음
  * 자신을 그대로 반환하는 항등 함수를 두 번째 인수로 받음
  * Optional<Dish> 객체를 반환
~~~
Optional<Dish> mostCalorieDish = menu.stream().collect(reducing((d1, d2 -> d1.getCalories() > d2.getCalories() ? d1 : d2));
~~~
> collect와 reduce
> * collect : 도출하려는 결과를 누적하는 컨테이너를 바꾸도록 설계된 메서드
> * reduce : 두 값을 하나로 도출하는 불변형 연산
> * 가변 컨테이너 관련 작업이면서 병렬성을 확보하려면 collect 메서드로 리듀싱 연산을 구현하는 것이 바람직 함
#### 컬렉션 프레임워크 유연성: 같은 연산도 다양한 방식으로 수행할 수 있다!
~~~
int totalCalories = menu.stream().collect(reducing(0, Dish::getCalories, (i, j) -> i + j));
int totalCalories = menu.stream().collect(reducing(0, Dish::getCalories, Integer::sum));
int totalCalories = menu.stream().map(Dish::getCalories).reduce(Integer::sum).get();
int totalCalories = menu.stream().mapToInt(Dish::getCalories).sum(); // 가독성과 성능이 가장 좋음
~~~
~~~
long howManyDishes = menu.stream().collect(Collectors.counting());

public static <T> Collector<T, ?, Long> counting() {
	return reducing(0L, e -> 1L, Long::sum);
}
~~~
> 제네릭 와일트카드 '?' : 누적자의 형식이 자유로움을 의미
#### 자신의 상황에 맞는 최적의 해법 선택
* 컬렉터
  * 단점 : 코드가 더 복잡
  * 장점 : 재사용성과 커스터마이즈 가능성을 제공하는 높은 수준의 추상화와 일반화를 얻을 수 있음
> 퀴즈 6-1 리듀싱으로 문자열 연결하기
> ~~~
> String shortMenu = menu.stream().map(Dish::getName).collect(joining());
> String shortMenu = menu.stream().map(Dish::getName).collect(reducing((s1, s2) -> s1+s2)).get();
> String shortMenu = menu.stream().collect(reducing("", Dish::getName, (s1, s2) -> s1+s2));
> ~~~
## 6.3 그룹화
* 하나 이상의 특성으로 분류해서 그룹화
* Collections.groupingBy
~~~
Map<Dish.Type, List<Dish>> dishesByType = menu.stream().collect(groupingBy(Dish::getType));

public enum CaloricLevel {DIET, NORMAL, FAT}
Map<CaloricLevel, List<Dis>> dishesByCaloricLevel = menu.stream().collect(
	groupingBy(dish -> {
		if (dish.getCalories() <= 400)
			return CaloricLevel.DIET;
		else if (dish.getCalories() <= 700)
			return CaloricLevel.NORMAL;
		else
			return CaloricLevel.FAT;
	}));
~~~
* 분류 함수 : 스트림이 그룹화되는 기준이 되는 함수
### 6.3.1 다수준 그룹화
* 요리 종류와 칼로리 두 가지 기준으로 동시에 그룹화 가능
* Collectors.groupingBy를 이용해서 항목을 다수준으로 그룹화 가능
* 일반적인 분류 함수와 컬렉터를 인수로 받음
~~~
Map<Dish.Type, Map<CaloricLevel, List<Dish> dishesByTypeCaloricLevel = menu.stream().collect(
	groupingBy(Dish::getType, 
		groupingBy(dish -> {
			if (dish.getCalories() <= 400)
				return CaloricLevel.DIET;
			else if (dish.getCalories() <= 700)
				return CaloricLevel.NORMAL;
			else
				return CaloricLevel.FAT;
		})));
~~~
* n수준 그룹화의 결과는 n수준 트리 구조로 표현되는 n수준 맵
### 6.3.2 서브그룹으로 데이터 수집
* 첫 번째 groupingBy로 넘겨주는 컬렉터의 형식은 제한이 없음
* groupingBy(f)는 groupingBy(f, toList())의 축양형
~~~
// 요리의 종류를 분류하는 컬렉터로 메뉴에서 가장 높은 칼로리를 가진 요리를 찾기
Map<Dish.Type, Optional<Dish>> mostCaloricByType = menu.stream().collect(
	groupingBy(Dish::getType, maxBy(comparingInt(Dish::getCalories))));
~~~
> Note에 있는 내용 모르겠음..<br>
> reducing 컬렉터는 절대 Optional.empty()를 반환하지 않음<br>
> 굳이 Optional 래퍼를 사용할 필요가 없음
#### 컬렉터 결과를 다른 형식에 적용하기
* Collectors.collectingAndThen : 컬렉터가 반환한 결과를 다른 형식으로 활용 가능
* 적용할 컬렉터와 변환 함수를 인수로 받아 다른 컬렉터를 반환
~~~
// 각 서브그룹에서 가장 칼로리가 높은 요리 찾기
Map<Dish.Type, Dish> mostCaloricByType = menu.stream().collect(
	groupingBy(Dish::getType, collectingAndThen(
		maxBy(comparingInt(Dish::getCalories)), Optional::get)));
~~~
#### groupingBy와 함께 사용하는 다른 컬렉터 예제
* 스트림에서 가은 그룹으로 분류된 모든 요소에 리듀싱 작업을 수행할 때는 groupingBy에서 두 번째 인수로 전달한 컬렉터를 사용
~~~
Map<Dish.Type, Integer> totalCaloriesByType = menu.stream().collect(
	groupingBy(Dish::getType, summingInt(Dish::getCalories)));
~~~
* mapping 메서드로 만들어진 컬렉터도 groupingBy와 자주 사용
~~~
Map<Dish.Type, Set<CaloricLevel>> caloricLevelsByType = menu.stream().collect(
	groupingBy(Dish::getType, mapping(dish -> {
		if (dish.getCalories() <= 400)
			return CaloricLevel.DIET;
		else if (dish.getCalories() <= 700)
			return CaloricLevel.NORMAL;
		else
			return CaloricLevel.FAT;
	}, toSet())));
~~~
* toCollection을 이용하면 원하는 방식으로 결과 제어 가능
~~~
Map<Dish.Type, Set<CaloricLevel>> caloricLevelsByType = menu.stream().collect(
	groupingBy(Dish::getType, mapping(dish -> {
		if (dish.getCalories() <= 400)
			return CaloricLevel.DIET;
		else if (dish.getCalories() <= 700)
			return CaloricLevel.NORMAL;
		else
			return CaloricLevel.FAT;
	}, toCollection(HashSet::new))));
~~~