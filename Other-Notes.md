#### Malware OpenSource
[LINK](https://docs.google.com/spreadsheets/u/0/d/1H3xPB4PgWeFcHjZ7NOPtrcya_Ua4jUolWm-7z9-jSpQ/htmlview?pru=AAABf7rBiFE*PO61HLr54xWWFHu7-qvfUg)
***
### LINKs
#### Quick Start:
* [Spting.io](https://start.spring.io/)
* [Camunda](https://start.camunda.com/)
* [BPMN.js](https://bpmn.io/) BPMN Editor - JavaScript Library for embeding in frontend
* [BPMN User Forms](https://demo.bpmn.io/form/s/start) online BPMN Editor
***
#### Gradle:
* [Степан Гончаров — Gradle от A до Я](https://www.youtube.com/watch?v=Yft6h7JkWo0)
* [Евгений Борисов — Power of Gradle](https://www.youtube.com/watch?v=NZJTYPLb0iE)
* [Как подружиться с Gradle](https://www.youtube.com/watch?v=WOBok2u-SL8)
* [Gradle. Модуль 1. Вступление](https://www.youtube.com/watch?v=0Uucu-9yHwg)
* [Gradle. Модуль 2](https://www.youtube.com/watch?v=dGSlqsNOkGA)
* [Gradle. Модуль 3](https://www.youtube.com/watch?v=kx9_bz5k8OY)
***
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
* [Пять простых шагов для понимания JSON Web Tokens (JWT)](https://habr.com/ru/post/340146/)

##### Spring Boot + Keycloak
* [Keycloak + Spring Boot](https://habr.com/ru/company/reksoft/blog/552346/) полное копирование статьи на версиях спирга 5.4.5+/бута 2.4.4+ не работает
* [OAuth2 Redirect](https://ravthiru.medium.com/springboot-oauth2-with-keycloak-as-provider-c31b2897e913) (medium)
* [ResourceService](https://ravthiru.medium.com/springboot-oauth2-with-keycloak-for-bearer-client-3a31f608a78) (medium)
* [OAuth2](https://www.baeldung.com/spring-security-5-oauth2-login) (baeldung)
* [Spring Boot Keycloak](https://www.baeldung.com/spring-boot-keycloak) (baeldung)

#### Spring Cloud
* [Spring Cloud API Gateway](https://sysout.ru/spring-cloud-api-gateway/)
* [Spring Cloud Netflix Microservices](https://medium.com/@kirill.sereda/spring-cloud-netflix-microservices-start-project-%D1%81%D0%B5%D1%80%D0%B8%D1%8F-%D1%81%D1%82%D0%B0%D1%82%D0%B5%D0%B9-%D1%87%D0%B0%D1%81%D1%82%D1%8C-1-7a892ad5f16)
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
#### Docker
* [Docker самый простой и понятный туториал](https://badcode.ru/docker-tutorial-dlia-novichkov-rassmatrivaiem-docker-tak-iesli-by-on-byl-ighrovoi-pristavkoi)
* [Docker - Всё что нужно знать чтобы начать работать с Docker, все основы в одном уроке](https://www.youtube.com/watch?v=I18TNwZ2Nqg)
* [5 приёмов уменьшения образа Docker](https://innerlife.io/ru/how-to-minimize-your-docker-image-2/)
* [ENTRYPOINT vs CMD: назад к основам](https://habr.com/ru/company/southbridge/blog/329138/)
#### Kubernates
* [Кубернетес на ОЧЕНЬ простом языке](https://www.youtube.com/watch?v=q_nj340pkQo&list=PLg5SS_4L6LYvN1RqaVesof8KAf-02fJSi)
***
#### Patterns
* [CQRS](https://habr.com/ru/post/146429/)
* [Event Sourcing и CQRS](https://tproger.ru/articles/ispolzovanie-patternov-event-sourcing-i-cqrs-dlja-razrabotki-prilozhenija-na-spring-boot-i-axon-framework/)
***
#### Kafka:
* Video:
  * [Про Kafka (основы)](https://youtu.be/-AZOi3kP9Js)
  * [Применение kafka для связи микросервисов на Java Spring Boot](https://youtu.be/ZfbQfUAPVWY) (OTUS)
* Articles:
  * [Apache Kafka для чайников](https://habr.com/ru/post/496182/) нормально объясняются некоторые параметры по конфигурации классов
  * [Apache Kafka + Spring Boot: Hello, microservices](https://habr.com/ru/post/440400/) похожее,но меньше объяснений
  * [Spring Boot + Apache Kafka и SSL в Docker контейнере](https://habr.com/ru/post/505720/) тут уже супер настройка через конфиг,а не через классы
  * [Apache Kafka и тестирование с Kafka Server](https://habr.com/ru/post/527712/) тут можно подсмотреть тесты для кафки
  * [Как работает Apache Kafka](https://slurm.io/tpost/pnyjznpvr1-apache-kafka-osnovi-tehnologii)
  * [Apache Kafka](https://habr.com/ru/post/354486/). Некоторые упрощённые для понимания моменты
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
* [Java 11 application as lightweight docker image](https://stackoverflow.com/questions/53669151/java-11-application-as-lightweight-docker-)image
* [How to create a small docker image of openjdk 11](https://qiita.com/h-r-k-matsumoto/items/1725fc587ce127671560)
 
#### WebFlux
https://habr.com/ru/post/565698/
*** 
#### BPM
* [Camunda BPM](https://camunda.com/)
  * [Теория + практика](https://www.youtube.com/playlist?list=PLmLqPF63bMozWwyXeyclGi48kxbFcDBFL) плейлист
  * [Применение camunda для оркестрации микросервисов](https://www.youtube.com/watch?v=ms7vHUmqKlQ)
* [Zeebe](https://stage.zeebe.io/)
  * [Zeebe и Camunda: сравниваем известные BPM-системы под высокими нагрузками](https://habr.com/ru/company/raiffeisenbank/blog/594117/)
  * [Выступает DMN, дирижирует ZeeBe: как использовать бизнес-правила в микросервисах](https://habr.com/ru/company/raiffeisenbank/blog/545492/)
* [Kogito](https://kogito.kie.org/)
* [Drools](https://www.drools.org/)
*** 
#### Crud vs Jpa:
https://stackoverflow.com/questions/14014086/what-is-difference-between-crudrepository-and-jparepository-interfaces-in-spring
 
#### EPC:
https://www.businessstudio.ru/wiki/docs/v4/doku.php/ru/csdesign/bpmodeling/epc_notation
***
[LibericaJDK](https://libericajdk.ru/)

[Keycloak](https://www.keycloak.org/)

#### RPC:
* [FlatBuffers](https://google.github.io/flatbuffers/)
* [MsgPack](https://msgpack.org/)
* [Cap'n Proto](https://capnproto.org/)
* [Thrift](https://thrift.apache.org/)

[gRPC-Gateway](https://grpc-ecosystem.github.io/grpc-gateway/)

#### Asunc:
[Vert.x](https://vertx.io/) instead of Spring WebFlux if Spring not used
