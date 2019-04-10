# 5. 스트림 활용
## 5.1 필터링과 슬라이싱
### 5.1.1 프레디케이트로 필터링
* filter 메서드는 프레디케이트(boolean을 변환하는 함수)를 인수로 받아서 true인 모든 요소를 포함하는 스트림을 반환
~~~
List<Dish> vegetarianMenu = menu.stream().filter(Dish::isVegetarian).collect(Collectors.toList());
~~~
### 5.1.2 고유 요소 필터링
* distinct() : 중복 필터링
~~~
List<Integer> numbers = Arrays.asList(1, 2, 1, 3, 3, 2, 4);
numbers.stream().filter(i -> i%2 == 0).distinct().forEach(System.out::println);
~~~
### 5.1.3 스트림 축소
* limit(n) : 최대 n개의 요소를 반환
~~~
List<Dish> dishes = menu.stream().filter(d -> d.getCalories() >300).limit(3).collect(Collectors.toList());
~~~
### 5.1.4 요소 건너뛰기
* skip(n) : 처음 n개의 요소를 제외한 스트림을 반환
~~~
List<Dish> dishes = menu.stream().filter(d -> d.getCalories()> 300).skip(2).collect(Collectors.toList());
~~~
> 퀴즈 5-1 필터링
> ~~~
> List<Dish> dishes = menu.stream().filter(d -> d.getType()== Dish.Type.MEAT).limit(2).collect(Collectors.toList());
> ~~~
## 5.2 매핑
### 5.2.1 스트림의 각 요소에 함수 적용하기
* map() : 인수로 제공된 함수를 적용한 결과가 새로운 요소로 매핑
~~~
List<Integer> dishNameLenghts = menu.stream().map(Dish::getName).map(String::length).collect(Collectors.toList());
~~~
### 5.2.2 스트림 평면화
~~~
// map은 Stream<String[]>을 반환
words.stream().map(word -> word.split("")).distinct().collect(Collectors.toList());
~~~
* Arrays.stream() : 문자열을 받아 스트림을 만듦
~~~
words.stream().map(word -> word.split("")).map(Arrays::stream).distinct().collect(Collectors.toList());
~~~
* flatMap
  * 각 배열을 스트림의 콘텐츠로 매핑
  * 스트림의 각 값을 다른 스트림으로 만든 다음에 모든 스트림을 하나의 스트림으로 연결
~~~
words.stream().map(word -> word.split("")).flatMap(Arrays::stream).distinct().collect(Collectors.toList());
~~~
> 퀴즈 5-2 매핑
> 1. 숫자 리스트가 주어졌을 때 각 숫자의 제곱근으로 이루어진 리스트 반환
> ~~~
> numbers.stream().map(num -> num*num).collect(Collectors.toList());
> ~~~
> 2. 두 개의 map을 이용하여 두 리스트를 반복한 다음에 숫자 쌍을 만들기 (결과는 Stream<Integer[]>로 평면화)
> ~~~
> list1.stream().flatMap(l1 -> list2.stream().map(l2 -> new int[]{l1, l2})).collect(Collectors.toList());
> ~~~
> 3. 이전 예제에서 합이 3으로 나누어 떨어지는 쌍만 반환
> ~~~
> list1.stream().flatMap(l1 -> list2.stream().filter(l2 -> (l1+l2)%3==0).map(l2 -> new int[]{l1, l2})).collect(Collectors.toList());
> ~~~
## 5.3 검색과 매칭
### 5.3.1 프레디케이트가 적어도 한 요소와 일치하는지 확인
* anyMatch
~~~
menu.stream().anyMatch(Dish::isVegetarian)
~~~
### 5.3.2 프레디케이트가 모든 요소와 일치하는지 검사
* allMatch
~~~
menu.stream().allMatch(d -> d.getCalories() <1000);
~~~
* noneMatch
~~~
menu.stream().noneMatch(d -> d.getCalories() >= 1000);
~~~
### 5.3.3 요소 검색
* findAny : 임의의 요소를 반환
~~~
Optional<Dish> dish = menu.stream().filter(Dish::isVegetarian).findAny();
~~~
* Optional<T> class
  * 값의 존재 or 부재를 표현하는 컨테이너 클래스
  * isPresent() : 값을 포함하면 true, 아니면 false
  * ifPresent(Consumer<T> block) : 값이 있으면 블록 실행
  * T get() : 값이 있으면 값을 반환, 없으면 NoSuchElementException
  * T orElse(T other) : 값이 있으면 값을 반환, 없으면 기본값을 반환
~~~
menu.stream().filter(Dish::isVegetarian).findAny().ifPresent(d -> System.out.println(d.getName());
~~~
### 5.3.4 첫 번째 요소 찾기
* findFirst
~~~
Optional<Integer> first = someNumbers.stream().map(x -> x* x).filter(x -> x%3==0).findFirst();
~~~
## 5.4 리듀싱
* 모든 스트림 요소를 처리해서 값으로 도출
### 5.4.1 요소의 합
~~~
int sum=0;
for (int x : numbers) {
	sum += x;
}

int sum = numbers.stream().reduce(0, (a, b) -> a+b);

int sum = numbers.stream().reduce(0, Integer::sum);
~~~
* 초깃값 없음
  * 스트림에 아무 요소도 없을 경우 reduce는 합계를 반환할 수 없으므로 Optional 객체로 감싼 결과를 반환
~~~
Optional<Integer> sum = numbers.stream().reduce((a, b) -> a+b);
~~~
### 5.4.2 최댓값과 최솟값
~~~
Optional<Integer> max = numbers.stream().reduce(0, Integer::max);
Optional<Integer> min = numbers.stream().reduce(0, Integer::min);
~~~
> 퀴즈 5-3 리듀스
> map과 reduce를 이용하여 스트림의 요리 개수 계산
> ~~~
> menu.stream().map(m -> 1).reduce(0, Integer::sum);
> ~~~
> count() 쓰면 되는데 왜 이렇게 하나 했음
### 스트림 연산 : 상태 없음과 상태 있음
* reduce, sum, max : 결과를 누적할 내부 상태 필요
* 내부 상태 : 크기는 한정되어 있음
* sorted, distinct : 모든 요소가 버퍼에 추가되어 있어야 함
* 데이터 스트림의 크기가 크거나, 무한이라면 문제 발생 가능
## 5.5 실전 연습