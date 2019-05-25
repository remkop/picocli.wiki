## Annotation Processor

This release includes the first cut of an annotation processor that can build a model from the picocli annotations at compile time rather than at runtime. 

Use this if you’re interested in:
* **Compile time error checking**. Some combinations of annotations and attributes are invalid. The annotation processor will let you know immediately instead of when you run your tests, resulting in shorter feedback cycles.
* **Graal native images**. The annotation processor generates/updates Graal configuration files under `$OUTPUT_CLASSES/META-INF/native-image` during compilation. By embedding these configuration files, your jar is instantly Graal-enabled. In most cases no further configuration is needed to generate a native image.

### Enabling the Annotation Processor

Since Java 6, annotation processing is part of the standard `javac` compiler, but many IDEs and build tools require something extra to enable annotation processing. 

#### IDE
[This page](https://immutables.github.io/apt.html) shows the steps to configure Eclipse and IntelliJ IDEA to enable annotation processing.

#### Maven
In Maven, the simplest is to specify the `picocli-codegen` module on the classpath as a `provided` dependency. This prevents it from being a transitive dependency included in the artifact the module produces. 

```
<dependency>
  <groupId>info.picocli</groupId>
  <artifactId>picocli</artifactId>
  <version>4.0.0-beta-1</version>
</dependency>

<dependency>
  <groupId>info.picocli</groupId>
  <artifactId>picocli-codegen</artifactId>
  <version>4.0.0-beta-1</version>
  <provided>true</provided>
</dependency>
```

This is simple but won’t let you configure any options to the processor. See below. 


#### Gradle
Gradle 4.6 [introduced](https://docs.gradle.org/4.6/release-notes.html#convenient-declaration-of-annotation-processor-dependencies) the `annotationProcessor` path, separate from the `compile` classpath. 

Since Gradle 5, annotation processors on the compile classpath *are not run* during the build. You need to add them to the processor path instead. 

```
dependencies {
    compileOnly('info.picocli:picocli:4.0.0-beta-1')
    annotationProcessor 'info.picocli:picocli-codegen:4.0.0-beta-1'
    // compile 'info.picocli:picocli-codegen:4.0.0-beta-1' <-- this will not work!
    // other dependencies...
}
```

### Processor Options

The annotation processor supports the following options:
* `project` - output subdirectory
* `disable.proxy.config` - don’t generate `proxy-config.json`
* `disable.reflect.config` - don’t generate `reflect-config.json`
* `disable.resources.config` - don’t generate `resources-config.json`

The `project` option allows you to specify a subdirectory under 
 under `$OUTPUT_CLASSES/META-INF/native-image/picocli-generated/` where the annotation processor writes the Graal configuration files.

It is a good idea to specify the `project` option with a unique value for your project, especially if multiple Graal-enabled jars are shaded into a single uberjar. The GraalVM project suggests using the `$groupId/$artifactId` Maven coordinates. 

#### Maven

To set an option in Maven, you need to use the `maven-compiler-plugin` and configure a `annotationProcessors` section. 

```
<build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.5.1</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                    <encoding>UTF-8</encoding>
              
<configuration>
  <annotationProcessorPaths>
    <path>
      <groupId>info.picocli</groupId>
      <artifactId>picocli-codegen</artifactId>
      <version>1.2.3</version>
    </path>
    <!-- ... more ... -->
  </annotationProcessorPaths>
  <compilerArgs>
    <arg>-Adisable.proxy.config=true</arg>
    <arg>-Aproject=$groupId/$artifactId</arg>
  </compilerArgs>
</configuration>
                    <annotationProcessors>
                        <annotationProcessor>org.rapster.xxx.xxx.xxComponentProcessor</annotationProcessor>
                    </annotationProcessors>
                    <compilerArgs>
                       <arg>-Aproject=$groupId/$artifactId</arg>
                    </compilerArgs>
                </configuration>
            </plugin>
        </plugins>
    </build>
```

See https://maven.apache.org/plugins/maven-compiler-plugin/compile-mojo.html for details. 

### Graal Example