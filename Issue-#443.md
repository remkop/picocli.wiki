Note to self:

```
Index: src/main/java/picocli/CommandLine.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/main/java/picocli/CommandLine.java	(revision )
+++ src/main/java/picocli/CommandLine.java	(revision )
@@ -241,7 +241,9 @@
      */
     public CommandLine addSubcommand(String name, Object command, String... aliases) {
         CommandLine subcommandLine = toCommandLine(command, factory);
-        subcommandLine.getCommandSpec().aliases(aliases);
+        List<String> update = new ArrayList<String>(Arrays.asList(subcommandLine.getCommandSpec().aliases()));
+        update.addAll(Arrays.asList(aliases));
+        subcommandLine.getCommandSpec().aliases(update.toArray(new String[0]));
         getCommandSpec().addSubcommand(name, subcommandLine);
         CommandLine.Model.CommandReflection.initParentCommand(subcommandLine.getCommandSpec().userObject(), getCommandSpec().userObject());
         return this;
```
test
```
Index: src/test/java/picocli/CommandLineTest.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/test/java/picocli/CommandLineTest.java	(revision )
+++ src/test/java/picocli/CommandLineTest.java	(revision )
@@ -2256,6 +2256,33 @@
         assertSame(subMap.get("sub21"), subMap.get("sub21alias2"));
     }
 
+    @Command(name = "cb")
+    static class Issue443TopLevelCommand implements Runnable  {
+        boolean topWasExecuted;
+        public void run() {
+            topWasExecuted = true;
+        }
+    }
+
+    @Command(name = "task", aliases = {"t"})
+    static class SubCommandWithAlias implements Runnable {
+        boolean subWasExecuted;
+        public void run() {
+            subWasExecuted = true;
+        }
+    }
+
+    @Test
+    public void testIssue443SubcommandWithAliasAnnotation() {
+        Issue443TopLevelCommand top = new Issue443TopLevelCommand();
+        SubCommandWithAlias sub = new SubCommandWithAlias();
+        CommandLine cmd = new CommandLine(top).addSubcommand("task", sub);
+        String[] args = {"t"};
+        List<Object> result = cmd.parseWithHandler(new RunAll(), args);
+        assertTrue("top was executed", top.topWasExecuted);
+        assertTrue("sub was executed", sub.subWasExecuted);
+    }
+
     public static <T> Set<T> setOf(T... elements) {
         Set<T> result = new HashSet<T>();
         for (T t : elements) { result.add(t); }
```