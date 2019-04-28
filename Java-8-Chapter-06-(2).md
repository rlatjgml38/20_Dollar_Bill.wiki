# 6 스트림으로 데이터 수집
## 6.4 분할
* 분할 함수라 불리는 프레디케이트를 분류함수로 사용하는 특수한 그룹화 기능
* 맵의 키 형식은 Boolean
* 최대 두 개의 그룹으로 분류
~~~
// 채식요리와 채식이 아닌 요리로 분류
Map<Boolean, List<Dish>> partitionedMenu = menu.stream().collect(partitioningBy(Dish::isVegetarian));
List<Dish> vegetarianDishes = partitionedMenu.get(true);
List<Dish> vegetarianDishes = menu.stream().filter(Dish::isVegetarian).collect(Collectors.toList());
~~~
### 6.4.1 분할의 장점
* 분할 함수가 반환하는 참, 거짓 두 가지 요소의 스트림 리스트를 모두 유지
* 컬렉터를 두 번째 인수로 전달할 수 있음
~~~
Map<Boolean, Map<Dish.Type, List<Dish>>> vegetarianDishesByType = menu.stream()
		.collect(partitioningBy(Dish::isVegetarian, groupingBy(Dish::getType)));
Map<Boolean, Dish> mostCaloricPartitionedByBegetarian = menu.stream()
		.collect(partitioningBy(Dish::isVegetarian, collectingAndThen(maxBy(comparingInt(Dish::getCalories)), Optional::get));
~~~
* 다수준으로 분할하는 기법도 있음
> 퀴즈 6-2 partitioningBy 사용
> ~~~
> // {true = {true = {}, false = []}, false = {true = {}, false = {}}}
> menu.stream().collect(partitioningBy(Dish::isVegetarian), partitioningBy(d -> d.getCalories() > 500)));
> // Dish::getType은 boolean을 반환하지 않음
> menu.stream().collect(partitioningBy(Dish::isVegetarian), partitioningBy(Dish::getType)));
> // {true = n, false = m}
> menu.stream().collect(partitioningBy(Dish::isVegetarian), counting());
> ~~~
### 6.4.2 숫자를 소수와 비소수로 분할하기
~~~
// 정수 n을 인수로 받아서 2에서 n까지의 자연수를 소수와 비소수로 나눔
// n이 소수인지 아닌지 판단하는 프레디케이트
public boolean isPrime(int candidate) {
	return IntStream.range(2, candidate).nonMatch(i -> candidate % i == 0); // range는 candidate 포함 X
}
// 소수의 대상을 주어진 수의 제곱근 이하의 수로 제한
public boolean isPrime(int candidate) {
	int candidateRoot = (int) Math.sqrt((double) candidate);
	return IntStream.rangeClosed(2, candidateRoot).nonMatch(i -> candidate % i == 0); // rangeClosed는 candidateRoot 포함
}
// n개의 숫자를 포함하는 스트림을 만들고, 소수와 비소수로 분류
public Map<Boolean, List<Integer>> partitionPrimes(int n) {
	return IntStream.rangeClosed(2, n).boxed().collect(partitioningBy(candidate -> isPrime(candidate)));
}
~~~
#### Collectors 클래스의 정적 팩토리 메서드
~~~
List<Dish> dishes = menuStream.collect(toList());
Set<Dish> dishes = menuStream.collect(toSet());
Collection<Dish> dishes = menuStream.collect(toCollection(), ArrayList::new));
long howManyDishes = menuStream.collect(counting());
int totalCalories = menuStream.collect(summingInt(Dish:getCalories));
double avgCalories = menuStream.collect(averagingDouble(Dish:getCalories));
IntSummaryStatistics menuStatistics = menuStream.collect(summarizingInt(Dish::getCalories));
String shortMenu = menuStream.map(Dish::getName).collect(joining(", "));
Optional<Dish> fattest = menuStream.collect(maxBy(comparingInt(Dish::getCalories)));
Optional<Dish> lightest = menuStream.collect(minBy(comparingInt(Dish::getCalories)));
int totalCalories = menuStream.collect(reducing(0, Dish::getCalories, Integer::sum));
int howManyDishes = menuStream.collect(collectingAndThen(toList(), List::size));
Map<Dish.Type, List<Dish>> dishesByType = menuStream.collect(groupingBy(Dish::getType));
Map<Boolean, List<Dis>> vegetarianDishes = menuStream.collect(partitioningBy(Dish::isVegetarian));
~~~
## 6.5 Collector 인터페이스
~~~
// Collector 인터페이스
public interface Collector<T, A, R> {
	Supplier<A> supplier();
	BiConsumer<A, T> accumulator();
	Function<A, R> finisher();
	BinaryOperator<A> combiner();
	Set<Characteristics> characteristics();
}
~~~
* T : 수집될 스트림 항목의 제네릭 형식
* A : 수집 과정에서 중간 결과를 누적하는 객체의 형식
* R : 수집 연산 결과 객체의 형식 (대개 컬렉션 형식)
### 6.5.1 Collector 인터페이스의 메서드 살펴보기
#### supplier 메서드: 새로운 결과 컨테이너 만들기
* 빈 결과로 이루어진 Supplier 반환
#### accumulator 메서드: 결과 컨테이너에 요소 추가하기
* 리듀싱 연산을 수행하는 함수를 반환
#### finisher 메서드: 최종 변환값을 결과 컨테이너로 적용하기
* 스트림 탐색을 끝내고 누적자 객체를 최종 결과로 변환하면서 누적 과정을 끝낼 때 호출할 함수를 반환
#### combiner 메서드: 두 결과 컨테이너 병합
* 스트림의 서로 다른 서브파트를 병렬로 처리할 때 누적자가 이 결과를 어떻게 처리할지 정의
* 스트림의 리듀싱을 병렬로 수행 가능
* 스트림으 ㅣ병렬 리듀싱 수행 과정
  1. 스트림의 분할 조건과 다를 때 까지 원래 스트림을 재귀적으로 분할
  2. 모든 서브스트림의 각 요소에 리듀싱 연산을 순차적으로 적용
  3. combiner가 반환하는 함수로 모든 부분 결과를 쌍으로 합침
#### Characteristics 메서드
* 컬렉터의 연산을 정의하는 Characteristics 형식의 불변 집합을 반환
* 스트림을 병렬로 리듀스 할 것인지, 병렬로 리듀스 한다면 어떤 최적화를 선택해야 할지 힌트 제공
* 열거형 (아래 항목 포함)
  * UNORDERED
    * 리듀싱 결과는 스트림 요소의 방문 순서나 누적 순서에 영향을 받지 않음
  * CONCURRENT
    * 다중 스레드에서 accumulator 함수를 동시에 호출 가능
    * 스트림의 병렬 리듀싱 수행 가능
    * 요소의 순서가 무의미한 상황에서만 병렬 리듀싱 수행 가능
  * IDENTITY_FINISH
    * 리듀싱 과정에서 최종 결과로 누적자 객체를 바로 사용 가능
    * A를 R로 안전하게 형 변환 가능
### 6.5.2 응용하기
~~~
List<Dish> dishes = menuStream.collect(new ToListCollector<Dish>()); // 
List<Dish> dishes = menuStream.collect(toList()); // 팩토리
~~~
#### 컬렉터 구현을 만들지 않고도 커스텀 수집 수행하기
* IDENTITY_FINISH 수집 연산에서는 Collector 인터페이스를 완전히 새로 구현하지 않고도 같은 결과를 얻을 수 있음
~~~
List<Dish> dishes = menuStream.collect(
		ArrayList::new, // supplier
		List::add, // accumulator
		List::addAll); // cominer
~~~
* 간결하고 축약되어있으나, 가독성은 떨어짐
* Characteristics를 전달할 수 없음
* IDENTITY_FINISH와 CONCURRENT지만 UNORDERED는 아닌 컬렉터로만 동작
## 6.6 커스텀 컬렉터를 구현해서 성능 개선하기
~~~
public Map<Boolean, List<Integer>> partitionPrimes(int n) {
	return IntStream.rangeClosed(2, n).boxed().collect(partitioningBy(candidate -> isPrime(candidate)));
}
public Map<Boolean, List<Integer>> partitionPrimesWithCustomCollector(int n) {
	return IntStream.rangeClosed(2, n).boxed().collect(new PrimeNumbersCollector());
}
~~~
