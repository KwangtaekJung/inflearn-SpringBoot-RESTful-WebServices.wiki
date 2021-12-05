- @JsonFilter("UserInfo")
  - Filter를 설정하는 방식이다. @JsonIgnore와의 차별점은? 굳이 더 구현이 많은 필터를 써야 하는 이유는??

```java
@Data
@AllArgsConstructor
@JsonFilter("UserInfo")
public class User {
    private Integer id;

    @Size(min = 2, message = "2글자 이상이어야 합니다.")
    private String name;
    @Past
    private Date joinDate;

    private String password;
    private String ssn;
```

```java
    @GetMapping("/users/{id}")
    public MappingJacksonValue retrieveUser(@PathVariable int id) {
        User user = userDaoService.findOne(id);

        if (user == null) {
            throw new UserNotFoundException(String.format("ID[%s] not found", id));
        }

        SimpleBeanPropertyFilter filter = SimpleBeanPropertyFilter
                .filterOutAllExcept("id", "name", "joinDate", "ssn");

        FilterProvider filters = new SimpleFilterProvider().addFilter("UserInfo", filter);

        MappingJacksonValue mapping = new MappingJacksonValue(user);
        mapping.setFilters(filters);

        return mapping;
    }
```
