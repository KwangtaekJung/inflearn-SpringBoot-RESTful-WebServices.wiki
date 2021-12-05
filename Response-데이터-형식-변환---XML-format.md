> xml 의존성을 추가하고 Request Header의 Accept 에 따라 json or xml로 반환한다.  
> Spring Boot를 사용하는 경우 의존성을 추가하면 컨버터가 자동으로 등록된다.  

### 의존성 추가
```xml
		<dependency>
			<groupId>com.fasterxml.jackson.dataformat</groupId>
			<artifactId>jackson-dataformat-xml</artifactId>
		</dependency>
```

### Request Header: Accept
- json: application/json
- xml: application/xml

