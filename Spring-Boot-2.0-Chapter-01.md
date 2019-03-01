# 자바로 빠른 시작
## 시작하기
### 스프링 이니셜라이저(http://start.sping.io) <br>
![image](https://user-images.githubusercontent.com/48019174/53565338-8b543780-3b9c-11e9-8841-2b23681e1ea6.png) <br>
![image](https://user-images.githubusercontent.com/48019174/53565311-75467700-3b9c-11e9-9547-123113b200c5.png)
* 앱에 대한 최소한의 세부 사항을 입력하고, 선호하는 빌드 시스템과 스프링 부트 버전을 선택한 후 메뉴에서 의존성을 선택 가능
* WAR 파일은 스프링 부트를 오래된 컨테이너에 적용할 때만 필요
### build.gradle
~~~
plugins {
	id 'org.springframework.boot' version '2.2.0.BUILD-SNAPSHOT'
	id 'java'
}

apply plugin: 'io.spring.dependency-management'

group = 'com.greglturnquist.learningspringboot'
version = '0.0.1-SNAPSHOT'
sourceCompatibility = '1.8'

repositories {
	mavenCentral()
	maven { url 'https://repo.spring.io/snapshot' }
	maven { url 'https://repo.spring.io/milestone' }
}

dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-data-mongodb-reactive'
	implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
	implementation 'org.springframework.boot:spring-boot-starter-webflux'
	compileOnly 'org.projectlombok:lombok'
	compileOnly 'de.flapdoodle.embed:de.flapdoodle.embed.mongo'
	testImplementation 'org.springframework.boot:spring-boot-starter-test'
	testImplementation 'io.projectreactor:reactor-test'
}
~~~
* id 'org.springframework.boot' version '2.2.0.BUILD-SNAPSHOT': 스프링 부트의 버전
* repositories : 메이븐 저장소
* id 'java' : 자바 프로젝트에 필요한 다양한 작업
* apply plugin: 'io.spring.dependency-management' : 그래들 빌드에서 라이브러리 버전 세트를 관리하는 라이브러리를 사용 가능
### settings.gradle
~~~
pluginManagement {
	repositories {
		maven { url 'https://repo.spring.io/snapshot' }
		maven { url 'https://repo.spring.io/milestone' }
		gradlePluginPortal()
	}
	resolutionStrategy {
		eachPlugin {
			if(requested.id.id == 'org.springframework.boot') {
				useModule("org.springframework.boot:spring-boot-gradle-plugin:${requested.version}")
			}
		}
	}
}
rootProject.name = 'learning-spring-boot'
~~~
* useModule("org.springframework.boot:spring-boot-gradle-plugin:${requested.version}") : 스프링 부트 프로젝트를 위한 중요한 도구
* 'org.springframework.boot' : 실제 spring-boot-gradle-plugin이 활성화 되는 곳
## 스프링 부트 스타터
### 가상 패키지 (build.gradle - dependencies)
* 코드가 포함되지 않은 패키지
* 의존성을 나열
* 스프링 부트 스타터
  * 'org.springframework.boot:spring-boot-starter-data-mongodb-reactive' : 활성화 된 리액티브 스프링 데이터 몽고 DB 사용
  * 'org.springframework.boot:spring-boot-starter-data-mongodb-reactive' : 라임리프 템플릿 엔진 사용
  * 'org.springframework.boot:spring-boot-starter-webflux' : 스프링 웹 플럭스, 잭슨 JSON 지원 및 임베디드 네티 사용
* 추가 라이브러리
  * 'org.projectlombok:lombok' : 접근자, 설정자 및 기타 세부 사항 설정 없이 POJO 정의를 간단하게 만듦
  * (따로 추가 필요) 'de.flapdoodle.embed:de.flapdoodle.embed.mongo' : 외부 DB를 사용하기 전에 테스트를 작성, 솔루션 검색, 작업을 수행할 수 있도록 해주는 임베디드 몽고 DB
  * 'org.springframework.boot:spring-boot-starter-test'
    * 스프링 부트 테스트, JSONPath, JUniit, AssertJ, 모티토, 햄크레스트, JSONassert 및 스프링 테스트 등 테스트 범위 내에 있는 모두를 가져옴
    * 코드 한 줄로 가장 강력한 테스트 유틸리티를 사용해 단위 테스트, 슬라이스 테스트, 전체 our-app-inside-embedded-Netty 테스트 작성 가능
## 스프링 부트 애플리케이션 실행
### LearningSpringBootApplication
~~~
package com.greglturnquist.learningspringboot.learningspringboot;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class LearningSpringBootApplication {

	public static void main(String[] args) {
		SpringApplication.run(LearningSpringBootApplication.class, args);
	}

}
~~~
* @SpringBootApplication
  * 스프링 부트가 실행될 때 패키지 내의 스프링 컴포넌트를 재귀적으로 스캔해 등록하도록 지시
  * 스프링 부트가 클래스패스 설정, 속성 설정 및 기타 요소에 따라 빈이 자동으로 생성되도록 지시
  * 이 클래스 자체가 스프링 빈 정의의 소스가 될 수 있다는 것을 나타냄
* public static void main() : 애플리케이션을 실행하는 간단한 정적 메서드
* SpringApplication.run()
  * 스프링 부트의 구동될 클래스 가리킴
  * 다른 클래스 실행 가능
### REST 컨트롤러
~~~
package com.greglturnquist.learningspringboot.learningspringboot;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HomeController {
	
	@GetMapping
	public String greeting(@RequestParam(required=false, defaultValue="") String name) {
		return name.equals("") ? "Hey!" : "Hey, "+name+"!";
	}
}
~~~
![image](https://user-images.githubusercontent.com/48019174/53568298-edb13600-3ba4-11e9-9ac2-b6b58ba63573.png)
![image](https://user-images.githubusercontent.com/48019174/53568327-04578d00-3ba5-11e9-81eb-3efbbf07e05c.png)
* @RestController : 뷰를 렌더링하지 않고, 결과를 직접 응답 본문에 쓰는 것
* @GetMapping
  * @RequestMapping(method=RequestMethod.GET)에 대한 스프링의 축약형 어노테이션
  * 기본 경로 : /
* @RequestParam(required=false, defaultValue="") String name
  * HTTP 쿼리를 통해 요청 가능
  * 누락된 경우에는 빈 문자열 제공
### Chapter 엔티티
~~~
package com.greglturnquist.learningspringboot.learningspringboot;

import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;

import lombok.Data;

@Data
@Document
public class Chapter {
	
	@Id
	private String id;
	private String name;
	public Chapter(String name) {
		this.name = name;
	}
}
~~~
* @Data : 접근자, 설정자, toString(), equals(), hashCode(), 모든 final 필드에 대한 생성자를 생성
* @Document : 이 클래스를 몽고 DB 데이터 저장소에 저장하기 적합한 것으로 지정
* @Id : 몽고 도큐먼트의 기본 키라는 것을 나타냄
### 인터페이스
~~~
package com.greglturnquist.learningspringboot.learningspringboot;

import org.springframework.data.repository.reactive.ReactiveCrudRepository;

public interface ChapterRepository extends ReactiveCrudRepository<Chapter, String> {

}
~~~
* 스프링 데이터 저장소 생성
* ReactiveCrudRepository
  * Repository를 상속해 도메인 정보를 캡처하는 동시에 리액티드 패러다임을 기반으로 구상 구현체를 만듦
  * 미리 정의된 CRUD 오퍼레이션(save, delete, findAll ...) 제공
  * <Chapter, String> : 엔티티 타입과 기본 키 타입
### 데이터베이스 로드
~~~
package com.greglturnquist.learningspringboot.learningspringboot;

import org.springframework.boot.CommandLineRunner;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import reactor.core.publisher.Flux;

@Configuration
public class LoadDatabase {
	
	@Bean
	CommandLineRunner init(ChapterRepository repository) {
		return args -> {
			Flux.just(new Chapter("Quick Start with Java"),
					new Chapter("Reactive Web with Spring Boot"),
					new Chapter("...and more!"))
			.flatMap(repository::save)
			.subscribe(System.out::println);
		};
	}
}
~~~
* @Configuration : 이 클래스가 빈의 소스라는 것을 표시
* @Bean : init()의 리턴 값이 스프링 빈이라는 것을 나타냄 (CommandLineRunner)
* 전체 애플리케이션이 실행된 후 CommandLineRunner 빈을 실행
### 데이터를 제공하는 REST 컨트롤러 작성
~~~
package com.greglturnquist.learningspringboot.learningspringboot;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import reactor.core.publisher.Flux;

@RestController
public class ChapterController {
	
	private final ChapterRepository repository;
	public ChapterController(ChapterRepository repository) {
		this.repository = repository;
	}
	
	@GetMapping("/chapters")
	public Flux<Chapter> listing() {
		return repository.findAll();
	}
}
~~~
![image](https://user-images.githubusercontent.com/48019174/53570526-17209080-3baa-11e9-8b2c-5624a43e8b84.png)
> 왜때문에 안나오는건지 모르겠음
* @RestController : REST 컨트롤러 라는 것을 명시
* 생성자 호출이 하나만 있는 경우에는 @Autowired를 포함 할 필요 없음
* @GetMapping : 스프링에게 /chapters 경로가 호출되는 장소라고 알림
## 스프링 부트의 속성 지원에 대해 알아보기
* 스프링 부트는 자동 설정 빈을 가지고 있는데, 같은 이름의 빈을 새로 정의하면 새로 만들어진 것을 사용
* 자동 설정 빈 중 하나의 단일 속성을 조정 가능
### application.properties
~~~
# 톰캣 포트
server.port=9000

# 커스텀 로그 레벨
logging.level.com.greglturnquist=DEBUG
~~~
> <application.properties 파일에서 한글이 \u... 으로 바뀌는 문제 해결 방법> <br>
> Eclipse Marketplace -> properties 검색 -> Properties Editor 설치 -> eclipse 재시작 <br>
> application.properties 창에서 오른쪽 버튼 -> Open with -> PropertiesEditor
* server.port=9000 : 9000번 포트에서 네티를 시작
* logging.level.com.greglturnquist=DEBUG : com.greglturnquist 패키지의 로그 레벨을 DEBUG로 올림
## 애플리케이션을 실행 가능한 JAR 파일로 묶기<br>
![image](https://user-images.githubusercontent.com/48019174/53573076-096e0980-3bb0-11e9-9e57-fa0c3ac2efaa.png)<br>
![image](https://user-images.githubusercontent.com/48019174/53573203-49cd8780-3bb0-11e9-96d1-b5c796e79dec.png)<br>
![image](https://user-images.githubusercontent.com/48019174/53573277-75507200-3bb0-11e9-84a5-ea8522b47192.png)