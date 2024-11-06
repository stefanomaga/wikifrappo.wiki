# CMD

## JAR

Run jar file in command prompt

`java -jar <jar-file-name>.jar`

[Run jar file in command prompt](https://stackoverflow.com/questions/5774970/run-jar-file-in-command-prompt)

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

# IMAGE

There's a much easier way to load and set an image as a frame icon:

`frame.setIconImage(new ImageIcon(getClass().getResource("/resources/icon.gif")).getImage());`

> You don't even have to use a try-catch block because `ImageIcon` does not throw any declared exceptions. 
> And due to `getClass().getResource()`, it works both from file system and from a jar depending how you run your application.

If you need to check whether the image is available, you can check if the URL returned by `getResource()` is `null`:

`URL url = getClass().getResource("/resources/icon.gif");`

[Loading resources like images while running project distributed as JAR archive](https://stackoverflow.com/questions/9864267/loading-resources-like-images-while-running-project-distributed-as-jar-archive)

# THREAD

## Sleep

How Do I Pause or Delay Execution in Java?
> To pause execution in Java, you use the Thread.sleep() method. 
> This method can halt the execution of your program for a specified period of time.

We use `Thread.sleep(1000);` to pause the program for 1000 milliseconds (or 1 second). 
The program first prints ‘Sleeping…’, then waits for 1 second, and finally prints ‘Awake!’.

> This is a basic way to use Thread.sleep() in Java, but there’s much more to learn about pausing execution and managing the flow of your programs. Continue reading for more detailed information and advanced usage scenarios.

[Thread.sleep(): Your Guide to Pausing Execution in Java](https://ioflood.com/blog/java-sleep/)

# SWING

## Import

There's no relationship between nested packages in Java.
`javax.swing.*` will only import classes directly found in `javax.swing`, `javax.swing.border` is considered a different unrelated package altogether from a language standpoint.

[How do java Imports work (swing)?](https://stackoverflow.com/questions/31144154/how-do-java-imports-work-swing)

# INTELLIJ IDEA

[How to export executable JAR from IntelliJ Project](https://www.youtube.com/watch?v=ZlyTn8PZ3Fc)