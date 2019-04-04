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
