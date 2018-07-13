```
Index: src/main/java/picocli/CommandLine.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/main/java/picocli/CommandLine.java	(revision )
+++ src/main/java/picocli/CommandLine.java	(revision )
@@ -6243,7 +6243,7 @@
                     }
                     Range indexRange = ((PositionalParamSpec) argSpec).index();
                     String sep = "";
-                    String names = "";
+                    String names = ": ";
                     int count = 0;
                     List<PositionalParamSpec> positionalParameters = commandSpec.positionalParameters();
                     for (int i = indexRange.min; i < positionalParameters.size(); i++) {
@@ -6255,10 +6255,8 @@
                     }
                     String msg = "Missing required parameter";
                     Range paramArity = argSpec.arity();
-                    if (paramArity.isVariable) {
-                        msg += "s at positions " + indexRange + ": ";
-                    } else {
-                        msg += (count > 1 ? "s: " : ": ");
+                    if (count > 1 || arity.min - available > 1) {
+                        msg += "s";
                     }
                     maybeThrow(new MissingParameterException(CommandLine.this, argSpec, msg + names));
                 } else if (args.isEmpty()) {
```
test
```
Index: src/test/java/picocli/CommandLineArityTest.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/test/java/picocli/CommandLineArityTest.java	(revision )
+++ src/test/java/picocli/CommandLineArityTest.java	(revision )
@@ -798,7 +798,22 @@
             params = CommandLine.populateCommand(new ArrayParamsArity1_n());
             fail("Should not accept input with missing parameter");
         } catch (MissingParameterException ex) {
-            assertEquals("Missing required parameters at positions 0..*: <params>", ex.getMessage());
+            assertEquals("Missing required parameter: <params>", ex.getMessage());
+        }
+    }
+
+    @Test
+    public void testMissingPositionalParameters() {
+        class App {
+            @Parameters(index = "0", paramLabel = "PARAM1") String p1;
+            @Parameters(index = "1", paramLabel = "PARAM2") String p2;
+            @Parameters(index = "2", paramLabel = "PARAM3") String p3;
+        }
+        try {
+            CommandLine.populateCommand(new App(), "a");
+            fail("Should not accept input with missing parameter");
+        } catch (MissingParameterException ex) {
+            assertEquals("Missing required parameters: PARAM2, PARAM3", ex.getMessage());
         }
     }
 
@@ -914,7 +929,7 @@
             CommandLine.populateCommand(new Arg(), "-o", "v1", "-o", "v2");
             fail("Expected MissingParameterException");
         } catch (MissingParameterException ex) {
-            assertEquals("Missing required parameters at positions 0..*: <parameters>", ex.getMessage());
+            assertEquals("Missing required parameter: <parameters>", ex.getMessage());
         }
     }
 
```