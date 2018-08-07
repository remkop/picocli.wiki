```
Index: src/main/java/picocli/CommandLine.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/main/java/picocli/CommandLine.java	(revision )
+++ src/main/java/picocli/CommandLine.java	(revision )
@@ -1943,7 +1943,7 @@
     }
     private static boolean empty(String str) { return str == null || str.trim().length() == 0; }
     private static boolean empty(Object[] array) { return array == null || array.length == 0; }
-    private static String str(String[] arr, int i) { return (arr == null || arr.length == 0) ? "" : arr[i]; }
+    private static String str(String[] arr, int i) { return (arr == null || arr.length <= i) ? "" : arr[i]; }
     private static boolean isBoolean(Class<?> type) { return type == Boolean.class || type == Boolean.TYPE; }
     private static CommandLine toCommandLine(Object obj, IFactory factory) { return obj instanceof CommandLine ? (CommandLine) obj : new CommandLine(obj, factory);}
     private static boolean isMultiValue(Class<?> cls) { return cls.isArray() || Collection.class.isAssignableFrom(cls) || Map.class.isAssignableFrom(cls); }
@@ -2259,6 +2259,15 @@
          * @see picocli.CommandLine.IFactory
          * @since 3.2 */
         Class<? extends Iterable<String>> completionCandidates() default NoCompletionCandidates.class;
+
+        /**
+         * Set {@code interactive=true} if this option will prompt the end user for a value (like a password).
+         * Only supported for single-value options (not arrays, collections or maps).
+         * When running on Java 6 or greater, this will use the {@link Console#readPassword()} API to get a value without echoing input to the console.
+         * @return whether this option prompts the end user for a value to be entered on the command line
+         * @since 3.5
+         */
+        boolean interactive() default false;
     }
     /**
      * <p>
@@ -2411,6 +2420,15 @@
          * @see picocli.CommandLine.IFactory
          * @since 3.2 */
         Class<? extends Iterable<String>> completionCandidates() default NoCompletionCandidates.class;
+
+        /**
+         * Set {@code interactive=true} if this positional parameter will prompt the end user for a value (like a password).
+         * Only supported for single-value positional parameters (not arrays, collections or maps).
+         * When running on Java 6 or greater, this will use the {@link Console#readPassword()} API to get a value without echoing input to the console.
+         * @return whether this positional parameter prompts the end user for a value to be entered on the command line
+         * @since 3.5
+         */
+        boolean interactive() default false;
     }
 
     /**
@@ -3895,6 +3913,7 @@
             private final Help.Visibility showDefaultValue;
 
             // parser fields
+            private final boolean interactive;
             private final boolean required;
             private final String splitRegex;
             private final Class<?> type;
@@ -3921,6 +3940,7 @@
                 converters = builder.converters == null ? new ITypeConverter<?>[0] : builder.converters;
                 showDefaultValue = builder.showDefaultValue == null ? Help.Visibility.ON_DEMAND : builder.showDefaultValue;
                 hidden = builder.hidden;
+                interactive = builder.interactive;
                 required = builder.required && builder.defaultValue == null; //#261 not required if it has a default
                 defaultValue = builder.defaultValue;
                 initialValue = builder.initialValue;
@@ -3974,12 +3994,19 @@
                 } else {
                     completionCandidates = builder.completionCandidates;
                 }
+                if (interactive && (arity.min != 1 || arity.max != 1)) {
+                    throw new InitializationException("Interactive options and positional parameters are only supported for arity=1, not for arity=" + arity);
+                }
             }
 
             /** Returns whether this is a required option or positional parameter.
              * @see Option#required() */
             public boolean required()      { return required; }
-    
+
+            /** Returns whether this option will prompt the user to enter a value on the command line.
+             * @see Option#interactive() */
+            public boolean interactive()   { return interactive; }
+
             /** Returns the description template of this option, before variables are rendered.
              * @see Option#description() */
             public String[] description()  { return description.clone(); }
@@ -4178,6 +4205,7 @@
                 private Range arity;
                 private String[] description;
                 private boolean required;
+                private boolean interactive;
                 private String paramLabel;
                 private String splitRegex;
                 private boolean hidden;
@@ -4205,6 +4233,7 @@
                     hidden = original.hidden;
                     paramLabel = original.paramLabel;
                     required = original.required;
+                    interactive = original.interactive;
                     showDefaultValue = original.showDefaultValue;
                     completionCandidates = original.completionCandidates;
                     splitRegex = original.splitRegex;
@@ -4217,6 +4246,9 @@
                 /** Returns whether this is a required option or positional parameter.
                  * @see Option#required() */
                 public boolean required()      { return required; }
+                /** Returns whether this option prompts the user to enter a value on the command line.
+                 * @see Option#interactive() */
+                public boolean interactive()   { return interactive; }
 
                 /** Returns the description of this option, used when generating the usage documentation.
                  * @see Option#description() */
@@ -4278,7 +4310,10 @@
 
                 /** Sets whether this is a required option or positional parameter, and returns this builder. */
                 public T required(boolean required)          { this.required = required; return self(); }
-    
+
+                /** Sets whether this option prompts the user to enter a value on the command line, and returns this builder. */
+                public T interactive(boolean interactive)          { this.interactive = interactive; return self(); }
+
                 /** Sets the description of this option, used when generating the usage documentation, and returns this builder.
                  * @see Option#description() */
                 public T description(String... description)  { this.description = Assert.notNull(description, "description").clone(); return self(); }
@@ -5034,6 +5069,7 @@
 
                 builder.arity(Range.optionArity(member));
                 builder.required(option.required());
+                builder.interactive(option.interactive());
                 builder.description(option.description());
                 Class<?>[] elementTypes = inferTypes(member.getType(), option.type(), member.getGenericType());
                 builder.auxiliaryTypes(elementTypes);
@@ -5054,6 +5090,7 @@
                 builder.required(arity.min > 0);
 
                 Parameters parameters = member.getAnnotation(Parameters.class);
+                builder.interactive(parameters.interactive());
                 builder.description(parameters.description());
                 Class<?>[] elementTypes = inferTypes(member.getType(), parameters.type(), member.getGenericType());
                 builder.auxiliaryTypes(elementTypes);
@@ -5753,7 +5790,8 @@
                 if (!endOfOptions && tracer.isDebug()) {tracer.debug("Parser was configured with stopAtPositional=true, treating remaining arguments as positional parameters.%n");}
                 endOfOptions = true;
             }
-            int consumed = 0;
+            int argsConsumed = 0;
+            int interactiveConsumed = 0;
             int originalNowProcessingSize = parseResult.nowProcessing.size();
             for (PositionalParamSpec positionalParam : commandSpec.positionalParameters()) {
                 Range indexRange = positionalParam.index();
@@ -5765,19 +5803,22 @@
                 if (tracer.isDebug()) {tracer.debug("Position %d is in index range %s. Trying to assign args to %s, arity=%s%n", position, indexRange, positionalParam, arity);}
                 if (!assertNoMissingParameters(positionalParam, arity, argsCopy)) { break; } // #389 collectErrors parsing
                 int originalSize = argsCopy.size();
-                applyOption(positionalParam, LookBehind.SEPARATE, arity, argsCopy, initialized, "args[" + indexRange + "] at position " + position);
+                int actuallyConsumed = applyOption(positionalParam, LookBehind.SEPARATE, arity, argsCopy, initialized, "args[" + indexRange + "] at position " + position);
                 int count = originalSize - argsCopy.size();
-                if (count > 0) { required.remove(positionalParam); }
-                consumed = Math.max(consumed, count);
+                if (count > 0 || actuallyConsumed > 0) {
+                    required.remove(positionalParam);
+                    if (positionalParam.interactive()) { interactiveConsumed++; }
+                }
+                argsConsumed = Math.max(argsConsumed, count);
                 while (parseResult.nowProcessing.size() > originalNowProcessingSize + count) {
                     parseResult.nowProcessing.remove(parseResult.nowProcessing.size() - 1);
                 }
             }
             // remove processed args from the stack
-            for (int i = 0; i < consumed; i++) { args.pop(); }
-            position += consumed;
-            if (tracer.isDebug()) {tracer.debug("Consumed %d arguments, moving position to index %d.%n", consumed, position);}
-            if (consumed == 0 && !args.isEmpty()) {
+            for (int i = 0; i < argsConsumed; i++) { args.pop(); }
+            position += argsConsumed + interactiveConsumed;
+            if (tracer.isDebug()) {tracer.debug("Consumed %d arguments and %d interactive values, moving position to index %d.%n", argsConsumed, interactiveConsumed, position);}
+            if (argsConsumed == 0 && interactiveConsumed == 0 && !args.isEmpty()) {
                 handleUnmatchedArgument(args);
             }
         }
@@ -5887,6 +5928,15 @@
                 if (!assertNoMissingParameters(argSpec, arity, args)) { return 0; } // #389 collectErrors parsing
             }
 
+            if (argSpec.interactive()) {
+                String name = argSpec.isOption() ? ((OptionSpec) argSpec).longestName() : "position " + position;
+                String prompt = String.format("Enter value for %s (%s): ", name, str(argSpec.renderedDescription(), 0));
+                if (tracer.isDebug()) {tracer.debug("Reading value for %s from console...%n", name);}
+                char[] value = readPassword(prompt, false);
+                if (tracer.isDebug()) {tracer.debug("User entered '%s' for %s.%n", value, name);}
+                workingStack.push(new String(value));
+            }
+
             int result;
             if (argSpec.type().isArray()) {
                 result = applyValuesToArrayField(argSpec, lookBehind, arity, workingStack, initialized, argDescription);
@@ -6373,6 +6423,7 @@
         }
 
         private boolean assertNoMissingParameters(ArgSpec argSpec, Range arity, Stack<String> args) {
+            if (argSpec.interactive()) { return true; }
             int available = args.size();
             if (available > 0 && commandSpec.parser().splitFirst() && argSpec.splitRegex().length() > 0) {
                 available += argSpec.splitValue(args.peek(), commandSpec.parser(), arity, 0).length - 1;
@@ -6424,6 +6475,30 @@
                         ? value.substring(1, value.length() - 1)
                         : value;
         }
+
+        char[] readPassword(String prompt, boolean echoInput) {
+            try {
+                Object console = System.class.getDeclaredMethod("console").invoke(null);
+                Method method;
+                if (echoInput) {
+                    method = console.getClass().getDeclaredMethod("readLine", String.class, Object[].class);
+                    String line = (String) method.invoke(console, prompt, new Object[0]);
+                    return line.toCharArray();
+                } else {
+                    method = console.getClass().getDeclaredMethod("readPassword", String.class, Object[].class);
+                    return (char[]) method.invoke(console, prompt, new Object[0]);
+                }
+            } catch (Exception e) {
+                System.out.print(prompt);
+                InputStreamReader isr = new InputStreamReader(System.in);
+                BufferedReader in = new BufferedReader(isr);
+                try {
+                    return in.readLine().toCharArray();
+                } catch (IOException ex2) {
+                    throw new IllegalStateException(ex2);
+                }
+            }
+        }
     }
     private static class PositionalParametersSorter implements Comparator<ArgSpec> {
         private static final Range OPTION_INDEX = new Range(0, 0, false, true, "0");
```

tst

```
Index: src/test/java/picocli/CommandLineTest.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/test/java/picocli/CommandLineTest.java	(revision )
+++ src/test/java/picocli/CommandLineTest.java	(revision )
@@ -15,6 +15,7 @@
  */
 package picocli;
 
+import java.io.ByteArrayInputStream;
 import java.io.ByteArrayOutputStream;
 import java.io.File;
 import java.io.FileInputStream;
@@ -29,6 +30,7 @@
 import java.net.Socket;
 import java.net.URI;
 import java.net.URL;
+import java.security.MessageDigest;
 import java.text.SimpleDateFormat;
 import java.util.ArrayList;
 import java.util.Arrays;
@@ -46,11 +48,14 @@
 import java.util.TreeMap;
 import java.util.TreeSet;
 import java.util.concurrent.ArrayBlockingQueue;
+import java.util.concurrent.Callable;
 import java.util.concurrent.TimeUnit;
 
 import org.junit.*;
 import org.junit.contrib.java.lang.system.ProvideSystemProperty;
 
+import javax.xml.bind.DatatypeConverter;
+
 import static org.junit.Assert.*;
 import static picocli.CommandLine.*;
 import static picocli.HelpTestUtil.setTraceLevel;
@@ -1086,19 +1091,19 @@
                         "[picocli DEBUG] Processing next arg as a positional parameter at index=0. Remainder=[-r, -v, p1, p2]%n" +
                         "[picocli DEBUG] Position 0 is in index range 0..*. Trying to assign args to field java.io.File[] %1$s$CompactFields.inputFiles, arity=0..1%n" +
                         "[picocli INFO] Adding [-r] to field java.io.File[] picocli.CommandLineTest$CompactFields.inputFiles for args[0..*] at position 0%n" +
-                        "[picocli DEBUG] Consumed 1 arguments, moving position to index 1.%n" +
+                        "[picocli DEBUG] Consumed 1 arguments and 0 interactive values, moving position to index 1.%n" +
                         "[picocli DEBUG] Processing next arg as a positional parameter at index=1. Remainder=[-v, p1, p2]%n" +
                         "[picocli DEBUG] Position 1 is in index range 0..*. Trying to assign args to field java.io.File[] %1$s$CompactFields.inputFiles, arity=0..1%n" +
                         "[picocli INFO] Adding [-v] to field java.io.File[] picocli.CommandLineTest$CompactFields.inputFiles for args[0..*] at position 1%n" +
-                        "[picocli DEBUG] Consumed 1 arguments, moving position to index 2.%n" +
+                        "[picocli DEBUG] Consumed 1 arguments and 0 interactive values, moving position to index 2.%n" +
                         "[picocli DEBUG] Processing next arg as a positional parameter at index=2. Remainder=[p1, p2]%n" +
                         "[picocli DEBUG] Position 2 is in index range 0..*. Trying to assign args to field java.io.File[] %1$s$CompactFields.inputFiles, arity=0..1%n" +
                         "[picocli INFO] Adding [p1] to field java.io.File[] picocli.CommandLineTest$CompactFields.inputFiles for args[0..*] at position 2%n" +
-                        "[picocli DEBUG] Consumed 1 arguments, moving position to index 3.%n" +
+                        "[picocli DEBUG] Consumed 1 arguments and 0 interactive values, moving position to index 3.%n" +
                         "[picocli DEBUG] Processing next arg as a positional parameter at index=3. Remainder=[p2]%n" +
                         "[picocli DEBUG] Position 3 is in index range 0..*. Trying to assign args to field java.io.File[] %1$s$CompactFields.inputFiles, arity=0..1%n" +
                         "[picocli INFO] Adding [p2] to field java.io.File[] picocli.CommandLineTest$CompactFields.inputFiles for args[0..*] at position 3%n" +
-                        "[picocli DEBUG] Consumed 1 arguments, moving position to index 4.%n",
+                        "[picocli DEBUG] Consumed 1 arguments and 0 interactive values, moving position to index 4.%n",
                 CommandLineTest.class.getName(), new File("/home/rpopma/picocli"));
         String actual = new String(baos.toByteArray(), "UTF8");
         //System.out.println(actual);
@@ -2083,15 +2088,15 @@
                         "[picocli DEBUG] Processing next arg as a positional parameter at index=0. Remainder=[src1.java, src2.java, src3.java]%n" +
                         "[picocli DEBUG] Position 0 is in index range 0..*. Trying to assign args to field java.util.List<java.io.File> %1$s$GitCommit.files, arity=0..1%n" +
                         "[picocli INFO] Adding [src1.java] to field java.util.List<java.io.File> picocli.Demo$GitCommit.files for args[0..*] at position 0%n" +
-                        "[picocli DEBUG] Consumed 1 arguments, moving position to index 1.%n" +
+                        "[picocli DEBUG] Consumed 1 arguments and 0 interactive values, moving position to index 1.%n" +
                         "[picocli DEBUG] Processing next arg as a positional parameter at index=1. Remainder=[src2.java, src3.java]%n" +
                         "[picocli DEBUG] Position 1 is in index range 0..*. Trying to assign args to field java.util.List<java.io.File> %1$s$GitCommit.files, arity=0..1%n" +
                         "[picocli INFO] Adding [src2.java] to field java.util.List<java.io.File> picocli.Demo$GitCommit.files for args[0..*] at position 1%n" +
-                        "[picocli DEBUG] Consumed 1 arguments, moving position to index 2.%n" +
+                        "[picocli DEBUG] Consumed 1 arguments and 0 interactive values, moving position to index 2.%n" +
                         "[picocli DEBUG] Processing next arg as a positional parameter at index=2. Remainder=[src3.java]%n" +
                         "[picocli DEBUG] Position 2 is in index range 0..*. Trying to assign args to field java.util.List<java.io.File> %1$s$GitCommit.files, arity=0..1%n" +
                         "[picocli INFO] Adding [src3.java] to field java.util.List<java.io.File> picocli.Demo$GitCommit.files for args[0..*] at position 2%n" +
-                        "[picocli DEBUG] Consumed 1 arguments, moving position to index 3.%n",
+                        "[picocli DEBUG] Consumed 1 arguments and 0 interactive values, moving position to index 3.%n",
                 Demo.class.getName(), new File("/home/rpopma/picocli"));
         String actual = new String(baos.toByteArray(), "UTF8");
         //System.out.println(actual);
@@ -4319,4 +4324,164 @@
         assertTrue(actual, actual.contains("Usage:"));
         assertFalse(actual, actual.contains("Possible solutions:"));
     }
+
+    @Test
+    public void testInteractiveOptionReadsFromStdIn() {
+        class App {
+            @Option(names = "-x", description = {"Pwd", "line2"}, interactive = true) int x;
+            @Option(names = "-z") int z;
+        }
+
+        PrintStream out = System.out;
+        InputStream in = System.in;
+        try {
+            ByteArrayOutputStream baos = new ByteArrayOutputStream();
+            System.setOut(new PrintStream(baos));
+            System.setIn(new ByteArrayInputStream("123".getBytes()));
+
+            App app = new App();
+            CommandLine cmd = new CommandLine(app);
+            cmd.parse("-x");
+
+            assertEquals("Enter value for -x (Pwd): ", baos.toString());
+            assertEquals(123, app.x);
+            assertEquals(0, app.z);
+
+            cmd.parse("-z", "678");
+
+            assertEquals(0, app.x);
+            assertEquals(678, app.z);
+        } finally {
+            System.setOut(out);
+            System.setIn(in);
+        }
+    }
+
+    @Test
+    public void testInteractiveOptionReadsFromStdInMultiLinePrompt() {
+        class App {
+            @Option(names = "-x", description = {"Pwd%nline2", "ignored"}, interactive = true) int x;
+            @Option(names = "-z") int z;
+        }
+
+        PrintStream out = System.out;
+        InputStream in = System.in;
+        try {
+            ByteArrayOutputStream baos = new ByteArrayOutputStream();
+            System.setOut(new PrintStream(baos));
+            System.setIn(new ByteArrayInputStream("123".getBytes()));
+
+            App app = new App();
+            CommandLine cmd = new CommandLine(app);
+            cmd.parse("-x", "-z", "987");
+
+            String expectedPrompt = String.format("Enter value for -x (Pwd%nline2): ");
+            assertEquals(expectedPrompt, baos.toString());
+            assertEquals(123, app.x);
+            assertEquals(987, app.z);
+        } finally {
+            System.setOut(out);
+            System.setIn(in);
+        }
+    }
+
+    @Test
+    public void testInteractivePositionalReadsFromStdIn() {
+        class App {
+            @Parameters(index = "0", description = {"Pwd%nline2", "ignored"}, interactive = true) int x;
+            @Parameters(index = "1") int z;
+        }
+
+        PrintStream out = System.out;
+        InputStream in = System.in;
+        try {
+            ByteArrayOutputStream baos = new ByteArrayOutputStream();
+            System.setOut(new PrintStream(baos));
+            System.setIn(new ByteArrayInputStream("123".getBytes()));
+
+            App app = new App();
+            CommandLine cmd = new CommandLine(app);
+            cmd.parse("987");
+
+            String expectedPrompt = String.format("Enter value for position 0 (Pwd%nline2): ");
+            assertEquals(expectedPrompt, baos.toString());
+            assertEquals(123, app.x);
+            assertEquals(987, app.z);
+        } finally {
+            System.setOut(out);
+            System.setIn(in);
+        }
+    }
+
+    @Test
+    public void testInteractivePositional2ReadsFromStdIn() {
+        class App {
+            @Parameters(index = "0") int a;
+            @Parameters(index = "1", description = {"Pwd%nline2", "ignored"}, interactive = true) int x;
+            @Parameters(index = "2") int z;
+        }
+
+        PrintStream out = System.out;
+        InputStream in = System.in;
+        try {
+            ByteArrayOutputStream baos = new ByteArrayOutputStream();
+            System.setOut(new PrintStream(baos));
+            System.setIn(new ByteArrayInputStream("123".getBytes()));
+
+            App app = new App();
+            CommandLine cmd = new CommandLine(app);
+            cmd.parse("333", "987");
+
+            String expectedPrompt = String.format("Enter value for position 1 (Pwd%nline2): ");
+            assertEquals(expectedPrompt, baos.toString());
+            assertEquals(333, app.a);
+            assertEquals(123, app.x);
+            assertEquals(987, app.z);
+        } finally {
+            System.setOut(out);
+            System.setIn(in);
+        }
+    }
+
+    @Test
+    public void testLoginExample() {
+        class Login implements Callable<Object> {
+            @Option(names = {"-u", "--user"}, description = "User name")
+            String user;
+
+            @Option(names = {"-p", "--password"}, description = "Password or passphrase", interactive = true)
+            String password;
+
+            public Object call() throws Exception {
+                MessageDigest md = MessageDigest.getInstance("SHA-256");
+                md.update(password.getBytes());
+                System.out.printf("Hi %s, your password is hashed to %s.%n", user, base64(md.digest()));
+                return null;
+            }
+
+            private String base64(byte[] arr) {
+                return DatatypeConverter.printBase64Binary(arr);
+            }
+        }
+
+        PrintStream out = System.out;
+        InputStream in = System.in;
+        try {
+            ByteArrayOutputStream baos = new ByteArrayOutputStream();
+            System.setOut(new PrintStream(baos));
+            System.setIn(new ByteArrayInputStream("password123".getBytes()));
+
+            Login login = new Login();
+            CommandLine.call(login, "-u", "user123", "-p");
+
+            String expectedPrompt = String.format("Enter value for --password (Password or passphrase): " +
+                    "Hi user123, your password is hashed to 75K3eLr+dx6JJFuJ7LwIpEpOFmwGZZkRiB84PURz6U8=.%n");
+            assertEquals(expectedPrompt, baos.toString());
+            assertEquals("user123", login.user);
+            assertEquals("password123", login.password);
+        } finally {
+            System.setOut(out);
+            System.setIn(in);
+        }
+    }
 }
```

tst2

```
Index: src/test/java/picocli/CommandLineModelTest.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/test/java/picocli/CommandLineModelTest.java	(revision )
+++ src/test/java/picocli/CommandLineModelTest.java	(revision )
@@ -1690,4 +1690,98 @@
             assertEquals("@picocli.CommandLine.Spec annotation is only supported on fields of type picocli.CommandLine$Model$CommandSpec", ex.getMessage());
         }
     }
+
+    @Test
+    public void testOptionInteractiveFalseByDefault() {
+        assertFalse(OptionSpec.builder("-x").interactive());
+        assertFalse(OptionSpec.builder("-x").build().interactive());
+    }
+
+    @Test
+    public void testOptionInteractiveIfSet() {
+        assertTrue(OptionSpec.builder("-x").interactive(true).interactive());
+        assertTrue(OptionSpec.builder("-x").arity("1").interactive(true).build().interactive());
+    }
+
+    @Test
+    public void testPositionalInteractiveFalseByDefault() {
+        assertFalse(PositionalParamSpec.builder().interactive());
+        assertFalse(PositionalParamSpec.builder().build().interactive());
+    }
+
+    @Test
+    public void testPositionalInteractiveIfSet() {
+        assertTrue(PositionalParamSpec.builder().interactive(true).interactive());
+        assertTrue(PositionalParamSpec.builder().interactive(true).build().interactive());
+    }
+
+    @Test
+    public void testOptionInteractiveReadFromAnnotation() {
+        class App {
+            @Option(names = "-x", interactive = true) int x;
+            @Option(names = "-y", interactive = false) int y;
+            @Option(names = "-z") int z;
+        }
+
+        CommandLine cmd = new CommandLine(new App());
+        assertTrue(cmd.getCommandSpec().findOption("x").interactive());
+        assertFalse(cmd.getCommandSpec().findOption("y").interactive());
+        assertFalse(cmd.getCommandSpec().findOption("z").interactive());
+    }
+
+    @Test
+    public void testOptionInteractiveNotSupportedForMultiValue() {
+        OptionSpec.Builder[] options = new OptionSpec.Builder[]{
+                OptionSpec.builder("-x").arity("0").interactive(true),
+                OptionSpec.builder("-x").arity("0..1").interactive(true),
+                OptionSpec.builder("-x").arity("2").interactive(true),
+                OptionSpec.builder("-x").arity("3").interactive(true),
+                OptionSpec.builder("-x").arity("1..2").interactive(true),
+                OptionSpec.builder("-x").arity("1..*").interactive(true),
+                OptionSpec.builder("-x").arity("0..*").interactive(true),
+        };
+        for (OptionSpec.Builder opt : options) {
+            try {
+                opt.build();
+                fail("Expected exception");
+            } catch (InitializationException ex) {
+                assertEquals("Interactive options and positional parameters are only supported for arity=1, not for arity=" + opt.arity(), ex.getMessage());
+            }
+        }
+    }
+
+    @Test
+    public void testPositionalInteractiveNotSupportedForMultiValue() {
+        PositionalParamSpec.Builder[] options = new PositionalParamSpec.Builder[]{
+                PositionalParamSpec.builder().arity("0").interactive(true),
+                PositionalParamSpec.builder().arity("0..1").interactive(true),
+                PositionalParamSpec.builder().arity("2").interactive(true),
+                PositionalParamSpec.builder().arity("3").interactive(true),
+                PositionalParamSpec.builder().arity("1..2").interactive(true),
+                PositionalParamSpec.builder().arity("1..*").interactive(true),
+                PositionalParamSpec.builder().arity("0..*").interactive(true),
+        };
+        for (PositionalParamSpec.Builder opt : options) {
+            try {
+                opt.build();
+                fail("Expected exception");
+            } catch (InitializationException ex) {
+                assertEquals("Interactive options and positional parameters are only supported for arity=1, not for arity=" + opt.arity(), ex.getMessage());
+            }
+        }
+    }
+
+    @Test
+    public void testPositionalInteractiveReadFromAnnotation() {
+        class App {
+            @Parameters(index = "0", interactive = true) int x;
+            @Parameters(index = "1", interactive = false) int y;
+            @Parameters(index = "2") int z;
+        }
+
+        CommandLine cmd = new CommandLine(new App());
+        assertTrue(cmd.getCommandSpec().positionalParameters().get(0).interactive());
+        assertFalse(cmd.getCommandSpec().positionalParameters().get(1).interactive());
+        assertFalse(cmd.getCommandSpec().positionalParameters().get(2).interactive());
+    }
 }
```

relnotes
```
Index: RELEASE-NOTES.md
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- RELEASE-NOTES.md	(revision )
+++ RELEASE-NOTES.md	(revision )
@@ -5,7 +5,12 @@
 
 This release contains new features, bugfixes and enhancements.
 
-From this release, the comment character in @-files (argument files) and the end-of-options delimiter (`--` by default) are configurable.
+Password support: for options and positional parameters marked as `interactive`, the user is prompted to enter a value on the console.
+When running on Java 6 or higher, picocli will use the <a href="https://docs.oracle.com/javase/8/docs/api/java/io/Console.html#readPassword-java.lang.String-java.lang.Object...-"><code>Console.readPassword</code></a> API so that user input is not echoed to the console. 
+
+Client code can now perform simple validation in annotated setter methods by throwing a `ParameterException` on invalid input. 
+
+Also, from this release, the comment character in @-files (argument files) and the end-of-options delimiter (`--` by default) are configurable.
 
 
 This is the thirty-sixth public release.
@@ -19,6 +24,44 @@
 * [Potential breaking changes](#3.5.0-breaking-changes)
 
 ## <a name="3.5.0-new"></a> New and Noteworthy
+### <a name="3.5.0-passwords"></a><a name="3.5.0-interactive"></a> `Interactive` Options for Passwords or Passphrases
+This release introduces password support: for options and positional parameters marked as `interactive`, the user is prompted to enter a value on the console.
+When running on Java 6 or higher, picocli will use the <a href="https://docs.oracle.com/javase/8/docs/api/java/io/Console.html#readPassword-java.lang.String-java.lang.Object...-"><code>Console.readPassword</code></a> API so that user input is not echoed to the console. 
+
+Example usage:
+
+```java
+class Login implements Callable<Object> {
+    @Option(names = {"-u", "--user"}, description = "User name")
+    String user;
+
+    @Option(names = {"-p", "--password"}, description = "Password or passphrase", interactive = true)
+    String password;
+
+    public Object call() throws Exception {
+        MessageDigest md = MessageDigest.getInstance("SHA-256");
+        md.update(password.getBytes());
+        System.out.printf("Hi %s, your password is hashed to %s.%n", user, base64(md.digest()));
+        return null;
+    }
+    
+    private String base64(byte[] arr) { /* ...*/ }
+}
+```
+When this command is invoked like this:
+```java
+CommandLine.call(new Login(), "-u", "user123", "-p");
+```
+Then the user will be prompted to enter a value:
+```
+Enter value for --password (Password or passphrase): 
+```
+When running on Java 6 or higher, the user input is not echoed to the console.
+After the user enters a value and presses enter, the `call()` method is invoked, which prints the following:
+```bash
+Hi user123, your password is hashed to 75K3eLr+dx6JJFuJ7LwIpEpOFmwGZZkRiB84PURz6U8=.
+```
+
 ### <a name="3.5.0-validation"></a> Simple Validation in Setter Methods
 Methods annotated with `@Option` and `@Parameters` can do simple input validation by throwing a `ParameterException` when invalid values are specified on the command line.
 
```
User guid
```
Index: docs/index.adoc
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- docs/index.adoc	(revision )
+++ docs/index.adoc	(revision )
@@ -146,6 +146,49 @@
 assert  Arrays.equals(tar.files, new File[] {new File("file1.txt"), new File("file2.txt")});
 ----
 
+=== Interactive (Password) Options
+Picocli 3.5 introduced password support: for options and positional parameters marked as `interactive`, the user is prompted to enter a value on the console.
+When running on Java 6 or higher, picocli will use the https://docs.oracle.com/javase/8/docs/api/java/io/Console.html#readPassword-java.lang.String-java.lang.Object...-[`Console.readPassword`] API so that user input is not echoed to the console.
+
+Example usage:
+
+[source,java]
+----
+class Login implements Callable<Object> {
+    @Option(names = {"-u", "--user"}, description = "User name")
+    String user;
+
+    @Option(names = {"-p", "--password"}, description = "Password or passphrase", interactive = true)
+    String password;
+
+    public Object call() throws Exception {
+        MessageDigest md = MessageDigest.getInstance("SHA-256");
+        md.update(password.getBytes());
+        System.out.printf("Hi %s, your password is hashed to %s.%n", user, base64(md.digest()));
+        return null;
+    }
+
+    private String base64(byte[] arr) { /* ...*/ }
+}
+----
+When this command is invoked like this:
+[source,java]
+----
+CommandLine.call(new Login(), "-u", "user123", "-p");
+----
+Then the user will be prompted to enter a value:
+
+[source]
+----
+Enter value for --password (Password or passphrase):
+----
+When running on Java 6 or higher, the user input is not echoed to the console.
+After the user enters a value and presses enter, the `call()` method is invoked, which prints the following:
+[source]
+----
+Hi user123, your password is hashed to 75K3eLr+dx6JJFuJ7LwIpEpOFmwGZZkRiB84PURz6U8=.
+----
+
 === Short Options
 Picocli supports http://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap12.html#tag_12_02[POSIX clustered short options]:
 one or more single-character options without option-arguments, followed by at most one option with an option-argument, can be grouped behind one '-' delimiter.
```

Quick Guide
```
Index: docs/quick-guide.adoc
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- docs/quick-guide.adoc	(revision )
+++ docs/quick-guide.adoc	(revision )
@@ -119,6 +119,13 @@
 tar -cfresult.tar f1.txt f2.txt
 ----
 
+=== Interactive (Password) Options
+For options and positional parameters marked as `interactive`, the user is prompted to enter a value on the console.
+When running on Java 6 or higher, picocli will use the https://docs.oracle.com/javase/8/docs/api/java/io/Console.html#readPassword-java.lang.String-java.lang.Object...-[`Console.readPassword`] API so that user input is not echoed to the console.
+
+The user manual has an link:http://picocli.info/#_interactive_password_options[example].
+
+
 === Positional Parameters
 Any command line arguments that are not subcommands, options or option parameters are interpreted as positional parameters.
 
```

