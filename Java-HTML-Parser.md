**Features:**

* It implements W3C HTML DOM Level 2 interfaces.
* It parses "street HTML" as would be expected of a web browser.
* It can be used in headless mode.
* It provides incremental notifications of DOM modifications as the document is parsed.
* It provides routines to incrementally modify the DOM, e.g. by setting the innerHTML property of an element.
* It is Javascript-aware.
* It is CSS-aware. 

**Basic Usage**
The recommended way to use the Cobra HTML parser is via the DocumentBuilderImpl class, roughly as follows:

`import org.lobobrowser.html.parser.*;`

`import org.lobobrowser.html.test.*;`

`import org.lobobrowser.html.*;`

`import org.w3c.dom.*;`

`UserAgentContext context = new SimpleUserAgentContext();`

`DocumentBuilderImpl dbi = new DocumentBuilderImpl(context);`

`Document document = dbi.parse(new InputSourceImpl(inputStream, documentURI, charset));`

The HtmlParser class can be used directly as well. In particular, it can be used to parse an HTML document into a third-party DOM implementation, or to parse HTML below a particular DOM node (which is how the innerHTML property is implemented).

`import org.lobobrowser.html.parser.*;`

`import org.lobobrowser.html.test.*;`

`import org.lobobrowser.html.*`

`import org.w3c.dom.*;`

`import org.w3c.dom.html2.*;`

`UserAgentContext context = new SimpleUserAgentContext();`

`DocumentBuilderImpl dbi = new DocumentBuilderImpl(context);`

`HTMLDocument document = (HTMLDocument) dbi.createDocument(inputSource);`

`HtmlParser parser = new HtmlParser(context, document);`

`parser.parse(myReader, someParentNode);`
