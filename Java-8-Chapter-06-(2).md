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
~~~
// Stream<T>의 모든 요소를 List<T>로 수집하는 ToListCollector<T> 클래스
public class ToListCollector<T> implements Collector<T, List<T>, List<T>> {
	public Supplier<List<T>> supplier() {
		return () -> new ArrayList<T>(); // return ArrayList::new;
	}
	public BiConsumer<List<T>, T> accumulator() {
		return (list, item) = list.add(item); // return List::add;
	}
	public Function<List<T>, List<T>> finisher() {
		return Function.identity();
	}
}
~~~
