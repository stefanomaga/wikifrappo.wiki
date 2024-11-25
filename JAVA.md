# CMD

## JAR

Run jar file in command prompt

`java -jar <jar-file-name>.jar`

[Run jar file in command prompt](https://stackoverflow.com/questions/5774970/run-jar-file-in-command-prompt)

## Batch

[How to Create Batch file to run Java Executable jar | Pradeep Nailwal](https://www.youtube.com/watch?v=tYi1mlS94Yw)

## Launch4j

[Launch4j Executable Wrapper](https://sourceforge.net/projects/launch4j/)

# STRING

## Replace All

Use the `String.replaceAll()` method.

    String newUrlString = urlString.replaceAll(" ", "%20");

> Beware though that the first parameter is a regex expression, so if you want to split with a . (or any special regex char for that matter) you would have to do this \.

[how to replace space with %20 in java](https://stackoverflow.com/questions/31610444/how-to-replace-space-with-20-in-java)

# FILE

## List Files

File **listFiles()** method in Java with Examples
> The listFiles() method is a part of **File** class.
> The function returns an array of Files denoting the files in a given abstract pathname if the path name is a directory else returns null. 
> The function is an overloaded function. 
> One of the function does not have any parameter, the second function takes FilenameFilter object as parameter, the third function takes FileFilter object as parameter.

Function Signature:

`public File[] listFiles()`

[File listFiles() method in Java with Examples](https://www.geeksforgeeks.org/file-listfiles-method-in-java-with-examples/)

## Rename To

> The **renameTo()** method is a part of **File** class. 
> The renameTo() function is used to rename the abstract path name of a File to a given path name. 
> The function returns true if the file is renamed else returns false

Function Signature:

`public boolean renameTo(File destination)`

[File renameTo() method in Java with examples](https://www.geeksforgeeks.org/file-renameto-method-in-java-with-examples/)

## New File

    new File("/path/directory").mkdirs();

> Here "directory" is the name of the directory you want to create/exist.

[How to create a directory in Java?](https://stackoverflow.com/questions/3634853/how-to-create-a-directory-in-java)

## Delete File

To delete a file in Java, use the `delete()` method:

    import java.io.File;  // Import the File class

    public class DeleteFile {
      public static void main(String[] args) { 
        File myObj = new File("filename.txt"); 
        if (myObj.delete()) { 
          System.out.println("Deleted the file: " + myObj.getName());
        } else {
          System.out.println("Failed to delete the file.");
        } 
      } 
    }

[Java Delete Files](https://www.w3schools.com/Java/java_files_delete.asp)

## Delete Directory

    <!-- https://mvnrepository.com/artifact/commons-io/commons-io -->
    <dependency>
        <groupId>commons-io</groupId>
        <artifactId>commons-io</artifactId>
        <version>2.6</version>
    </dependency>

Just a one-liner.

    import org.apache.commons.io.FileUtils;
    FileUtils.deleteDirectory(new File(destination));

[How to delete a folder with files using Java](https://stackoverflow.com/questions/20281835/how-to-delete-a-folder-with-files-using-java)

## Copy & Replace Existing

You need to pass `Path` arguments as explained by the error message:

    Path from = cfgFilePath.toPath(); //convert from File to Path
    Path to = Paths.get(strTarget); //convert from String to Path
    Files.copy(from, to, StandardCopyOption.REPLACE_EXISTING);

> That assumes your `strTarget` is a valid path.

[Copy file in Java and replace existing target](https://stackoverflow.com/questions/17169541/copy-file-in-java-and-replace-existing-target)

## Copy & Create Direcories

This is very easy with **Files.createDirectories()**.

    Path source = Path.of("c:/dir/dir-x/file.ext");
    Path target = Path.of("c:/target-dir/dir-y/target-file.ext");
    Files.createDirectories(target.getParent());
    Files.copy(path, target, StandardCopyOption.REPLACE_EXISTING);    

> And do not worry if the directories already exist, in that case it will do nothing and keep going...

[Does Files.copy(Path,Path) create directories?](https://stackoverflow.com/questions/29597454/does-files-copypath-path-create-directories)

## Properties File Load

> If the file is placed under target/classes after compiling, then it is already in a directory that is part of the build path. The directory src/main/resources is the Maven default directory for such resources, and it is automatically placed to the build path by the Eclipse Maven plugin (M2E). So, there is no need to move your properties file.

The other topic is, how to retrieve such resources. Resources in the build path are automatically in the class path of the running Java program. Considering this, you should always load such resources with a class loader. Example code:

    String resourceName = "myconf.properties"; // could also be a constant
    ClassLoader loader = Thread.currentThread().getContextClassLoader();
    Properties props = new Properties();
    try(InputStream resourceStream = loader.getResourceAsStream(resourceName)) {
        props.load(resourceStream);
    }
    // use props here ...

[Cannot load properties file from resources directory](https://stackoverflow.com/questions/20348657/cannot-load-properties-file-from-resources-directory)

# THREAD

## Sleep

How Do I Pause or Delay Execution in Java?
> To pause execution in Java, you use the Thread.sleep() method. 
> This method can halt the execution of your program for a specified period of time.

We use `Thread.sleep(1000);` to pause the program for 1000 milliseconds (or 1 second). 
The program first prints ‘Sleeping…’, then waits for 1 second, and finally prints ‘Awake!’.

> This is a basic way to use Thread.sleep() in Java, but there’s much more to learn about pausing execution and managing the flow of your programs. Continue reading for more detailed information and advanced usage scenarios.

[Thread.sleep(): Your Guide to Pausing Execution in Java](https://ioflood.com/blog/java-sleep/)

# SPRING

## Controller

**Create a Resource Controller**
In Spring’s approach to building RESTful web services, HTTP requests are handled by a controller. 
These components are identified by the `@RestController` annotation, and the `GreetingController` shown in the following listing (from `src/main/java/com/example/restservice/GreetingController.java`) handles `GET` requests for `/greeting` by returning a new instance of the `Greeting` class:

    package com.example.restservice;

    import java.util.concurrent.atomic.AtomicLong;

    import org.springframework.web.bind.annotation.GetMapping;
    import org.springframework.web.bind.annotation.RequestParam;
    import org.springframework.web.bind.annotation.RestController;

    @RestController
    public class GreetingController {

    	    private static final String template = "Hello, %s!";
    	    private final AtomicLong counter = new AtomicLong();

	    @GetMapping("/greeting")
	    public Greeting greeting(@RequestParam(value = "name", defaultValue = "World") String name) {
	    	    return new Greeting(counter.incrementAndGet(), String.format(template, name));
	    }
    }

This controller is concise and simple, but there is plenty going on under the hood. We break it down step by step.

The `@GetMapping` annotation ensures that HTTP GET requests to `/greeting` are mapped to the `greeting()` method.

> There are companion annotations for other HTTP verbs (e.g. `@PostMapping` for POST). There is also a `@RequestMapping` annotation that they all derive from, and can serve as a synonym (e.g. `@RequestMapping(method=GET)`).

`@RequestParam` binds the value of the query string parameter `name` into the `name` parameter of the `greeting()` method. 
If the `name` parameter is absent in the request, the `defaultValue` of `World` is used.

The implementation of the method body creates and returns a new `Greeting` object with `id` and `content` attributes based on the next value from the `counter` and formats the given `name` by using the greeting `template`.

A key difference between a traditional MVC controller and the RESTful web service controller shown earlier is the way that the HTTP response body is created. 
Rather than relying on a view technology to perform server-side rendering of the greeting data to HTML, this RESTful web service controller populates and returns a `Greeting` object. 
The object data will be written directly to the HTTP response as JSON.

This code uses Spring `@RestController` annotation, which marks the class as a controller where every method returns a domain object instead of a view. It is shorthand for including both `@Controller` and `@ResponseBody`.

The `Greeting` object must be converted to JSON. 
Thanks to Spring’s HTTP message converter support, you need not do this conversion manually. 
Because **Jackson 2** is on the classpath, Spring’s `MappingJackson2HttpMessageConverter` is automatically chosen to convert the `Greeting` instance to JSON.

[Building a RESTful Web Service](https://spring.io/guides/gs/rest-service)

## CORS

**Controller Method CORS Configuration**
So that the RESTful web service will include CORS access control headers in its response, you have to add a `@CrossOrigi`n annotation to the handler method, as the following listing (from `src/main/java/com/example/restservicecors/GreetingController.java`) shows:

	@CrossOrigin(origins = "http://localhost:9000")
	@GetMapping("/greeting")
	public Greeting greeting(@RequestParam(required = false, defaultValue = "World") String name) {
		System.out.println("==== get greeting ====");
		return new Greeting(counter.incrementAndGet(), String.format(template, name));

This `@CrossOrigin` annotation enables cross-origin resource sharing only for this specific method. 
By default, its allows all origins, all headers, and the HTTP methods specified in the `@RequestMapping` annotation. 
Also, a `maxAge` of 30 minutes is used. 
You can customize this behavior by specifying the value of one of the following annotation attributes:

* `origins`
* `originPatterns`
* `methods`
* `allowedHeaders`
* `exposedHeaders`
* `allowCredentials`
* `maxAge`

In this example, we allow only `http://localhost:9000/` to send cross-origin requests.

> You can also add the `@CrossOrigin` annotation at the controller class level as well, to enable CORS on all handler methods of this class.

[Enabling Cross Origin Requests for a RESTful Web Service](https://spring.io/guides/gs/rest-service-cors)

## HTTPS

### Self-Signed Certificate

**Create Self-Signed Certificate**
> Before creating SSL Certificate first let's know what is SSL?
> When communication occurs between client and server i.e. two-way communication, then companies or organizations need to add SSL certificates to their websites to secure online transactions and to keep customer's data private. 
> If you want to know more about SSL refer to this article **SSL Certificate**.

Java Command to create self-signed certificate is given below:

    keytool -genkey -alias <alias> -storetype <storetype> -keyalg <keyalg> -keysize <keysize> -keystore <keystore> -validity <validity>

To create self-signed certificate, JDK comes under the process. 
If JDK is installed in the system, then the system already has keytool available. 
There is a certificate management utility keytool in JVM which is used to create self-signed certificate. 
Below is the Java code to create SSL Certificate:

    keytool -genkey -alias tomcat -storetype PKCS12 -keyalg RSA -keysize 2048 
    -keystore keystore.p12  -validity 3650
    Enter keystore password:
       Re-enter new password:
       What is your first and last name?
        [Unknown]: ABC DEF
       What is the name of your organizational unit?
        [Unknown]: GFG
       What is the name of your organization?
        [Unknown]: Geeksforgeeks
       What is the name of your City or Locality?
        [Unknown]: Noida
       What is the name of your State or Province?
        [Unknown]: Uttar Pradesh
       What is the two-letter country code for this unit?
        [Unknown]: IN
       Is CN = ABC DEF, OU= GFG, O = Geeksforgeeks, L = Noida, ST = Uttar Pradesh, C = IN correct?
       [no]: yes

Let us look at the commands below that we have written above:

* genkey: generates keypair
* alias: alias name for the item
* storetype: type of the keystore
* keyalg: algorithm to generate keypair
* keysize: size of the key
* keystore: name of the keystore
* validity: number of days validity

> After Executing this we will get a keystore containing SSL/TLS certificate.

### Application Properties

**Updating Application properties**
To enable HTTPs we have to update the application.properties file in the project with explanation of important properties like keystore path and password etc. 
Let us open **application.properties** file and define the following properties in the properties file.

    server.port = 443
    server.ssl.key-store = keystore.p12
    server.ssl.key-store-password = geeksforgeeks
    server.ssl.keyStoreType = PKCS12
    server.ssl.keyAlias = tomcat 

> Please refer to the below image if you are stuck somewhere.

If we are using YAML file, then for application.yml file we can use the following code for the same.

    server:
       port: 443
       ssl:
          key-store: keystore.p12
          key-store-password: geeksforgeeks
          keyStoreType: PKCS12
          keyAlias: tomcat

Let us know the SSL configuration below that we have added in application property file above.

* server.port: The port on which the application runs. Here we have used port 443 instead of using the default port 8080
* server.ssl.key-store: This is the path to the keystore which contains the SSL Certificate.
* server.ssl.key-store-password: password used to access the keystore.
* server.ssl.keyStoreType: type of the keystore, it can be PKCS12 or any other keystore type.
* server.ssl.keyAlias: alias used to identify the key.

[    How to Enable HTTPs in Spring Boot Application?](https://www.geeksforgeeks.org/how-to-enable-https-in-spring-boot-application/)

### Classpath

Classpath includes what you have **inside** you resources dir.

Try:

    cert.file=classpath:cert.p12

I'm assuming that you have standard maven catalog structure.

[specify files in resources folder in spring application.properties file](https://stackoverflow.com/questions/32278204/specify-files-in-resources-folder-in-spring-application-properties-file)

## Favicon

For me it was `th:href="@{/favicon.ico}"` to resolve `/src/main/resources/static/favicon.ico`

[Spring Boot custom favicon.ico not showing](https://stackoverflow.com/questions/46302090/spring-boot-custom-favicon-ico-not-showing)

# SWING

## Import

There's no relationship between nested packages in Java.
`javax.swing.*` will only import classes directly found in `javax.swing`, `javax.swing.border` is considered a different unrelated package altogether from a language standpoint.

[How do java Imports work (swing)?](https://stackoverflow.com/questions/31144154/how-do-java-imports-work-swing)

## Disable JButton

> You need that code to be in the actionPerformed(...) of the ActionListener registered with the Start button, not for the Start button itself.

You can add a simple ActionListener like this:     
     
      JButton startButton = new JButton("Start");
      startButton.addActionListener(new ActionListener() {
       public void actionPerformed(ActionEvent ae) {
        startButton.setEnabled(false);
        stopButton.setEnabled(true);
       }
      }
     );

> note that your startButton above will need to be `final` in the above example if you want to create the anonymous listener in local scope.

[How to disable javax.swing.JButton in java?](https://stackoverflow.com/questions/1625855/how-to-disable-javax-swing-jbutton-in-java)

## Undecorated

Here's a related example using `setUndecorated()` to disable the frame decorations.

    import java.awt.EventQueue;
    import java.awt.event.ActionEvent;
    import javax.swing.AbstractAction;
    import javax.swing.JButton;
    import javax.swing.JFrame;
    import javax.swing.JLabel;
    import javax.swing.JPanel;

    public class FrameTest implements Runnable {

        public static void main(String[] args) {
            EventQueue.invokeLater(new FrameTest());
        }

        @Override
        public void run() {
            JFrame f = new JFrame();
            f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            f.setUndecorated(true);
            JPanel panel = new JPanel();
            panel.add(new JLabel("Stackoverflow!"));
            panel.add(new JButton(new AbstractAction("Close") {
                @Override
                public void actionPerformed(ActionEvent e) {
                    System.exit(0);
                }
            }));
            f.add(panel);
            f.pack();
            f.setLocationRelativeTo(null);
            f.setVisible(true);
        }
    }

[How do I remove the maximize and minimize buttons from a JFrame?](https://stackoverflow.com/questions/2665355/how-do-i-remove-the-maximize-and-minimize-buttons-from-a-jframe)

## Title Bar

How to change TitleBar icon in Java AWT and Swing
> The setIconImage() method of Frame class is used to change the icon of Frame or Window. 
> It changes the icon which is displayed at the left side of Frame or Window.

> The Toolkit class is used to get instance of Image class in **AWT** and **Swing**.

> Toolkit class is the **abstract super** class of every implementation in the Abstract Window Toolkit(AWT). 
> Subclasses of Toolkit are used to bind various components. 
> It inherits **Object class**.

Example to change TitleBar icon in Java Swing

    import javax.swing.*;  
    import java.awt.*;  
    class IconExample {   
     IconExample(){   
      JFrame f=new JFrame();   
      Image icon = Toolkit.getDefaultToolkit().getImage("D:\\icon.png");  
      f.setIconImage(icon);  
      f.setLayout(null);   
      f.setSize(200,200);   
      f.setVisible(true);   
     }   
     public static void main(String args[]){   
      new ToolkitExample();   
     }   
    }  

[How to change TitleBar icon in Java AWT and Swing](https://www.javatpoint.com/how-to-change-titlebar-icon-in-java-awt-swing#:~:text=How%20to%20change%20TitleBar%20icon%20in%20Java%20AWT%20and%20Swing&text=The%20setIconImage()%20method%20of,class%20in%20AWT%20and%20Swing.)

## Grid Layout

> **GridLayout** arranges components into regularly spaced rows and columns. 
> The components are arbitrarily resized to fit the grid; their minimum and preferred sizes are consequently ignored. 
> **GridLayout** is most useful for arranging identically sized objects—perhaps a set of **JPanels**, each using a different layout manager.

> **GridLayout** takes the number of rows and columns in its constructor. 
> If you subsequently give it too many objects to manage, it adds extra columns to make the objects fit. 
> You can also set the number of rows or columns to **0**, which means that you don’t care how many elements the layout manager packs in that dimension. > For example, **GridLayout(2,0)** requests a layout with two rows and an unlimited number of columns; if you put 10 components into this layout, you’ll get 2 rows of 5 columns each.

The following example sets a GridLayout with three rows and two columns as its layout manager:

    import java.awt.*;
    import java.awt.event.*;
    import javax.swing.*;

    public class Grid extends JPanel {

      public Grid() {
        setLayout(new GridLayout(3, 2));
        add(new JButton("One"));
        add(new JButton("Two"));
        add(new JButton("Three"));
        add(new JButton("Four"));
        add(new JButton("Five"));
      }

      public static void main(String[] args) {
        JFrame frame = new JFrame("Grid");
        frame.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
        frame.setSize(200, 200);
        frame.setLocation(200, 200);
        frame.setContentPane(new Grid());
        frame.setVisible(true);
      }
    }

[GridLayout](https://www.oreilly.com/library/view/learning-java-4th/9781449372477/ch19s02.html#:~:text=GridLayout%20arranges%20components%20into%20regularly,using%20a%20different%20layout%20manager.)

## File Choser

    import java.awt.BorderLayout;
    import java.awt.Container;
    import java.awt.GridLayout;
    import java.awt.event.ActionEvent;
    import java.awt.event.ActionListener;

    import javax.swing.JButton;
    import javax.swing.JFileChooser;
    import javax.swing.JFrame;
    import javax.swing.JPanel;
    import javax.swing.JTextField;

    public class FileChooserTest extends JFrame {
      private JTextField filename = new JTextField(), dir = new JTextField();

      private JButton open = new JButton("Open"), save = new JButton("Save");

      public FileChooserTest() {
        JPanel p = new JPanel();
        open.addActionListener(new OpenL());
        p.add(open);
        save.addActionListener(new SaveL());
        p.add(save);
        Container cp = getContentPane();
        cp.add(p, BorderLayout.SOUTH);
        dir.setEditable(false);
        filename.setEditable(false);
        p = new JPanel();
        p.setLayout(new GridLayout(2, 1));
        p.add(filename);
        p.add(dir);
        cp.add(p, BorderLayout.NORTH);
      }

      class OpenL implements ActionListener {
        public void actionPerformed(ActionEvent e) {
          JFileChooser c = new JFileChooser();
          // Demonstrate "Open" dialog:
          int rVal = c.showOpenDialog(FileChooserTest.this);
          if (rVal == JFileChooser.APPROVE_OPTION) {
            filename.setText(c.getSelectedFile().getName());
            dir.setText(c.getCurrentDirectory().toString());
          }
          if (rVal == JFileChooser.CANCEL_OPTION) {
            filename.setText("You pressed cancel");
            dir.setText("");
          }
        }
      }

      class SaveL implements ActionListener {
        public void actionPerformed(ActionEvent e) {
          JFileChooser c = new JFileChooser();
          // Demonstrate "Save" dialog:
          int rVal = c.showSaveDialog(FileChooserTest.this);
          if (rVal == JFileChooser.APPROVE_OPTION) {
            filename.setText(c.getSelectedFile().getName());
            dir.setText(c.getCurrentDirectory().toString());
          }
          if (rVal == JFileChooser.CANCEL_OPTION) {
            filename.setText("You pressed cancel");
            dir.setText("");
          }
        }
      }

      public static void main(String[] args) {
    run(new FileChooserTest(), 250, 110);
      }

      public static void run(JFrame frame, int width, int height) {
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setSize(width, height);
        frame.setVisible(true);
      }
    } 

[Demonstration of File dialog boxes : File Chooser « Swing JFC « Java](http://www.java2s.com/Code/Java/Swing-JFC/DemonstrationofFiledialogboxes.htm)

## Show Open Dialog

> Usually, the parent class passed to JDialogs is the main JFrame of the application. 
> Among other things, this allows for the dialog to be centered over the app's window.

> Hopefully your action class will have access to the main frame and can pass a reference to it. 
> One way to achieve this might be to pass the main frame as an argument to the `ActionUsuels` constructor.

> Failing that, `null` is also a valid parent specification. 
> Given `null`, the dialog is centered on the screen but generally works OK anyway.

[How to use JFileChooser.showOpenDialog() in a non component class?](https://stackoverflow.com/questions/1974807/how-to-use-jfilechooser-showopendialog-in-a-non-component-class)


## JFrame Location

You can do this yourself by calculating the position based on the size of the screen and the frame.

    static void setLocationToTopRight(JFrame frame) {
        GraphicsConfiguration config = frame.getGraphicsConfiguration();
        Rectangle bounds = config.getBounds();
        Insets insets = Toolkit.getDefaultToolkit().getScreenInsets(config);

        int x = bounds.x + bounds.width - insets.right - frame.getWidth();
        int y = bounds.y + insets.top;
        frame.setLocation(x, y);
    }

> The screen insets include places where a window is not expected to occupy, like task bars and the Mac menu bar. 
> It's possible there is an OS where you can place something on the right side of the screen which would interfere with the window placement if you didn't subtract the insets. 
> (I think Ubuntu can do that, actually, but I don't remember whether a window is placed on top of or behind the menu.)

[How can I set jFrame Location at right of Screen?](https://stackoverflow.com/questions/50498314/how-can-i-set-jframe-location-at-right-of-screen)

## Dispose on Close

> Your JFrame default close action can be set to "`DISPOSE_ON_CLOSE`" instead of `EXIT_ON_CLOSE` (why people keep using EXIT_ON_CLOSE is beyond me).

> If you have any undisposed windows or non-daemon threads, your application will not terminate. This should be considered a error (and solving it with System.exit is a very bad idea).

> The most common culprits are java.util.Timer and a custom Thread you've created. Both should be set to daemon or must be explicitly killed.

> If you want to check for all active frames, you can use `Frame.getFrames()`. If all Windows/Frames are disposed of, then use a debugger to check for any non-daemon threads that are still running.

[How to close a Java Swing application from the code](https://stackoverflow.com/questions/258099/how-to-close-a-java-swing-application-from-the-code)

## JFrame Rounded Corners

    yourframe.setUndecorated(true);
    yourframe.setBackground(new Color(0, 0, 0, 180));
    yourframe.addComponentListener(new ComponentAdapter() {
     @Override
     public void componentResized(ComponentEvent e) {
      setShape(new RoundRectangle2D.Double(0, 0, getWidth(), getHeight(), 80, 80));
     }
    });

[Java rounded corners on JFrame?](https://stackoverflow.com/questions/18935558/java-rounded-corners-on-jframe)

## SetBorder

`setBorder(BorderFactory.createEmptyBorder(int top, int left, int bottom, int right));`

[setting horizontal and vertical margins](https://stackoverflow.com/questions/5854005/setting-horizontal-and-vertical-margins)

## setVisible

> **setVisible( boolean )** controls whether a Component and its children are displayed on the screen. 
> **setVisible( false )** hides a Component by marking it as invisible. 
> **setVisible( true )** reveals a Component by marking it as visible. 
> **hide()** and **show()** are now deprecated.

[setVisible : Java Glossary](https://www.mindprod.com/jgloss/setvisible.html)

## JButton Transparent

    button.setOpaque(false);
    button.setContentAreaFilled(false);
    button.setBorderPainted(false);

[Transparent JButton](https://stackoverflow.com/questions/4585867/transparent-jbutton)

## ImageIcon Load

There's a much easier way to load and set an image as a frame icon:

`frame.setIconImage(new ImageIcon(getClass().getResource("/resources/icon.gif")).getImage());`

> You don't even have to use a try-catch block because `ImageIcon` does not throw any declared exceptions. 
> And due to `getClass().getResource()`, it works both from file system and from a jar depending how you run your application.

If you need to check whether the image is available, you can check if the URL returned by `getResource()` is `null`:

`URL url = getClass().getResource("/resources/icon.gif");`

[Loading resources like images while running project distributed as JAR archive](https://stackoverflow.com/questions/9864267/loading-resources-like-images-while-running-project-distributed-as-jar-archive)

## ImageIcon Resize

> Resizing the icon is not straightforward. You need to use Java's graphics 2D to scale the image. The first parameter is a Image class which you can easily get from `ImageIcon class`. You can use `ImageIcon` class to load your image file and then simply call getter method to get the image.

    private Image getScaledImage(Image srcImg, int w, int h){
        BufferedImage resizedImg = new BufferedImage(w, h, BufferedImage.TYPE_INT_ARGB);
        Graphics2D g2 = resizedImg.createGraphics();
        g2.setRenderingHint(RenderingHints.KEY_INTERPOLATION, RenderingHints.VALUE_INTERPOLATION_BILINEAR);
        g2.drawImage(srcImg, 0, 0, w, h, null);
        g2.dispose();
        return resizedImg;
    }

[How to resize JLabel ImageIcon?](https://stackoverflow.com/questions/6714045/how-to-resize-jlabel-imageicon)

## FlatLaf

> **FlatLaf** is a modern **open-source** cross-platform Look and Feel for Java Swing desktop applications.

> It looks almost flat (no shadows or gradients), clean, simple and elegant. FlatLaf comes with **Light**, **Dark**, **IntelliJ** and **Darcula** themes, scales on **HiDPI** displays and runs on Java 8 or newer.

> The look is heavily inspired by **Darcula** and **IntelliJ** themes from IntelliJ IDEA 2019.2+ and uses almost the same colors and icons.

[FlatLaf - Flat Look and Feel](https://www.formdev.com/flatlaf/)

# LOMBOK

## Maven Dependency

> Lombok is a Java library that provides annotations to simplify Java development by automating the generation of boilerplate code. 
Key features include automatic generation of getters, setters, equals, hashCode, and toString methods, as well as a facility for automatic resource management. 
It aims to reduce the amount of manual coding, thereby streamlining the codebase and reducing potential for errors.

    <!-- https://mvnrepository.com/artifact/org.projectlombok/lombok -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.34</version>
        <scope>provided</scope>
    </dependency>

[Project Lombok » 1.18.34](https://mvnrepository.com/artifact/org.projectlombok/lombok/1.18.34)


## @Getter and @Setter Annotations

Lombok provides two accessor annotations, @Getter and @Setter. 
We can annotate every field or simply mark the whole class with them. 
Generated methods will be public by default. 
However, we can change the access level to protected, package, or private. 
Let’s see an example:

    @Setter
    @Getter
    public class User {
        private long id;
        private String login;
        private int age;
    }

We can use the delombok option from the plugin in our IDE and see the code Lombok generated:

    public class User {
        private long id;
        private String login;
        private int age;

        public long getId() {
            return this.id;
        }

        public String getLogin() {
            return this.login;
        }

        public int getAge() {
            return this.age;
        }

        public void setId(long id) {
            this.id = id;
        }

        public void setLogin(String login) {
            this.login = login;
        }

        public void setAge(int age) {
            this.age = age;
        }
    }

> As we can observe, all getters and setters were created. 
> **Getter and setters for all fields are public because we didn’t specify the access level on any field explicitly.**

[Omitting Getter or Setter in Lombok](https://www.baeldung.com/lombok-omit-getter-setter)

# INTELLIJ IDEA

## JAR

[How to export executable JAR from IntelliJ Project](https://www.youtube.com/watch?v=ZlyTn8PZ3Fc)

## Tomcat

[How to Install Tomcat in IntelliJ IDEA & Run JSP Project](https://www.youtube.com/watch?v=Tf-xyLBW9nI)

## Spring

[Setup your first Spring Boot Application in IntelliJ Community #springframework #java](https://www.youtube.com/watch?v=QHIxkaMnYnQ)

## spring-boot-starter-tomcat

Deleting provided scope of spring-boot-starter-tomcat dependency helps me.

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-tomcat</artifactId>
    </dependency>

[IntelliJ Process finished with exit code 0 when spring-boot run](https://stackoverflow.com/questions/32758996/intellij-process-finished-with-exit-code-0-when-spring-boot-run)

## Server Port

By default springboot uses port 8080,you can change the port from 8080 to someother port,you can configure this in your application.properties file

    Server.port= anyportnumber

> I think this is the one you are looking for!,,Hope this helps

[Running Spring Boot application but Jenkins hijacks the port](https://stackoverflow.com/questions/75215583/running-spring-boot-application-but-jenkins-hijacks-the-port)

# JAVADOC

## @author Tag

Let’s have a look at the @author tag provided by javadoc and why i think you should not use it at all.

    /**
    * @author John Doe
    */
    public class User {
    }

> This will add an “Author” entry to the generated docs. It’s also likely to be a comma separated list of authors. Which leads to the fact that if you change the file you should probably also add your name to the tag. Sometimes there is no author tag at all and in some files the author has not been working in the company for years, although the class keeps being changed by other developers without updating the `@author` tag.

[@author tags in javadoc](https://www.hodler.co/2015/10/11/author-tag-in-javadoc/)

## @param Tag

> The @param tag is the standard tag to document parameters and generic type parameters for public methods, **constructors**, classes, etc.

A good Javadoc comment must properly describe method parameters for easy comprehension. Here’s the basic basic syntax:

    /**
     * @param [parameter name] [parameter description]
     */

> **The syntax starts with the @param tag and a placeholder for the parameter name in a method or constructor signature.** 
Finally, we have a placeholder to describe the purpose of the parameter.

For generic type, there’s a slight change in the syntax:

    /**
     * @param [<parameter type>] [parameter type description]
     */

The **parameter type** must be inside an angle bracket. 
Then, we describe the type parameter.

[How to Document Generic Type](https://www.baeldung.com/java-javadoc-generic-type-parameters#:~:text=2.-,%40param%20Tag,%2C%20constructors%2C%20classes%2C%20etc.&text=The%20syntax%20starts%20with%20the,a%20method%20or%20constructor%20signature.)

## @returnTag

> Omit @return for methods that return void and for constructors; **include it for all other methods, even if its content is entirely redundant with the method description.** 
Having an explicit @return tag makes it easier for someone to find the return value quickly. 
Whenever possible, supply return values for special cases (such as specifying the value returned when an out-of-bounds argument is supplied).

[Javadoc @return tag comment duplication necessary?](https://stackoverflow.com/questions/10088311/javadoc-return-tag-comment-duplication-necessary)

## Doc Comments

[How to Write Doc Comments for the Javadoc Tool](https://www.oracle.com/au/technical-resources/articles/java/javadoc-tool.html)

# LOG

## Log4J

> Just to get you going you have two simple approaches you can take.

First one is to just add this line to your main method:

    `BasicConfigurator.configure();`

Second approach is to add this standard `log4j.properties` (taken from the above mentioned guide) file to your classpath:

    # Set root logger level to DEBUG and its only appender to A1.
    log4j.rootLogger=DEBUG, A1

    # A1 is set to be a ConsoleAppender.
    log4j.appender.A1=org.apache.log4j.ConsoleAppender

    # A1 uses PatternLayout.
    log4j.appender.A1.layout=org.apache.log4j.PatternLayout
    log4j.appender.A1.layout.ConversionPattern=%-4r [%t] %-5p %c %x - %m%n

[No appenders could be found for logger(log4j)?](https://stackoverflow.com/questions/12532339/no-appenders-could-be-found-for-loggerlog4j?page=1&tab=scoredesc#tab-top)

## SLF4J

> I had the same issue with WebSphere 6.1. As Ceki pointed out, there were tons of jars that WebSphere was using and one of them was pointing to an older version of slf4j.

> The No-Op fallback happens only with slf4j 1.6+ so anything older than that will throw an exception and halts your deployment.

> There is a documentation in **SLf4J site** which resolves this. 
> I followed that and added `slf4j-simple-1.6.1.jar` to my application along with `slf4j-api-1.6.1.jar` which I already had.

> If you use Maven, add the following dependencies in your pom.xml file, with `${slf4j.version}` being **the latest version of slf4j**

    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-api</artifactId>
        <version>${slf4j.version}</version>
    </dependency>
    <dependency>
         <groupId>org.slf4j</groupId>
       <artifactId>slf4j-simple</artifactId>
        <version>${slf4j.version}</version>
    </dependency>

[SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder"](https://stackoverflow.com/questions/7421612/slf4j-failed-to-load-class-org-slf4j-impl-staticloggerbinder)

# SYNOLOGY

## DSM4J

**How to use it** add the maven repository to your pom.xml

        <dependency>
            <groupId>com.github.ccenyo</groupId>
            <artifactId>DSM4J</artifactId>
            <version>1.2.1</version>
        </dependency>

##Basic usage

    DsmAuth auth = DsmAuth.fromResource("env.properties");
    DsmFileStationClient client = DsmFileStationClient.login(auth);
    
    //get the list of all folders in a ROOT_FOLDER = /homes
    Response<DsmListFolderResponse> response = client.ls(ROOT_HOME).call();

    //Files
    response.getData().getFiles();
you can create an auth object in different ways

    DsmAuth auth = DsmAuth.fromResource("env.properties");
or

    DsmAuth dsmAuth = DsmAuth.fromFile(file);
or

    DsmAuth dsmAuth = DsmAuth.of(host, port, username, password);

[DSM4J](https://github.com/ccenyo/DSM4J)Create a Resource Controller
In Spring’s approach to building RESTful web services, HTTP requests are handled by a controller. These components are identified by the [@RestController](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/bind/annotation/RestController.html) annotation, and the GreetingController shown in the following listing (from src/main/java/com/example/restservice/GreetingController.java) handles GET requests for /greeting by returning a new instance of the Greeting class:

package com.example.restservice;

import java.util.concurrent.atomic.AtomicLong;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class GreetingController {

	private static final String template = "Hello, %s!";
	private final AtomicLong counter = new AtomicLong();

	@GetMapping("/greeting")
	public Greeting greeting(@RequestParam(value = "name", defaultValue = "World") String name) {
		return new Greeting(counter.incrementAndGet(), String.format(template, name));
	}
}
This controller is concise and simple, but there is plenty going on under the hood. We break it down step by step.

The @GetMapping annotation ensures that HTTP GET requests to /greeting are mapped to the greeting() method.

There are companion annotations for other HTTP verbs (e.g. @PostMapping for POST). There is also a @RequestMapping annotation that they all derive from, and can serve as a synonym (e.g. @RequestMapping(method=GET)).
@RequestParam binds the value of the query string parameter name into the name parameter of the greeting() method. If the name parameter is absent in the request, the defaultValue of World is used.

The implementation of the method body creates and returns a new Greeting object with id and content attributes based on the next value from the counter and formats the given name by using the greeting template.

A key difference between a traditional MVC controller and the RESTful web service controller shown earlier is the way that the HTTP response body is created. Rather than relying on a view technology to perform server-side rendering of the greeting data to HTML, this RESTful web service controller populates and returns a Greeting object. The object data will be written directly to the HTTP response as JSON.

This code uses Spring [@RestController](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/bind/annotation/RestController.html) annotation, which marks the class as a controller where every method returns a domain object instead of a view. It is shorthand for including both @Controller and @ResponseBody.

The Greeting object must be converted to JSON. Thanks to Spring’s HTTP message converter support, you need not do this conversion manually. Because [Jackson 2](https://github.com/FasterXML/jackson) is on the classpath, Spring’s [MappingJackson2HttpMessageConverter](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/http/converter/json/MappingJackson2HttpMessageConverter.html) is automatically chosen to convert the Greeting instance to JSON.































