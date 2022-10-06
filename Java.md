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
## Helpful info
* [@ConfigurationProperties vs. @Value](https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#features.external-config.typesafe-configuration-properties.vs-value-annotation)
* [Валидация данных при помощи Bean Validation API](https://alexkosarev.name/2018/07/30/bean-validation-api/)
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