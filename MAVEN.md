# NO POM

> you should run mvn clean command in the path of pom.xml

> for example if you have pom.xml in C:\javapro\first_example then you should run the command in this path.

[goal you specified requires a project to execute but there is no POM in this directory](https://stackoverflow.com/questions/67938054/goal-you-specified-requires-a-project-to-execute-but-there-is-no-pom-in-this-dir)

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







