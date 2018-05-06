It is all quite intuitive, once you have the basics. Here they are:
1. After you download the Lobo distro, put its lobo-pub.jar on your plugin-to-be's classpath.
1. At a bare minimum, you need a class that extends org.loboevolution.ua.NavigatorExtension. 
   Here's mine, just to give you an idea. Note the overrides, of course, because these are the main hooks into the   browser:

```
public class ExtensionImpl implements NavigatorExtension {
        private JMenu menu;
        private JMenuItem item;
        @Override
        public void init(NavigatorExtensionContext ctx) {}
        @Override
        public void windowOpening(NavigatorWindow window) {
            menu = new JMenu("Greetings");
            item = new JMenuItem("Hello");
            menu.add(item);
            item.addActionListener(new ActionListener() {
                public void actionPerformed(ActionEvent arg0) {
                    JOptionPane.showMessageDialog(null, "hello world");
                }
            });
            window.addMenu("Demo", menu);
        }
        @Override
        public void windowClosing(NavigatorWindow window) {}
        @Override
        public void destroy() {}
    }
```

Now create a properties file called lobo-extension.properties, in your src structure, at the highest level, and add the following info:

```
extension.name=Demo Lobo Extension
extension.description=This is a demo extension                      
extension.by=Geertjan Wielenga
extension.version=0.1
extension.class=demoloboplugin.ExtensionImpl
extension.priority=4
```
Compile the plugin, creating a JAR that you put in the distro's ext folder. Below, mine is called "DemoLoboPlugin.jar".

Just restart the browser and there's your new menu. Since it is this easy to extend the browser, I'm hoping this intro has grabbed your imagination and that you'll support this super cool browser. If you love Java, you'll love this browser. Downloading the distro and setting things up was as simple as unjarring and then running java -jar from the command line. Here's hoping that the people behind this project will publish MANY small samples demonstrating the ways in which the browser can be extended. That way, they'd be giving developers handholds to making this browser all that it should be.

[Plugging into Lobo's Pure Java Web Browser ](https://dzone.com/articles/plugging-lobos-pure-java-web-b)