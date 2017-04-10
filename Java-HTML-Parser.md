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

`import org.lobobrowser.html.parser.*;`<br/>
`import org.lobobrowser.html.test.*;`<br/>
`import org.lobobrowser.html.*;`<br/>
`import org.w3c.dom.*;`<br/>
`UserAgentContext context = new SimpleUserAgentContext();`<br/>
`DocumentBuilderImpl dbi = new DocumentBuilderImpl(context);`<br/>
`Document document = dbi.parse(new InputSourceImpl(inputStream, documentURI, charset));`<br/>

The HtmlParser class can be used directly as well. In particular, it can be used to parse an HTML document into a third-party DOM implementation, or to parse HTML below a particular DOM node (which is how the innerHTML property is implemented).

`import org.lobobrowser.html.parser.*;`<br/>
`import org.lobobrowser.html.test.*;`<br/>
`import org.lobobrowser.html.*;`<br/>
`import org.w3c.dom.*;`<br/>
`import org.w3c.dom.html2.*;`<br/>
`UserAgentContext context = new SimpleUserAgentContext();`<br/>
`DocumentBuilderImpl dbi = new DocumentBuilderImpl(context);`<br/>
`HTMLDocument document = (HTMLDocument) dbi.createDocument(inputSource);`<br/>
`HtmlParser parser = new HtmlParser(context, document);`<br/>
`parser.parse(myReader, someParentNode);`<br/>
