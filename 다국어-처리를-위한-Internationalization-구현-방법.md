### Internationalization
- @Configuration 등록
  - LocaleResolver
  - Default Locale
    - Locale.US or Locale.KOREA
  - ResourceBundleMessageSource

- Usage
  - generate message bundle files
  - @Autowired MessageSource
  - RequestHeader(value = "Accept-Language", required=false) Local local
  - messageSource.getmessage("greeting.message", null, local)