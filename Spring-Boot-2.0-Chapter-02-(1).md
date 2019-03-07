# 스프링 부트 리액티브 웹
* 사용자가 사진을 업로드하고 의견을 쓸 수 있는 소셜 미디어 애플리케이션 구축
## 스프링 이니셜라이저를 이용한 리액티브 웹 애플리케이션 생성하기
![image](https://user-images.githubusercontent.com/48019174/53960682-3d09e000-412a-11e9-9354-35bc6a4455e0.png)
~~~
// build.gradle
plugins {
	id 'org.springframework.boot' version '2.2.0.BUILD-SNAPSHOT'
	id 'java'
}

dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-webflux'
	implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
	compile 'org.synchronoss.cloud:nio-multipart-parser:1.1.0'
	compileOnly 'org.projectlombok:lombok'
	annotationProcessor 'org.projectlombok:lombok'
	testImplementation 'org.springframework.boot:spring-boot-starter-test'
	testImplementation 'io.projectreactor:reactor-test'
}
~~~
* spring-boot-starter-webflux : 리액티브 스프링 웹 애플리케이션 기반
* spring-boot-starter-thymeleaf : 타임리프 템플릿 엔진 도입
* nio-multipart-parser : Synchronoss의 서드파티 라이브러리로 리액티브 mulpart 파일 업로드 지원
* lombok : 가변 그리고 불변인 벨류 객체를 만드는 데 유용한 라이브러리
* spring-boot-starter-test : 테스트 라이브러리 모음
* id 'org.springframework.boot' version '2.2.0.BUILD-SNAPSHOT'
  * 스프링 부트의 버전
  * 의존성 상단에 지정
  * 그래들 빌드는 의존성 관리 기능을 포함하고 있는 스프링 팀의 디펜던시 매니지먼트 그래들 플러그인을 사용
  * 메이븐 BOMs를 소비하는 동시에 직접 및 전이적 의존성을 처리하는 기능 포함
## 리액티브 프로그래밍의 원리 배우기
* 스프링 프레임워크 5의 리액티브를 이용
### 리액티브 애플리케이션
* 난블로킹, 비동기 오퍼레이션
  * 비동기 : 폴링이나 백엔드 이벤트에 의해 답변이 나중에 제공된다는 것
  * 난블로킹 : 응답을 기다리지 않는다는 것
* 결과가 나온느 동안 스레드를 유지하지 않고 다른 호출을 서비스 가능
* 배압(backpressure)을 도입한 리액티브 스트림즈
  * 배압 : 볼륨 컨트롤
  * 푸시 기반 솔루션 대신 풀 기반 매커니즘을 사용해 전송되는 데이터 양을 제어
~~~
// ex 1
public interface MyRepository {
	List<Image> findAll();
}
~~~
* ex 1 : 그냥 반봅
~~~
// ex 2
public interface MyRepository {
	Page<Image> findAll(Pageable p); // Page 타입은 Iterable 인터페이스 구현
}
~~~
* ex 2 : 반복이 가능하지만, API에 파라미터를 전달해 페이지의 크기와 원하는 페이지를 지정
~~~
// ex 3
public interface MyRepository {
	Flux<Image> findAll();
}
~~~
* ex 3
  * 리액티브 스트림
  * 클라이언트가 가져올 항목 수를 선택할 수 있게 해주는 컨테이너를 리턴
## 리액터 타입 소개
### 리액티브 스트림즈
* 아직 초기 버전
* 애플리케이션을 빌드하는 데 별로 효과적이지 않음
### 프로젝트 리액터
* 스프링 프레임워크 5에서 리액티브 프로그래밍 모델에 사용하는 핵심 라이브러리
~~~
Flux.just("alpha", "bravo", "charlie");
~~~
* Flux
  * 리액터의 기본 타입
  * 0..N 아이템을 저장하는 컨테이너
  * 클라이언트가 리액티브 스트림의 subcribe() 메서드를 호출할 때 까지 그 중 어느 것도 사용 안함
  * 위 예제에서는 문자열 세트를 보유
* just()
  * 고정 컬렉션을 구성하는 정적 헬퍼 메서드
  * 다른 정적 헬퍼 : fromArray(), fromIterable(), fromStream()
  * 기존 자바 컬렉션을 쉽게 연결 가능
* 플럭스
  * 비동기적으로 제공되는 여러 값
  * 이러한 값들이 모두 같은 스레드에 도착했다고 가정할 수 없음
* 프로젝트 리액터와 리액티브 스트림즈의 지향점
  * 다중 처리, 비동기식, 난블로킹 값을 응집력 있게 처리하느 ㄴ것
* 플럭스를 소비하려면 구독하거나 프레임워크를 통해야 함
~~~
// 결과를 구독
Flux.just("alpha", "bravo", "charlie").subscribe(System.out::println); // 플럭스를 생성, 결과를 구독, 값을 화면에 출력
~~~
~~~
Flux.just(
		(Supplier<String>) () -> "alpha",
		(Supplier<String>) () -> "bravo",
		(Supplier<String>) () -> "charlie")
		.subscribe(supplier -> System.out.println(supplier.get()));
~~~
* 레이지 : 각 값을 검색하는 것은 구독까지 그리고 리액터의 onNext() 메서드를 통해 각 개별 값을 가져오는 경우에 지연됨
> 이게 무슨말?
* 함수형 프로그래밍을 기반으로 하는 160가지 이상의 오퍼레이션이 있음
~~~
// 글자 수 세기
Flux.just("alpha", "bravo", "charlie")
	.map(String::toUpperCase)
	.flatMap(s -> Flux.fromArray(s.split("")))
	.groupBy(String::toString)
	.sort((o1, o2) -> o1.key().compareTo(o2.key()))
	.flatMap(group -> Mono.just(group.key()).and(group.count()))
	.map(keyAndCount -> keyAndCout.getT1() + " => "+keyAndCount.getT2())
	.subscribe(System.out::println);
~~~
* alpha, bravo, charlie가 리액터 플럭스에 번들(묶음?)로 포함
* String::toUpperCase : 대문자로 변환
* flatMap
  * 각 항목이 개별 문자로 flatMap 됨
  * s.spring("")에 의해 [[a, l, p, h, a], [b, r, a, v, o]]와 같이 컬렉션들의 컬렉션으로 매핑
  * [a, l, p, h, a, b, r, a, v, o]와 같이 단일 컬렉션으로 병합
* groupBy : 문자열 값으로 그룹화
* sort : 키 값별로 정렬
* flatMap : 그룹 키와 카운트 값을 한 쌍의 Mono 객체로 매핑
* map : Tuple을 풀고 키와 카운트를 나타내는 문자열로 변환
* subscribe : 전체 플로를 구독하고 결과를 출력
### 모노
* 플럭스의 하위 집합인 0..1 항목의 리액터 컨테이너
* 동일한 리액티브 스트림즈 인터페이스인 Publisher를 구현
* 즉, subscribe()를 호출할 떄만 결과를 얻음
* flatMap()과 같은 플럭스와 flatMapMany()와 같은 API에는 차이점이 있음
* 위 예제에서, 그룹의 count()가 Mono<Long>에 저정되어 구독이 적용될 때 까지 그 값을 알 수 없음
* 키와 함께 번들(묶음)하고, 효율적으로 풀기 위해 매핑해야 함
> 이게 다 뭔말이야.. 앞 뒤가 왜 안맞을까;
### 일반적인 오퍼레이션
* map() : 플럭스를 동일한 크기의 다른 플럭스로 변환
* flatMap() : 하나의 플럭스를 다른 크기의 플럭스로 변환 후 중첩 제거
* filter() : 제거된 요소가 있는 더 작은 플럭스로 변환
* groupBy() : 플럭스를 번들로 구성된 하위 그룹으로 변환
* sort() : 플럭스를 정렬된 플럭스로 변환
## 임베디드 네티에서 아파치 톰캣으로 전환
* 스프링 부트는 임베디드 네티를 사용
* 다른 것으로 전환 가능
* 아파치 톰캣과 비동기 Servlet 3.1 API 사용 가능
~~~
// build.gradle 조정
dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
	implementation 'org.springframework.boot:spring-boot-starter-tomcat'
	compile 'org.synchronoss.cloud:nio-multipart-parser:1.1.0'
	compileOnly 'org.projectlombok:lombok'
	annotationProcessor 'org.projectlombok:lombok'
	testImplementation 'org.springframework.boot:spring-boot-starter-test'
	testImplementation 'io.projectreactor:reactor-test'
}
~~~
* spring-boot-starter-tomcat이 클래스패스에 추가
* 스프링 부트의 TomcatAutoConfiguration이 시작되고, TomcatReactiveWebServerFactory를 사용해 작동하도록 컨테이너 구성
> 오류남
> ~~~
> implementation 'org.springframework.boot:spring-boot-starter-webflux' {
>	exclude group: 'org.springframework.boot',
>	module: 'spring-boot-starter-reactor-netty'
>}
> ~~~
