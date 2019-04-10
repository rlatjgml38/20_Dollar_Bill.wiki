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
### 5.7.1 값으로 스트림 만들기
* Stream.of : 임의의 수를 인수로 받는 정적 메서드
~~~
// 문자열 스트림을 만들고, 모두 대문자로 변환 후 하나씩 출력
Stream.of("Java 8 ", "Lambdas ", "In ", "Action").map(String::toUpperCase).forEach(System.out::println);
// 스트림 비우기
Stream<String> emptyStream = Stream.empty();
~~~
### 5.7.2 배열로 스트림 만들기
* Arrays.stream : 배열을 인수로 받는 정적 메서드
~~~
// int로 이루어진 배열을 IntStream으로 변환해서 전체를 합함
int[] numbers = {2, 3, 5, 7, 11, 13};
int sum = Arrays.stream(numbers).sum();
~~~
### 5.7.3 파일로 스트림 만들기
* java.nio.file.Files의 많은 정적 메서드가 스트림을 반환
* Files.lines : 주어진 파일의 행 스트림을 문자열로 반환
~~~
// 파일에서 고유한 단어 수를 찾는 프로그램
long uniqueWords = 0;
try {
	Stream<String> lines = Files.lines(Paths.get("data.txt"), Charset.defaultCharset())) {
		uniqueWords = lines.flatMap(line -> Arrays.stream(line.split(" ")))
				.distinct()
				.count();
	}
} catch(IOException e) { }
~~~
### 5.7.4 함수로 무한 스트림 만들기
