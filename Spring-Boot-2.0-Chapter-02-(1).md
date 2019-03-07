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
	...
	compile 'org.springframework.boot:spring-boot-starter-tomcat'
	compile ('org.springframework.boot:spring-boot-starter-webflux') {
		exclude group: 'org.springframework.boot',
		module: 'spring-boot-starter-reactor-netty'
	}
	...
}
~~~
* spring-boot-starter-webflux에서 spring-boot-starter-reactor-netty를 제외하고 클래스패스에서 제거
* spring-boot-starter-tomcat이 클래스패스에 추가
* 스프링 부트의 TomcatAutoConfiguration이 시작되고, TomcatReactiveWebServerFactory를 사용해 작동하도록 컨테이너 구성
* 사용 가능한 다른 컨테이너
  * 제티 Jetty
  * 언더토우 Undertow
## 리액티브 스프링 웹 플럭스와 고전적인 스프링 MVC 비교하기
* 스프링 MVC
  * 자바 커뮤니티에서 가장 많이 사용되는 웹 프레임워크 중 하나
  * spring-webmvc
* 스프링 웹 플럭스
  * 스프링 프레임워크의 대체 모듈
  * 웹 요청을 리액티브적으로 처리하는데 중점을 둠
  * 이점
    * 동일한 패러다임과 함께 @MVC와 동일한 어노테이션 사용
    * 입출력에서 리액터 타입(모노, 플럭스)을 지원
  * spring-webflux
### 왜 스프링이 이것을 하고 있는가?
* 스프링 MVC는 자바 EE의 서블릿 스펙 위에 구축됨
* 본질적으로 블로킹 및 동기
* 비동기 진원은 이후 버전에서 추가
* 난블로킹에 대한 필요성은 무시
* HTTP 상태 코드, ResponseBody, @GetMapping, @PostMapping, @DeleteMapping, @PutMapping 어노테이션과 같은 특정 사항은 두 모듈에서 모두 사용
## 모노/플럭스-기반 엔드포인트 표시
~~~
// HTTP GET
@GetMapping(API_BASE_PATH + "/images")
Flux<Image> images() {
	return Flux.just(
		new Image("1", "learning-spring-boot-cover.jpg"),
		new Image("2", "learning-spring-boot-2nd-edition-cover.jpg"),
		new Image("3", "bazinga.png")
	);
}
~~~
* Flux.just() : 목록을 리턴
* Flux<Image> 리액터 타입을 리턴하고, 적절한 시기에 플로를 구독하는 책임은 스프링에게..
~~~
// Image 데이터 타입 정의
@Data
@NoArgsConstructor
public class Image {
	private String id;
	private String name;
	
	public Image(String id, String name) {
		this.id = id;
		this.name = name;
	}
}
~~~
* @Data : 접근자, toString, hashCode, equals 및 모든 non-final 필드에 대한 설정자를 생성하는 롬복 어노테이션
* @NoArgsConstructor : 인수가 없는 생성자를 생성하는 롬복 어노테이션
~~~
// HTTP POST
@PostMapping(API_BASE_PATH + "/images")
Mono<Void> create(@RequestBody Flux<Image> images) {
	return images.map(
			image -> {log.info("We will save " + image + " to a Reactive database soon!");
			return image;
	}).then();
}
~~~
* @PostMapping
  * 이 메서드가 HTTP POST 호출에 응답
  * 경로가 어노테이션에 나열됨
* @RequestBody : HTTP 요청 본문에서 데이터를 가져오도록 스프링에 지시
* 수신 데이터의 컨테이너 : Image 객체의 또 다른 Flux
* map
  * 데이터를 소비하기 위해 매핑
  * 로그를 기록
  * 원본 Image를 다음 단계로 전달
* Flux.then()
  * 이 로깅 오퍼레이션을 promise(비동기 처리를 위한 객체 이름)와 함께 처리
  * Mono<Void>를 제공
  * 스프링 웹 플럭스는 클라이언트가 요청할 떄 결과를 구독하여 프라미스를 잘 이행할 것
### 실행, JSON 제출, 결과 확인
* HTTPie (https://httpie.org)
* http --json -v POST localhost:8080/api/images id=10 name=foo
> HTTPie 설치 안함
### 로그 레벨 변경
* application.properties를 application.yml로 변경
~~~
logging:
  level:
    io:
      netty: DEBUG
      reactor: DEBUG
~~~
* 네티와 프로젝트 리액터에서 DEBUG 레벨 메시지를 밷어내게 함
* 요청이나 결과가 많은 경우 DEBUG 로그는 애플리케이션을 중단시킬 수 있음
* http://localhost:8080/api/images