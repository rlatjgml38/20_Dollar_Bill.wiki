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
