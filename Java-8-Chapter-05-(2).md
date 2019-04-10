# 5. 스트림 활용
## 5.6 숫자형 스트림
* reduce 메서드로 스트림 요소의 합을 구하는 예제
~~~
int calories = menu.stream().map(Dish::getCalories).reduce(0, Integer::sum);
~~~
* 박싱 비용이 숨어있음
* 합계를 계산하기 전에 Integer를 기본형으로 언박싱해야 함
* 하지만 map 메서드가 Stream<T>를 생성하기 때문에 직접 sum 메서드를 호출할 수는 없음
### 5.6.1 기본형 특화 스트림
* IntStream : int 요소에 특화
* DoubleStream : double 요소에 특화
* LongStream : long 요소에 특화
* sum, max 등과 같은 숫자 관련 리듀싱 연산 수행 메서드를 제공
* 다시 객체 스트림으로 복원하는 기능도 제공
#### 숫자 스트림으로 매핑
* mapToInt, mapToDouble, mapToLong : Stream<T> 대신 특화된 스트림 반환
~~~
int calories = menu.stream().mapToInt(Dish::getCalories).sum();
~~~
* 스트림이 비어있으면 sum은 기본값 0을 반환
#### 객체 스트림으로 복원하기
* 숫자 스트림을 만든 다음에 원 상태인 특화되지 않은 스트림으로 복원
* boxed 메서드를 이용해서 특화 스트림을 일반 스트림으로 변환
~~~
Stream<Integer> stream = menu.stream().mapToInt(Dish::getCalories).boxed();
~~~
#### 기본값: OptionalInt
* 스트림 요소가 없는 상황과 실제 최댓값이 0인 상황을 구별하기
* Optional 클래스 사용 : 값이 존재하는지 여부를 가리킬 수 있음
* Optional을 Integer, String 등의 레퍼런스 형식으로 파라미터화 가능
* OptionalInt, OptionalDouble, OptionalLong 세 가지 기본형 특화 스트림 버전도 제공
~~~
int max = menu.stream().mapToInt(Dish::getCalories).max().orElse(1);
~~~
* OptionalInt를 이용하여 최댓값이 없는 상황에서 사용할 기본값을 명시적으로 정의 가능
### 5.6.2 숫자 범위
* range : 시작값과 종료값이 결과에 포함되지 않음
* rangeClosed : 시작값과 종료값이 결과에 포함
~~~
int evenNumber = IntStream.rangeClosed(1, 100).filter(n -> n%2==0).count();
~~~
## 5.7 스트림 만들기
