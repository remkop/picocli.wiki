```
Index: picocli-codegen/README.md
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- picocli-codegen/README.md	(revision )
+++ picocli-codegen/README.md	(revision )
@@ -14,3 +14,88 @@
 The output of `ReflectionConfigGenerator` is intended to be passed to the `-H:ReflectionConfigurationFiles=/path/to/reflectconfig` option of the `native-image` GraalVM utility. This allows picocli-based applications to be compiled to a native image.
 
 See [Picocli on GraalVM: Blazingly Fast Command Line Apps](https://github.com/remkop/picocli/wiki/Picocli-on-GraalVM:-Blazingly-Fast-Command-Line-Apps) for details.
+
+### Generating GraalVM Reflection Configuration During the Build
+
+Below shows some examples of configuring your build to generate a GraalVM reflection configuration file with the `ReflectionConfigGenerator` tool during the build.
+
+Note that the `--output` option allows you to specify the path to the file to write the configuration to.
+When this option is omitted, the output is sent to standard out.
+ 
+The `ReflectionConfigGenerator` tool accepts any number of fully qualified class names of command classes
+(classes with picocli annotations like `@Command`, `@Option` and `@Parameters`).
+The resulting configuration file will contain entries for the reflected elements of all specified classes.
+
+#### Maven
+
+For Maven, add an `exec:java` goal to generate a Graal reflection configuration file with the `ReflectionConfigGenerator` tool.
+This example uses the `process-classes` phase of the build, there are [alternatives](http://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html).
+
+Note that the `picocli-codegen` module is only added as a dependency for the `exec` plugin, so it does not need to be added to the project dependencies.
+
+```xml
+<build>
+  <plugins>
+    <plugin>
+      <groupId>org.codehaus.mojo</groupId>
+      <artifactId>exec-maven-plugin</artifactId>
+      <version>1.6.0</version>
+      <executions>
+        <execution>
+          <id>generateGraalReflectionConfig</id>
+          <phase>process-classes</phase>
+          <goals>
+            <goal>java</goal>
+          </goals>
+        </execution>
+      </executions>
+      <configuration>
+        <includeProjectDependencies>true</includeProjectDependencies>
+        <includePluginDependencies>true</includePluginDependencies>
+        <mainClass>picocli.codegen.aot.graalvm.ReflectionConfigGenerator</mainClass>
+        <arguments>
+          <argument>--output=target/cli-reflect.json</argument>
+          <argument>com.your.package.YourCommand1</argument>
+          <argument>com.your.package.YourCommand2</argument>
+        </arguments>
+      </configuration>
+      <dependencies>
+        <dependency>
+          <groupId>info.picocli</groupId>
+          <artifactId>picocli-codegen</artifactId>
+          <version>3.6.1</version>
+          <type>jar</type>
+        </dependency>
+      </dependencies>
+    </plugin>
+  </plugins>
+</build>
+```
+
+#### Gradle
+
+For Gradle, add a custom configuration for the `picocli-codegen` module to your `gradle.build`.
+This allows us to add this module to the classpath of our custom task without adding it as a dependency to the "standard" build.
+
+```gradle
+configurations {
+    generateConfig
+}
+dependencies {
+    compile 'info.picocli:picocli:3.6.1'
+    generateConfig 'info.picocli:picocli-codegen:3.6.1'
+}
+```
+
+Then, add a custom task to run the `ReflectionConfigGenerator` tool.
+This example generates the file during the `assemble` lifecycle task, there are [alternatives](https://docs.gradle.org/current/userguide/java_plugin.html#sec:java_tasks).
+
+```gradle
+task(generateGraalReflectionConfig, dependsOn: 'classes', type: JavaExec) {
+    main = 'picocli.codegen.aot.graalvm.ReflectionConfigGenerator'
+    classpath = configurations.generateConfig + sourceSets.main.runtimeClasspath
+    def outputFile = new File(project.buildDir, 'cli-reflect.json')
+    args = ["--output=$outputFile", 'com.your.package.YourCommand1', 'com.your.package.YourCommand2']
+}
+assemble.dependsOn generateGraalReflectionConfig
+```
\ No newline at end of file
```

----
```
Index: picocli-codegen/src/main/java/picocli/codegen/aot/graalvm/ReflectionConfigGenerator.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- picocli-codegen/src/main/java/picocli/codegen/aot/graalvm/ReflectionConfigGenerator.java	(revision )
+++ picocli-codegen/src/main/java/picocli/codegen/aot/graalvm/ReflectionConfigGenerator.java	(revision )
@@ -9,8 +9,12 @@
 import picocli.CommandLine.Model.OptionSpec;
 import picocli.CommandLine.Model.PositionalParamSpec;
 import picocli.CommandLine.Model.UnmatchedArgsBinding;
+import picocli.CommandLine.Option;
 import picocli.CommandLine.Parameters;
 
+import java.io.File;
+import java.io.FileWriter;
+import java.io.IOException;
 import java.lang.reflect.Field;
 import java.lang.reflect.Method;
 import java.lang.reflect.Proxy;
@@ -35,47 +39,74 @@
  * option of the {@code native-image} <a href="https://www.graalvm.org/docs/reference-manual/aot-compilation/">GraalVM utility</a>.
  * This allows picocli-based applications to be compiled to a native image.
  * </p><p>
- * If necessary, it is possible to exclude classes with system property {@code picocli.converters.excludes},
+ * If necessary, it is possible to exclude classes with system property {@code picocli.codegen.excludes},
  * which accepts a comma-separated list of regular expressions of the fully qualified class names that should
  * <em>not</em> be included in the resulting JSON String.
  * </p>
  *
- * @since 3.7
+ * @since 3.6.1
  */
 public class ReflectionConfigGenerator {
 
+    private static final String SYSPROP_CODEGEN_EXCLUDES = "picocli.codegen.excludes";
+    private static final String REFLECTED_FIELD_BINDING_CLASS = "picocli.CommandLine$Model$FieldBinding";
+    private static final String REFLECTED_METHOD_BINDING_CLASS = "picocli.CommandLine$Model$MethodBinding";
+    private static final String REFLECTED_FIELD_BINDING_FIELD = "field";
+    private static final String REFLECTED_METHOD_BINDING_METHOD = "method";
+    private static final String REFLECTED_BINDING_FIELD_SCOPE = "scope";
+
     @Command(name = "ReflectionConfigGenerator",
             description = {"Generates a JSON file with the program elements that will be " +
                     "accessed reflectively for the specified @Command classes. " +
                     "The generated JSON file can be passed to the -H:ReflectionConfigurationFiles=/path/to/reflectconfig " +
                     "option of the `native-image` GraalVM utility.",
                     "See https://github.com/oracle/graal/blob/master/substratevm/REFLECTION.md"},
-            mixinStandardHelpOptions = true, version = "picocli-codegen 3.7.0")
-    private static class App implements Callable<String> {
+            mixinStandardHelpOptions = true, version = "picocli-codegen ReflectionConfigGenerator 3.6.1")
+    private static class App implements Callable<Void> {
 
         @Parameters(arity = "1..*", description = "One or more classes to generate a GraalVM ReflectionConfiguration for.")
         Class<?>[] classes = new Class<?>[0];
 
-        //@Override
-        public String call() throws NoSuchFieldException, IllegalAccessException {
+        @Option(names = {"-o", "--output"}, description = "Output file to write the configuration to. " +
+                "If not specified, the configuration is written to the standard output stream.")
+        File outputFile;
+
+        public Void call() throws NoSuchFieldException, IllegalAccessException, IOException {
             List<CommandSpec> specs = new ArrayList<CommandSpec>();
             for (Class<?> cls : classes) {
                 specs.add(new CommandLine(cls).getCommandSpec());
             }
-            return new ReflectionConfigGenerator().generateReflectionConfig(specs.toArray(new CommandSpec[0]));
-        }
-    }
-
-    /**
-     * Runs this class as a standalone application, printing the resulting JSON String to {@code System.out}.
-     * @param args one or more fully qualified class names of {@code @Command}-annotated classes.
-     */
-    public static void main(String... args) {
-        String result = CommandLine.call(new App(), args);
-        if (result != null) {
-            System.out.println(result);
+            String result = new ReflectionConfigGenerator().generateReflectionConfig(specs.toArray(new CommandSpec[0]));
+            if (result != null) {
+                if (outputFile == null) {
+                    System.out.print(result);
+                } else {
+                    writeToFile(result);
+                }
+            }
+            return null;
         }
+
+        private void writeToFile(String result) throws IOException {
+            FileWriter writer = null;
+            try {
+                writer = new FileWriter(outputFile);
+                writer.write(result);
+            } finally {
+                if (writer != null) {
+                    writer.close();
+                }
+            }
+        }
     }
+
+    /**
+     * Runs this class as a standalone application, printing the resulting JSON String to a file or to {@code System.out}.
+     * @param args one or more fully qualified class names of {@code @Command}-annotated classes.
+     */
+    public static void main(String... args) {
+        CommandLine.call(new App(), args);
+    }
 
     /**
      * Returns a JSON String with the program elements that will be accessed reflectively for the specified
@@ -224,10 +255,10 @@
             if (getter == null) {
                 return;
             }
-            if ("picocli.CommandLine$Model$FieldBinding".equals(getter.getClass().getName())) {
+            if (REFLECTED_FIELD_BINDING_CLASS.equals(getter.getClass().getName())) {
                 visitFieldBinding(getter);
             }
-            if ("picocli.CommandLine$Model$MethodBinding".equals(getter.getClass().getName())) {
+            if (REFLECTED_METHOD_BINDING_CLASS.equals(getter.getClass().getName())) {
                 visitMethodBinding(getter);
             }
         }
@@ -236,26 +267,26 @@
             if (setter == null) {
                 return;
             }
-            if ("picocli.CommandLine$Model$FieldBinding".equals(setter.getClass().getName())) {
+            if (REFLECTED_FIELD_BINDING_CLASS.equals(setter.getClass().getName())) {
                 visitFieldBinding(setter);
             }
-            if ("picocli.CommandLine$Model$MethodBinding".equals(setter.getClass().getName())) {
+            if (REFLECTED_METHOD_BINDING_CLASS.equals(setter.getClass().getName())) {
                 visitMethodBinding(setter);
             }
         }
 
         private void visitFieldBinding(Object fieldBinding) throws IllegalAccessException, NoSuchFieldException {
-            Field field = (Field) accessibleField(fieldBinding.getClass(), "field").get(fieldBinding);
-            Object scope = accessibleField(fieldBinding.getClass(),"scope").get(fieldBinding);
+            Field field = (Field) accessibleField(fieldBinding.getClass(), REFLECTED_FIELD_BINDING_FIELD).get(fieldBinding);
+            Object scope = accessibleField(fieldBinding.getClass(), REFLECTED_BINDING_FIELD_SCOPE).get(fieldBinding);
             getOrCreateClass(scope.getClass()).addField(field.getName());
         }
 
         private void visitMethodBinding(Object methodBinding) throws IllegalAccessException, NoSuchFieldException {
-            Method method = (Method) accessibleField(methodBinding.getClass(), "method").get(methodBinding);
+            Method method = (Method) accessibleField(methodBinding.getClass(), REFLECTED_METHOD_BINDING_METHOD).get(methodBinding);
             ReflectedClass cls = getOrCreateClass(method.getDeclaringClass());
             cls.addMethod(method.getName(), method.getParameterTypes());
 
-            Object scope = accessibleField(methodBinding.getClass(),"scope").get(methodBinding);
+            Object scope = accessibleField(methodBinding.getClass(), REFLECTED_BINDING_FIELD_SCOPE).get(methodBinding);
             ReflectedClass scopeClass = getOrCreateClass(scope.getClass());
             if (!scope.getClass().equals(method.getDeclaringClass())) {
                 scopeClass.addMethod(method.getName(), method.getParameterTypes());
@@ -286,10 +317,10 @@
         }
 
         static boolean excluded(String fqcn) {
-            String[] excludes = System.getProperty("picocli.converters.excludes", "").split(",");
+            String[] excludes = System.getProperty(SYSPROP_CODEGEN_EXCLUDES, "").split(",");
             for (String regex : excludes) {
                 if (fqcn.matches(regex)) {
-                    System.err.printf("Class %s is excluded: (picocli.converters.excludes=%s)%n", fqcn, System.getProperty("picocli.converters.excludes"));
+                    System.err.printf("Class %s is excluded: (%s=%s)%n", fqcn, SYSPROP_CODEGEN_EXCLUDES, System.getProperty(SYSPROP_CODEGEN_EXCLUDES));
                     return true;
                 }
             }
```

and the test

```
Index: picocli-codegen/src/test/java/picocli/codegen/aot/graalvm/ReflectionConfigGeneratorTest.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- picocli-codegen/src/test/java/picocli/codegen/aot/graalvm/ReflectionConfigGeneratorTest.java	(revision )
+++ picocli-codegen/src/test/java/picocli/codegen/aot/graalvm/ReflectionConfigGeneratorTest.java	(revision )
@@ -3,6 +3,8 @@
 import org.junit.Test;
 
 import java.io.ByteArrayOutputStream;
+import java.io.File;
+import java.io.FileInputStream;
 import java.io.IOException;
 import java.io.InputStream;
 import java.io.PrintStream;
@@ -11,7 +13,7 @@
 
 public class ReflectionConfigGeneratorTest {
     @Test
-    public void testMain() throws IOException {
+    public void testMainStdOut() throws IOException {
         PrintStream old = System.out;
         ByteArrayOutputStream baos = new ByteArrayOutputStream();
         System.setOut(new PrintStream(baos));
@@ -22,16 +24,33 @@
             System.setOut(old);
         }
         String expected = read("/example-reflect.json");
-        expected.replace("\r\n", "\n");
-        expected.replace("\n", System.getProperty("line.separator"));
+        expected = expected.replace("\r\n", "\n");
+        expected = expected.replace("\n", System.getProperty("line.separator"));
 
         assertEquals(expected, baos.toString());
     }
 
+    @Test
+    public void testMainOutputFile() throws IOException {
+        File file = File.createTempFile("picocli-codegen", ".json");
+
+        ReflectionConfigGenerator.main("--output", file.getAbsolutePath(), Example.class.getName());
+
+        String expected = read("/example-reflect.json");
+        expected = expected.replace("\r\n", "\n");
+        expected = expected.replace("\n", System.getProperty("line.separator"));
+
+        String actual = readAndClose(new FileInputStream(file));
+
+        assertEquals(expected, actual);
+    }
+
     private String read(String resource) throws IOException {
-        InputStream in = null;
+        return readAndClose(getClass().getResourceAsStream(resource));
+    }
+
+    private String readAndClose(InputStream in) throws IOException {
         try {
-            in = getClass().getResourceAsStream(resource);
             byte[] buff = new byte[15000];
             int size = in.read(buff);
             return new String(buff, 0, size);
```

