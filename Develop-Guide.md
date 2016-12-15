1. Create a new Eclipse workspace.
2. Dowload code from https://github.com/oswetto/Loboevolution
3. Modules required are the following:
	 - Common
	 - HTML_Renderer
	 - izPack_RegistryPanel
	 - Platform_Core
	 - Platform_Public_API
	 - Primary_Extension
	 - Testing
	 - XAMJ_Build
	 - parser
4. Dependencies
	 - HTML_Renderer depends from Common and parser and libraries batik, jdatapicker, xalan and log4j
	 - parser depends from libraries log4j
	 - izPack_RegistryPanel depends from libraries compiler and jRegestry
	 - Platform_Core depends from Common and Platform_Public_API and jTattoo
	 - Platform_Public_API depends from Common
	 - Primary_Extension depends from Common, HTML_Renderer, Platform_Core, Platform_Public_API projects and PDFRender library
	 - Testing depends from all projects