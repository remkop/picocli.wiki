test

```java
    @Command(subcommandsRepeatable = true)
    static class MultivalueTop implements Runnable {

        @Command
        int sub1(@Option(names = "-x", arity = "*") List<String> x) {
            return x.size();
        }
        @Command
        int sub2(@Option(names = "-y", arity = "*") List<String> y) {
            return y.size();
        }
        public void run() { }
    }
    @Test
    public void testMultivalueOptions() {
        int exitCode = new CommandLine(new MultivalueTop()).execute("sub1 -x1 -x2 -x3 sub2 -y1 -y2 -y3 -y4".split(" "));
        assertEquals(4, exitCode);
    }
```

fix

```
Index: src/main/java/picocli/CommandLine.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/main/java/picocli/CommandLine.java	(date 1580345149369)
+++ src/main/java/picocli/CommandLine.java	(date 1580345149369)
@@ -12302,6 +12302,12 @@
             if (commandSpec.subcommands().containsKey(arg)) {
                 return true;
             }
+            // #454 repeatable subcommands
+            if (commandSpec.parent() != null && commandSpec.parent().subcommandsRepeatable()) {
+                if (commandSpec.parent().subcommands().containsKey(arg)) {
+                    return true;
+                }
+            }
             int separatorIndex = arg.indexOf(config().separator());
             if (separatorIndex > 0) { // -f=FILE or --file==FILE (attached to param via separator)
                 if (commandSpec.optionsMap().containsKey(arg.substring(0, separatorIndex))) {
```