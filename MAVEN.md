# NO POM

> you should run mvn clean command in the path of pom.xml

> for example if you have pom.xml in C:\javapro\first_example then you should run the command in this path.

[goal you specified requires a project to execute but there is no POM in this directory](https://stackoverflow.com/questions/67938054/goal-you-specified-requires-a-project-to-execute-but-there-is-no-pom-in-this-dir)

# Command NOT Recognized

1. Right click on My Computer >> Properties >> Advanced system settings >> **System Properties** window will get displayed Under Advanced >> Environment Variables
2. Click on **New** to set Environment Variables
3. Variable name: **JAVA_HOME** Variable value: C:\Program Files\Java\jdk1.8.0_121
4. Variable name: **M2** Variable value: %M2_HOME%\bin
5. Variable name: **M2_HOME** Variable value: C:\Program Files\Apache Software Foundation\apache-maven-3.5.0
6. Variable name: **Path** Variable value: %M2_HOME%\bin
7. Then click on Ok, ok, ok. Now restart you command prompt and check again with “mvn --version” to verify the mvn is running, you may **restart** your system also.

It should be working now.

[mvn command is not recognized as an internal or external command](https://stackoverflow.com/questions/19090928/mvn-command-is-not-recognized-as-an-internal-or-external-command)

# Reactor BOM

**Maven Installation**
Maven natively supports the BOM concept. 
First, you need to import the BOM by adding the following snippet to your `pom.xml`:

    <dependencyManagement> 
        <dependencies>
            <dependency>
                <groupId>io.projectreactor</groupId>
                <artifactId>reactor-bom</artifactId>
                <version>2024.0.0</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

Notice the `dependencyManagement` tag. This is in addition to the regular `dependencies` section.

If the top section (`dependencyManagement`) already exists in your pom, add only the contents.

Next, add your dependencies to the relevant reactor projects, as usual, except without a `<version>`, as follows:

    <dependencies>
        <dependency>
            <groupId>io.projectreactor</groupId>
            <artifactId>reactor-core</artifactId> 
        
        </dependency>
        <dependency>
            <groupId>io.projectreactor</groupId>
            <artifactId>reactor-test</artifactId> 
            <scope>test</scope>
        </dependency>
    </dependencies>

Dependency on the core library.
No version tag here.
`reactor-test` provides facilities to unit test reactive streams.

[Reactor 3 Reference Guide](https://projectreactor.io/docs/core/release/reference/gettingStarted.html)







