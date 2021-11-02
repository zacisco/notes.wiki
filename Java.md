## SOME USEFULL CODE IN _JAVA_
1. ### iText + custom fonts:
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