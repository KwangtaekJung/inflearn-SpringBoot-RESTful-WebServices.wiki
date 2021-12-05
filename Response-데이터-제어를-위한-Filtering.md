- @JsonIgnore
  - 개별 필드에 설정
- @JsonIgnoreProperties
  - Class 단위로 설정

```java
@Data
@AllArgsConstructor
@JsonIgnoreProperties(value = {"password"})
public class User {
    private Integer id;

    @Size(min = 2, message = "2글자 이상이어야 합니다.")
    private String name;
    @Past
    private Date date;

//    @JsonIgnore
    private String password;
//    @JsonIgnore
    private String ssn;
}
```