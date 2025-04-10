# 파일 시스템 접근 vs Classpath 리소스 접근
## 파일 시스템 접근 (`new File(경로)`)

```java
File file = new File("src/main/resources/static/index.html");
byte[] bytes = Files.readAllBytes(file.toPath());
```
파일 시스템 접근 방식은 IDE 실행 시 파일 시스템에 실제 경로가 존재하므로 정상 동작한다. 하지만 JAR로 빌드 후 실행 시엔 `src/...` 경로가 존재하지 않아 `FileNotFoundException`이 발생한다.
> JAR 파일은 ZIP 형식으로 압축된 형태로 리소스 파일들은 JAR 내부에 포함되어 있으며, 파일 시스템의 경로로 직접 접근할 수 없음
---
## ClassLoader를 통한 Classpath 리소스 접근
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
<br>
이 방식은 IDE와 JAR 환경에서 모두 동작한다. `src/main/resources` 내의 파일은 빌드 시 자동으로 `classpath`에 포함되는데 리소스를 `InputStream`으로 읽기 때문에 파일 시스템에 직접 접근하지 않는다.

---

### 결론: IDE와 JAR 환경 모두에서 동작하는 `ClassLoader`를 통한 classpath 기반 접근을 사용하자
