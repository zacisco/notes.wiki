# Info
### Free and Open Source
  * AdoptOpenJDK
  * Amazon Corretto
  * Azul Zulu
  * Bck2Brwsr
  * CACAO
  * Codename One
  * DoppioJVM
  * Eclipse OpenJ9
  * GraalVM CE
  * HaikuVM
  * HotSpot
  * Jamiga
  * JamVM
  * Jelatine JVM
  * Jikes RVM (Jikes Research Virtual Machine)
  * JVM.go
  * Liberica JDK
  * leJOS
  * Maxine
  * Multi-OS Engine
  * RopeVM
  * uJVM
### Proprietary Implementations
  * Azul Zing JVM
  * CEE-J
  * Excelsior JET
  * GraalVM EE
  * Imsys AB
  * JamaicaVM (aicas)
  * JBlend (Aplix)
  * MicroJvm (IS2T – Industrial Smart Software Technology)
  * OJVM
  * PTC Perc
  * SAP JVM
  * Waratek CloudVM for Java
***
# Distr
* [Oracle](https://gist.github.com/wavezhang/ba8425f24a968ec9b2a8619d7c2d86a6)
* [BellSoft](https://bell-sw.com/pages/downloads/), [Liberica](https://libericajdk.ru/pages/downloads/)
***
# SOME USEFULL CODE IN _JAVA_
## What XML Parser is using?
do you have exception: **AbstractMethodError: javax.xml.parsers.DocumentBuilderFactory.setFeature(L/java.lang.String;Z)V**

SOLVE:
```java
private static void OutputJaxpImplementationInfo() {
   System.out.println(getJaxpImplementationInfo("DocumentBuilderFactory", DocumentBuilderFactory.newInstance().getClass()));
   System.out.println(getJaxpImplementationInfo("XPathFactory", XPathFactory.newInstance().getClass()));
   System.out.println(getJaxpImplementationInfo("TransformerFactory", TransformerFactory.newInstance().getClass()));
   System.out.println(getJaxpImplementationInfo("SAXParserFactory", SAXParserFactory.newInstance().getClass()));
   System.out.println(getJaxpImplementationInfo("SchemaFactory", SchemaFactory.newInstance().getClass())); // TODO: don't correct for Java 8+
}

private static String getJaxpImplementationInfo(String componentName, Class componentClass) {
   CodeSource source = componentClass.getProtectionDomain().getCodeSource();
   return MessageFormat.format(
      "{0} implementation: {1} loaded from: {2}",
      componentName,
      componentClass.getName(),
      source == null ? "Java Runtime" : source.getLocation());
}
```

## iText + custom fonts
1. Font static class:
```java
public static final String SOME_FONT = pathToFont("SomeFont");

private static String pathToFont(String fontName) {
  try {
    return FontUtils.class.getClassLoader().getResource("").toURI().toString() + _path to font with fontName_ + ".ttf";
  } catch (URISyntaxException e) {
    e.printStackTrace();
    return null;
  }
}
```
2. (a) **if using _flying saucer_**:
```java
ITextRenderer renderer = new ITextRenderer();
if (FontsUtils.SEGOE_UI_FONT_PATH != null)
  renderer.getFontResolver().addFont(FontsUtils.SOME_FONT, BaseFont.IDENTITY_H, BaseFont.EMBEDDED);
```
2. (b) **if pure**:
```java
CSSResolver cssResolver = new StyleAttrCSSResolver();

// FOR FONT(s)
XMLWorkerFontProvider fontProvider = new XMLWorkerFontProvider(XMLWorkerFontProvider.DONTLOOKFORFONTS);
fontProvider.register(FontUtils.SOME_FONT);
CssAppliersImpl cssAppliers = new CssAppliersImpl(fontProvider);

// HTML
HtmlPipelineContext htmlContext = new HtmlPipelineContext(cssAppliers);
htmlContext.setTagFactory(Tags.getHtmlTagProcessorFactory());

// Pipelines
ElementList elements = new ElementList();
ElementHandlerPipeline pdf = new ElementHandlerPipeline(elements, null);
HtmlPipeline html = new HtmlPipeline(htmlContext, pdf);
CssResolverPipeline css = new CssResolverPipeline(cssResolver, html);

// XML Worker
XMLWorker worker = new XMLWorker(css, true);
XMLParser p = new XMLParser(worker);
```
***
# Report Libraries/Frameworks
* [Jasper Reports](https://community.jaspersoft.com)
  * **Alternative Links**
    * [Jasper Studio](https://sourceforge.net/projects/jasperstudio/)
    * [Jasper Libraries](https://sourceforge.net/projects/jasperreports/files/jasperreports/)
* [Birt](https://eclipse.github.io/birt-website/)
* [Yet Another Report Generator/YARG](https://github.com/cuba-platform/yarg) (CUBA/JMIX Platform)
  * [Reporting docs](https://doc.cuba-platform.com/reporting-latest/)
  * [Output matrix](https://doc.cuba-platform.com/reporting-latest/template_to_output.html)
  * [embeding examples](https://github.com/cuba-platform/yarg/tree/master/core/modules/core/test/sample)
## ETL/OLAP/Reports
* [Pentaho](https://sourceforge.net/projects/pentaho/)
* [FineReport]()
* [Metabase](https://www.metabase.com/) ([Video1](https://www.youtube.com/watch?v=GjFfZvSSG8U), [Video2](https://youtu.be/-Rrciw8xuYg))
  * [Metabase Open Source Edition](https://www.metabase.com/start/oss/)
  * [Compare Metabase](https://www.metabase.com/pricing/#compare)

### Compare
* [1st - 2015 year](https://www.innoventsolutions.com/comparison-matrix.html)
* [2nd - 2019 year](https://iopscience.iop.org/article/10.1088/1757-899X/508/1/012129/pdf)
* [3rd - 2020 year](https://www.baeldung.com/java-reporting-tools-comparison)
* [4th - 2021 year](https://habr.com/ru/company/unidata/blog/554716/)
***
# Spring / Spring Boot
## Microservice Architecture
* [Spring Boot Rest Project Structure](https://stackoverflow.com/questions/40902280/what-is-the-recommended-project-structure-for-spring-boot-rest-projects)
* [Микросервисная архитектура на современном стеке Java-технологий](https://habr.com/ru/post/431474/)
* [Переписываем домашний проект на микросервисы (Java, Spring Boot, Gradle)](https://habr.com/ru/post/332482/)
* [Микросервисы](https://www.youtube.com/playlist?list=PLTeQxFEPAJixjNVcuwmrUbTcO-SD2YEIR)
* [Разработка двух микросервисов на Java Spring Boot](https://www.youtube.com/watch?v=KbQBVMrgsjM) OTUS
* [Микросервисы со Spring Boot & Spring Cloud (Александр Бармин)](https://www.youtube.com/watch?v=2yAbbsuNBPc)
* [Spring Boot микросервис для получения акций с Tinkoff API](https://www.youtube.com/watch?v=V9vm38grr6o)
* [Пишем Spring Boot микросервис для деплоя в kubernetes с нуля!](https://www.youtube.com/watch?v=KPLJ0i5Ocws)
* [Открытый проект BootJava](https://javaops.ru/view/bootjava)

## Best Practices
* [REST API Design Best Practices](https://www.javaguides.net/2018/06/restful-api-design-best-practices.html)
* [Best Practices for Building Rest Microservices with Spring Boot](https://codeburst.io/spring-boot-rest-microservices-best-practices-2a6e50797115) (REST Api, Exceptions, Models/DTOs, Swagger Design, Status/App monitoring)

## Spring Boot REST
* [Spring Boot REST + Vue](https://www.youtube.com/playlist?list=PLU2ftbIeotGqSTOVNjT4L3Yfy8jatCdhm) есть много разных нюансов,один из них,как один DTO выгружать через разные View - разные поля скрывать/показывать

## Spring Boot Exceptions
* [CUSTOM Spring Boot error handling LIB](https://wimdeblauwe.github.io/error-handling-spring-boot-starter/current/)
* [Guide to Spring Boot REST API Error Handling](https://www.toptal.com/java/spring-boot-rest-api-error-handling)
* [Strictly REST — API Exception and Error Handling — A Spring @RestControllerAdvice Approach (__NEED ACCOUNT__)](https://sureshkandula.medium.com/strictly-rest-api-exception-and-error-handling-a-spring-restcontrolleradvice-approach-8fbf41a5e697) [source](https://github.com/sureshkvn/strictlyrest/tree/main/src/main/java/com/kandula/strictlyrest/spike/web)
* [@RestControllerAdvice example in Spring Boot](https://www.bezkoder.com/spring-boot-restcontrolleradvice/)
* [Spring Boot @ControllerAdvice & @ExceptionHandler example](https://www.bezkoder.com/spring-boot-controlleradvice-exceptionhandler/)
* [Get Started with Custom Error Handling in Spring Boot](https://auth0.com/blog/get-started-with-custom-error-handling-in-spring-boot-java/)
* [Custom Error Messages in Spring REST API](https://www.amitph.com/spring-rest-api-custom-error-messages/)

## Spring Security
* [Основы работы с Spring Security](https://www.youtube.com/watch?v=7uxROJ1nduk)
* [Создание Spring Security REST API с использованием JWT токена](https://youtu.be/yRnSUDx3Y8k)
* [Security микросервисов с помощью Spring, OAuth2, JWT и Service Account](https://habr.com/ru/post/658973/)
* [Современная JWT-авторизация для веб-приложений на клиенте и сервере](https://www.youtube.com/watch?v=R0-eoLp871s)
* [Пять простых шагов для понимания JSON Web Tokens (JWT)](https://habr.com/ru/post/340146/)
* [Spring Security – Map Authorities from JWT](https://www.baeldung.com/spring-security-map-authorities-jwt)

### Spring Boot + Keycloak
* [Keycloak + Spring Boot](https://habr.com/ru/company/reksoft/blog/552346/) полное копирование статьи на версиях спирга 5.4.5+/бута 2.4.4+ не работает
* [OAuth2 Redirect](https://ravthiru.medium.com/springboot-oauth2-with-keycloak-as-provider-c31b2897e913) (medium)
* [ResourceService](https://ravthiru.medium.com/springboot-oauth2-with-keycloak-for-bearer-client-3a31f608a78) (medium)
* [OAuth2](https://www.baeldung.com/spring-security-5-oauth2-login) (baeldung)
* [Spring Boot Keycloak](https://www.baeldung.com/spring-boot-keycloak) (baeldung)

### Security + Exceptions
1. w/o Exception Handler (with ErrorController) > `response.sendError` in some filter/handler then you need implements `ErrorController` in @Advice handler
2. with Exception Handler > `response.setStatus` and `HandlerExceptionResolver` with `resolveException(request, response, null, exception)`
3. or send response as is through writer or stream

[source](https://www.baeldung.com/spring-security-exceptionhandler)

## Spring Cloud
* [Spring Cloud API Gateway](https://sysout.ru/spring-cloud-api-gateway/)
* [Spring Cloud Netflix Microservices](https://medium.com/@kirill.sereda/spring-cloud-netflix-microservices-start-project-%D1%81%D0%B5%D1%80%D0%B8%D1%8F-%D1%81%D1%82%D0%B0%D1%82%D0%B5%D0%B9-%D1%87%D0%B0%D1%81%D1%82%D1%8C-1-7a892ad5f16)

### Security + OAuth2 Client + OpenFeign
* [Spring Cloud OpenFeign и авторизация (OAuth2). Ещё проще](https://habr.com/en/post/719934/) ([моя](https://github.com/zacisco) статья)
* [Spring Cloud OpenFeign и авторизация](https://habr.com/en/post/717610/)
* [Provide an OAuth2 Token to a Feign Client](https://www.baeldung.com/spring-cloud-feign-oauth-token) tutorial's src was very helpfully
* [spring-security-openfeign source (custom)](https://github.com/loesak/spring-security-openfeign)
* [Spring Cloud: Feign OAuth2 authentication](https://jmnarloch.wordpress.com/2015/10/14/spring-cloud-feign-oauth2-authentication/)
* [Microservices with Spring Boot and Spring Cloud. From config server to OAuth2 server (without inMemory things) — Part 3](https://itnext.io/microservices-with-spring-boot-and-spring-cloud-441e3dabc67d)

Very help:
* source code
   * `FeignAutoConfiguration` from `org.springframework.cloud.openfeign`
   * `OAuth2AccessTokenInterceptor` from `org.springframework.cloud.openfeign.security`
* docs
   * [Actual spring-cloud-openfeign DOCS](https://docs.spring.io/spring-cloud-openfeign/docs/current/reference/html/)
   * [OLD spring-cloud-openfeign DOCS](https://cloud.spring.io/spring-cloud-openfeign/reference/html/)

<details>
  <summary>Config for optional OAuth2 token header in some feign clients</summary>

```JAVA
import lombok.RequiredArgsConstructor;
import org.springframework.boot.autoconfigure.condition.ConditionalOnBean;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.boot.autoconfigure.security.oauth2.client.OAuth2ClientProperties;
import org.springframework.cloud.openfeign.security.OAuth2AccessTokenInterceptor;
import org.springframework.context.annotation.Bean;
import org.springframework.security.oauth2.client.AuthorizedClientServiceOAuth2AuthorizedClientManager;
import org.springframework.security.oauth2.client.OAuth2AuthorizedClientManager;
import org.springframework.security.oauth2.client.OAuth2AuthorizedClientService;
import org.springframework.security.oauth2.client.registration.ClientRegistrationRepository;

/**
 *  Config for optional OAuth2 token header in some feign clients.<br/>
 *  Get <b><u>first</u></b> registration from properties by default for configuration.
 */
@RequiredArgsConstructor
public class OAuthFeignConfig {
    private final OAuth2ClientProperties oAuth2ClientProperties;

    @Bean
    @ConditionalOnBean({OAuth2AuthorizedClientService.class, ClientRegistrationRepository.class})
    @ConditionalOnMissingBean
    public OAuth2AuthorizedClientManager feignOAuth2AuthorizedClientManager(ClientRegistrationRepository clientRegistrationRepository,
            OAuth2AuthorizedClientService oAuth2AuthorizedClientService) {
        return new AuthorizedClientServiceOAuth2AuthorizedClientManager(clientRegistrationRepository, oAuth2AuthorizedClientService);
    }

    @Bean
    @ConditionalOnBean(OAuth2AuthorizedClientManager.class)
    public OAuth2AccessTokenInterceptor defaultOAuth2AccessTokenInterceptor(OAuth2AuthorizedClientManager oAuth2AuthorizedClientManager) {
        return new OAuth2AccessTokenInterceptor(oAuth2ClientProperties.getRegistration().keySet().iterator().next(), oAuth2AuthorizedClientManager);
    }
}
```
</details>

## Troubleshooting
### don't see tables in not default schema
if you are using _@Query_ annotation in repository and using hikari, add
```
spring.datasource.hikari.schema: other_services
```
additional to
```
spring.jpa.properties.hibernate.default_schema: other_services
```
### [451 Unsupported Media Type] with multipart/form-data (FeignClient optional?)
1. client send only `@RequestPart`
2. server receive only `@RequestPart`
then change on server `@RequestPart` to `@RequestParam`

if on server used `@PathVariable` with `@RequestPart` - all will work as you expect

## Helpful info
* [@ConfigurationProperties vs. @Value](https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#features.external-config.typesafe-configuration-properties.vs-value-annotation)
* [Валидация данных при помощи Bean Validation API](https://alexkosarev.name/2018/07/30/bean-validation-api/)
* [Injecting HTTP Headers in Spring Rest Controller](https://justamonad.com/injecting-headers-in-spring-rest-controller-requestheader/)
* [Spring @Transactional — ошибки, которые совершали все](https://habr.com/ru/company/otus/blog/574470/)
***
# Certificates
Утилита для проверки сертификата - keytool. 

Обратите внимание что openssl может показывать поле street, вместо STREET.
Также openssl "переворачивает" поля сертификата, отображая их в зеркальном порядке.
При проверке штатными средствами Windows также могут быть недостатки: поле ST=Moscow отображается как S=Moscow.
Выполните проверку своего DN сертификата несколькими инструментами, кафка требует полного соответствия полей, их порядка и регистра всех букв
## Certificates in JAVA
### Way to add certificates
* add without explicit indication of trust
* add with explicit indication of trust
#### 1st way example
```
#It will check the chain and if it doesn't like it, java will throw an error

keytool -import -alias CHOOSE-AN-ALIAS -file certificate.pem -keystore /path/to/your/truststore
```
#### 2nd way example
```
#In the second case, you say to explicitly trust this certificate, even if there is something wrong with the chain

keytool -trustcacerts -keystore /path/to/your/truststore -storepass changeit -importcert -alias <your_alias> -file <path_to_file>
```
### Where’s the Java truststore?
<html>
<body>
<!--StartFragment-->

OPERATING SYSTEM | DEFAULT TRUSTSTORE LOCATION
-- | --
General | $JAVA_HOME/lib/security/cacerts
Linux (RHEL and related distros, including the OpenJDK docker image) | /etc/pki/java/cacerts †
Linux (Ubuntu) | /etc/ssl/certs/java/cacerts ‡
Mac (with JRE installed only) | $(/usr/libexec/java_home)/lib/security/cacerts
Mac (with JDK installed) | $(/usr/libexec/java_home)/jre/lib/security/cacerts
Windows | C:\Program Files (x86)\Java\jre<version>\lib\security\cacerts

<!--EndFragment-->
</body>
</html>
† On RHEL, update your truststore using the update-ca-trust command.

‡ On Ubuntu, update your truststore [using the update-ca-certificates command](https://ubuntu.com/server/docs/security-trust-store).

### How to grab all certificates from site

#### From terminal
```
REMOTE_HOST=untrusted-root.badssl.com

echo | openssl s_client -showcerts -partial_chain \
    -servername ${REMOTE_HOST} -connect ${REMOTE_HOST}:443 \
    | awk '/BEGIN/,/END/{ if(/BEGIN/){a++}; out="cert"a".pem"; print >out}'
```

#### If you want use it from script
```
REMOTE_HOST=$1

echo \
    | openssl s_client -showcerts -partial_chain \
    -servername ${REMOTE_HOST} -connect ${REMOTE_HOST}:443 \
    | awk '/BEGIN/,/END/{ if(/BEGIN/){a++}; out="'"${remote_host}"'"a".pem"; print >out}'
```
# JMIX
## Links:
[Samples](https://github.com/jmix-framework/jmix-samples)

# Logging
## Loggers
* logging (pure Java)
* log4j > log4j2
* Logback (used with SLF4J)
* SLF4J (simple logging facade for java)

![<img src="https://user-images.githubusercontent.com/2534400/208764178-421678ee-0ab0-46fa-b7dd-5f50b3e4e5c9.png" width="500px">](https://user-images.githubusercontent.com/2534400/208764178-421678ee-0ab0-46fa-b7dd-5f50b3e4e5c9.png)
### With libs:
* SLF4J → Logback
* SLF4J → slf4j-log4j12 → Log4j
* SLF4J → log4j-slf4j-impl → Log4j 2
* SLF4J → slf4j-jdk14 → JUL
* SLF4J → slf4j-jcl → JCL
* JCL → JUL
* JCL → Log4j
* log4j2-api → log4j2-cor
* log4j2-api → log4j-to-slf4j → SLF4J

![<img src="https://github.com/zacisco/notes/assets/2534400/2d201fd8-1ecc-470b-9e3c-b16daa13de33.png" width="500px">](https://github.com/zacisco/notes/assets/2534400/2d201fd8-1ecc-470b-9e3c-b16daa13de33.png)

## Levels
![<img src="https://user-images.githubusercontent.com/2534400/208762216-826d41d4-a96d-488f-a15d-2e175a9082a9.png" width="500px">](https://user-images.githubusercontent.com/2534400/208762216-826d41d4-a96d-488f-a15d-2e175a9082a9.png)
* ALL – The ALL has the lowest possible rank and is intended to turn on all logging. => All logging.
* TRACE – The TRACE Level designates finer-grained informational events than the DEBUG => Fine.
* DEBUG – The DEBUG Level designates fine-grained informational events that are most useful to debug an application. => Debugging.
* INFO – The INFO level designates informational messages that highlight the progress of the application at coarse-grained level. => Highlight information.
* WARN – The WARN level designates potentially harmful situations. => Warning.
* ERROR – The ERROR level designates error events that might still allow the application to continue running. => Error.
* FATAL – The FATAL level designates very severe error events that will presumably lead the application to abort. => Critical error.
* OFF – The OFF has the highest possible rank and is intended to turn off logging. => Disable logging.

### Setting the output pattern
```
%m: Outputs log contents
%p: Outputs priority such as debug, info, warn, error, fatal, etc.
%r: Outputs elapsed time in milliseconds from application start to event occurrence
%c: Outputs package
%c{ n}: Reversely output as many packages as n (number) from the bottom.
Example) When %c{2}, abc is output as bc.
%n: Output newline character. Output \r\n or \n depending on platform.
%d: Event occurrence date output (It slows down the execution speed of the program.)
Ex) %d{HH:mm:ss} or %d{dd MMMM yyyy HH:mm:ss}
%C: Caller's class name output
example ) When %C{2}, abcTestClass is output as c.TestClass.
%M: method name.
%F: Program file name.
%l: information of caller
%L: number of lines of caller
%x: Nested diagnostic context (NDC)
associated with the thread %X: Mapped diagnostic context (MDC) associated with the thread
%%: Display
%t: Thread name
```
***
# Hibernate
## Useful links
* [vladmihalcea](https://vladmihalcea.com/)
* [Николай Алименков repo](https://github.com/xpinjection)
## Properties
### Performance
* [JEE Conf](https://jeeconf.com)
#### For debug performance
* Datasource Proxy
  * [Datasource Proxy](https://github.com/ttddyy/datasource-proxy)
  * [p6spy](https://github.com/p6spy/p6spy)
* Queries counting interceptor
  * [db-util](https://github.com/vladmihalcea/db-util)

```yaml
jpa.show-sql: true
hibernate:
  generate_statistics: true # enable statistics
  format_sql: true
  use_sql_comments: true

# more info
logging.level:
  org.hibernate: INFO
  org.hibernate.SQL: DEBUG
  org.hibernate.type: TRACE
  org.hibernate.hql.ast.AST: INFO
  org.hibernate.tool.hbm2ddl: WARN
  org.hibernate.hql: DEBUG
  org.hibernate.cache: INFO
  org.hibernate.jdbc: DEBUG
  org.hibernate.stat: DEBUG
```

* `hibernate.jdbc.fetch_size` - how much batch rows need read from DB. Only for Oracle, you might want to set it since the default fetchSize is just [10](https://vladmihalcea.com/resultset-statement-fetching-with-jdbc-and-hibernate/).

* `hibernate.jdbc.batch_size` - how much operation in batch multiple INSERT, UPDATE, and DELETE statements can be set in a single database call.
  * `hibernate.order_inserts` - 
  * `hibernate.order_updates` - 
#### Sequence Optimization
* [Hibernate pooled and pooled-lo identifier generators](https://vladmihalcea.com/hibernate-hidden-gem-the-pooled-lo-optimizer/)
* [Hibernate's table generator optimizers](https://lumme.dev/2022/04/03/hibernate-table-generator-optimizers.html)
* `spring.jpa.properties.hibernate.id.optimizer.pooled.preferred: pooled-lo` or `hibernate.id.optimizer.pooled.preferred: pooled-lo`
***
## Helpful links
* [Ultimate Guide for Reading Files in Java (Benchmarks)](https://funnelgarden.com/java_read_file/)
* Java Files Tutorial
  * [How to Read Files Easily and Fast [Part 1]](https://www.happycoders.eu/java/how-to-read-files-easily-and-fast/)
  * [How to Write Files Quickly and Easily [Part 2]](https://www.happycoders.eu/java/how-to-write-files-quickly-and-easily/)
* [Full Stack "course"](https://dan-it.gitlab.io/fs-book/)

| OPERATING SYSTEM | DEFAULT TRUSTSTORE LOCATION |
| ----- | ----- |
| General | $JAVA_HOME/lib/security/cacerts |
| Linux (RHEL and related distros, including the [OpenJDK docker image](https://hub.docker.com/_/openjdk)) | /etc/pki/java/cacerts † |
| Linux (Ubuntu) | /etc/ssl/certs/java/cacerts ‡ |
| Mac (with JRE installed only) | $(/usr/libexec/java_home)/lib/security/cacerts |
| Mac (with JDK installed) | $(/usr/libexec/java_home)/jre/lib/security/cacerts |
| Windows | C:\Program Files (x86)\Java\jre<version>\lib\security\cacerts |