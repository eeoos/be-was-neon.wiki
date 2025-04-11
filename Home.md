# 파일 시스템 접근 vs Classpath 리소스 접근
### 파일 시스템 접근 (`new File(경로)`)

```java
File file = new File("src/main/resources/static/index.html");
byte[] bytes = Files.readAllBytes(file.toPath());
```
파일 시스템 접근 방식은 IDE 실행 시 파일 시스템에 실제 경로가 존재하므로 정상 동작한다. 하지만 JAR로 빌드 후 실행 시엔 `src/...` 경로가 존재하지 않아 `FileNotFoundException`이 발생한다.
> JAR 파일은 ZIP 형식으로 압축된 형태로 리소스 파일들은 JAR 내부에 포함되어 있으며, 파일 시스템의 경로로 직접 접근할 수 없음
---
### ClassLoader를 통한 Classpath 리소스 접근
JAR 파일 내부 리소스에 접근하려면 Classpath 기반으로 리소스를 로딩해야 함.
```java
public static byte[] readFileBytes(String path) throws IOException{
    try(InputStream is = MyClass.class.getClassLoader().getResourceAsStream("static" + path)){
        if(is == null){
            throw new FileNotFoundException(path +"리소스 파일은 찾을 수 없습니다.");
        }
        return is.readAllBytes();
    } 
}
``` 

이 방식은 IDE와 JAR 환경에서 모두 동작한다. `src/main/resources` 내의 파일은 빌드 시 자동으로 `classpath`에 포함되는데 리소스를 `InputStream`으로 읽기 때문에 파일 시스템에 직접 접근하지 않는다.

###
***
 결론: IDE와 JAR 환경 모두에서 동작하는 `ClassLoader`를 통한 classpath 기반 접근을 사용하자
---
# `Concurrent` 패키지
### `ExecutorService` 인터페이스
- 비동기 작업 실행을 위한 프레임워크를 제공하는 인터페이스
### `Executors` 유틸리티 클래스
- ExecutorService의 구현체를 쉽게 생성할 수 있는 팩토리 메서드들을 제공하는 유틸리티 클래스
### `execute` 메서드
- `Runnable` 객체를 인자로 받아 비동기적으로 실행
1. 전달된 Runnable 작업을 스레드 풀의 작업 큐에 추가
2. 가용한 스레드가 있으면 즉시 작업을 실행
3. 모든 스레드가 바쁘다면 작업은 큐에서 대기
4. 작업 실행 중 예외가 발생하면 UncaughtExceptionHandler로 전달되거나, 그런 핸들러가 없다면 스레드는 종료
### `shutdown` 메서드
- `ExecutorService`를 정리하는 메서드
1. 새로운 작업 제출이 거부됨
2. 이미 제출된 작업들은 모두 실행을 마침
3. 모든 작업이 완료되면 스레드 풀의 스레드들이 종료

### 기존 직접 Thread를 사용하는 코드와의 차이점
- 기존에는 클라이언트 연결이 들어올 때마다새로운 스레드를 생성하고, 작업이 끝나면 스레드는 소멸되는 반면 `newFixedThreadPool` 메서드로 서버 시작 시 미리 스레드 풀을 생성해두고, 작업이 들어올 때마다 재사용. (서버가 종료될 때까지 스레드들은 살아있음)
- 기존에는 이론적으로 무제한의 스레드를 생성할 수 있어, 시스템 자원이 허용하는 한 많은 동시 요청을 처리할 수 있던 반면 변경된 방식에서는 스레드 풀 크기로 동시에 처리할 수 있는 요청 수 제한. 초과 요청은 큐에서 대기함

