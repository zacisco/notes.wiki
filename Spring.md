### Spring/Spring Boot
#### Microservice Architecture
* [Spring Boot Rest Project Structure](https://stackoverflow.com/questions/40902280/what-is-the-recommended-project-structure-for-spring-boot-rest-projects)
* [Микросервисная архитектура на современном стеке Java-технологий](https://habr.com/ru/post/431474/)
* [Переписываем домашний проект на микросервисы (Java, Spring Boot, Gradle)](https://habr.com/ru/post/332482/)
* [Микросервисы](https://www.youtube.com/playlist?list=PLTeQxFEPAJixjNVcuwmrUbTcO-SD2YEIR)
* [Разработка двух микросервисов на Java Spring Boot](https://www.youtube.com/watch?v=KbQBVMrgsjM) OTUS
* [Микросервисы со Spring Boot & Spring Cloud (Александр Бармин)](https://www.youtube.com/watch?v=2yAbbsuNBPc)
* [Spring Boot микросервис для получения акций с Tinkoff API](https://www.youtube.com/watch?v=V9vm38grr6o)
* [Пишем Spring Boot микросервис для деплоя в kubernetes с нуля!](https://www.youtube.com/watch?v=KPLJ0i5Ocws)
* [Открытый проект BootJava](https://javaops.ru/view/bootjava)

#### Best Practices
* [REST API Design Best Practices](https://www.javaguides.net/2018/06/restful-api-design-best-practices.html)
* [Best Practices for Building Rest Microservices with Spring Boot](https://codeburst.io/spring-boot-rest-microservices-best-practices-2a6e50797115) (REST Api, Exceptions, Models/DTOs, Swagger Design, Status/App monitoring)

#### Spring Boot REST
* [Spring Boot REST + Vue](https://www.youtube.com/playlist?list=PLU2ftbIeotGqSTOVNjT4L3Yfy8jatCdhm) есть много разных нюансов,один из них,как один DTO выгружать через разные View - разные поля скрывать/показывать

#### Spring Boot Exceptions
* [Guide to Spring Boot REST API Error Handling](https://www.toptal.com/java/spring-boot-rest-api-error-handling)
* [Strictly REST — API Exception and Error Handling — A Spring @RestControllerAdvice Approach (__NEED ACCOUNT__)](https://sureshkandula.medium.com/strictly-rest-api-exception-and-error-handling-a-spring-restcontrolleradvice-approach-8fbf41a5e697) [source](https://github.com/sureshkvn/strictlyrest/tree/main/src/main/java/com/kandula/strictlyrest/spike/web)
* [@RestControllerAdvice example in Spring Boot](https://www.bezkoder.com/spring-boot-restcontrolleradvice/)
* [Spring Boot @ControllerAdvice & @ExceptionHandler example](https://www.bezkoder.com/spring-boot-controlleradvice-exceptionhandler/)
* [Get Started with Custom Error Handling in Spring Boot](https://auth0.com/blog/get-started-with-custom-error-handling-in-spring-boot-java/)
* [Custom Error Messages in Spring REST API](https://www.amitph.com/spring-rest-api-custom-error-messages/)

#### Spring Security
* [Основы работы с Spring Security](https://www.youtube.com/watch?v=7uxROJ1nduk)
* [Создание Spring Security REST API с использованием JWT токена](https://youtu.be/yRnSUDx3Y8k)
* [Security микросервисов с помощью Spring, OAuth2, JWT и Service Account](https://habr.com/ru/post/658973/)
* [Современная JWT-авторизация для веб-приложений на клиенте и сервере](https://www.youtube.com/watch?v=R0-eoLp871s)
* [OAuth 2.0 краткая справка, основные термины, примеры использования](https://habr.com/ru/company/dododev/blog/520046/)
* [Подходы к контролю доступа: RBAC vs. ABAC](https://habr.com/ru/company/custis/blog/248649/)
* [Пять простых шагов для понимания JSON Web Tokens (JWT)](https://habr.com/ru/post/340146/)
* [Spring Security – Map Authorities from JWT](https://www.baeldung.com/spring-security-map-authorities-jwt)

##### Spring Boot + Keycloak
* [Keycloak + Spring Boot](https://habr.com/ru/company/reksoft/blog/552346/) полное копирование статьи на версиях спирга 5.4.5+/бута 2.4.4+ не работает
* [OAuth2 Redirect](https://ravthiru.medium.com/springboot-oauth2-with-keycloak-as-provider-c31b2897e913) (medium)
* [ResourceService](https://ravthiru.medium.com/springboot-oauth2-with-keycloak-for-bearer-client-3a31f608a78) (medium)
* [OAuth2](https://www.baeldung.com/spring-security-5-oauth2-login) (baeldung)
* [Spring Boot Keycloak](https://www.baeldung.com/spring-boot-keycloak) (baeldung)
https://www.youtube.com/watch?v=v3eQCIWLYOw
#### Spring Cloud
* [Spring Cloud API Gateway](https://sysout.ru/spring-cloud-api-gateway/)
* [Spring Cloud Netflix Microservices](https://medium.com/@kirill.sereda/spring-cloud-netflix-microservices-start-project-%D1%81%D0%B5%D1%80%D0%B8%D1%8F-%D1%81%D1%82%D0%B0%D1%82%D0%B5%D0%B9-%D1%87%D0%B0%D1%81%D1%82%D1%8C-1-7a892ad5f16)
#### Тестирование
* [Тестирование вместе с Spring Boot. Часть 1](https://otus.ru/nest/post/428/)
* [Тестирование вместе с Spring Boot. Часть 2](https://otus.ru/nest/post/429/)
* [Spring Boot: интеграционное тестирование с Spring Testing](https://www.youtube.com/watch?v=Lnc3o8cCwZY)
* [Spring Boot: модульное тестирование и подмена (mock object)](https://www.youtube.com/watch?v=QrSR1fm9JwA)
* [Библиотека Test Containers для подгрузки тестовой базы](https://www.youtube.com/watch?v=v3eQCIWLYOw) - Хороший туториал по либе для работы с контейнерами докера в java коде. Нужна чтобы поднимать базу в момент тестов (чтобы не портить боевую базу).
* [Евгений Борисов, Кирилл Толкачев — Проклятие Spring Test](https://www.youtube.com/watch?v=7mZqJShu_3c)
* [Семен Киреков — Spring Data JPA. Антипаттерны тестирования](https://www.youtube.com/watch?v=Q9UiuHvNTp4)
***
#### Some Info
* [PUT vs PATCH](https://ru.stackoverflow.com/a/1070402)
* [PUT vs PATCH 2](https://ru.stackoverflow.com/a/1057965)
```
POST — создание ресурса.
PUT — замена ресурса целиком.
PATCH — редактирование ресурса.
```
***
#### Patterns
* [CQRS](https://habr.com/ru/post/146429/)
* [Event Sourcing и CQRS](https://tproger.ru/articles/ispolzovanie-patternov-event-sourcing-i-cqrs-dlja-razrabotki-prilozhenija-na-spring-boot-i-axon-framework/)
***
#### Notifications Patterns/API
* [Push API](https://youtu.be/M5sbGvW3S4I)
* SSE (Server Side Event)
  * [Part 1](https://www.youtube.com/watch?v=T_JZzdPCkOU)
  * [Part 2](https://www.youtube.com/watch?v=HoxPgU4lFGE)
  * [One more (WebFlux)](https://youtu.be/CPXWzdk5OQE)
  * [Изучая Spring - 30 Server-Sent Events](https://www.youtube.com/watch?v=pcgk0kRvJ4c) видео реально сумбурное,но даже некоторые очень интересные моменты раскрывает
* WebSocket
***
#### SO:
* [Java 11 application as lightweight docker image](https://stackoverflow.com/questions/53669151/java-11-application-as-lightweight-docker-)
* [How to create a small docker image of openjdk 11](https://qiita.com/h-r-k-matsumoto/items/1725fc587ce127671560)
 
#### WebFlux
https://habr.com/ru/post/565698/
*** 