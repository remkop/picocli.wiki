```
Index: picocli-examples/build.gradle
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
diff --git a/picocli-examples/build.gradle b/picocli-examples/build.gradle
--- a/picocli-examples/build.gradle	
+++ b/picocli-examples/build.gradle	(date 1744595899764)
@@ -47,6 +47,9 @@
     // see https://stackoverflow.com/questions/18173908/error-compiling-a-groovy-project-using-grab-annotation
     groovyClasspath += configurations.ivy
 }
+tasks.withType(org.jetbrains.kotlin.gradle.tasks.KotlinJvmCompile.class).configureEach {
+    jvmTargetValidationMode = org.jetbrains.kotlin.gradle.dsl.jvm.JvmTargetValidationMode.WARNING
+}
 
 def generatedResources = "$buildDir/generated-resources/main"
 sourceSets {



------------------------


Index: build.gradle
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
diff --git a/build.gradle b/build.gradle
--- a/build.gradle	
+++ b/build.gradle	(date 1744592020280)
@@ -1,8 +1,8 @@
 import aQute.bnd.gradle.Bundle
 
-group 'info.picocli'
-description 'Java command line parser with both an annotations API and a programmatic API. Usage help with ANSI styles and colors. Autocomplete. Nested subcommands. Easily included as source to avoid adding a dependency.'
-version "$projectVersion"
+group          = 'info.picocli'
+description    = 'Java command line parser with both an annotations API and a programmatic API. Usage help with ANSI styles and colors. Autocomplete. Nested subcommands. Easily included as source to avoid adding a dependency.'
+version        = "$projectVersion"
 ext.moduleName = 'info.picocli'
 
 buildscript {
@@ -93,7 +93,7 @@
     compileTestJava.options.encoding = "UTF-8"
 
     repositories {
-        maven { url 'https://repo.spring.io/libs-snapshot' }
+        maven { url = 'https://repo.spring.io/libs-snapshot' }
         mavenCentral()
     }
 


-----------------------------

Index: picocli-tests-java9plus/src/test/java/picocli/AutoCompleteSystemExitTest.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
diff --git a/picocli-tests-java9plus/src/test/java/picocli/AutoCompleteSystemExitTest.java b/picocli-tests-java9plus/src/test/java/picocli/AutoCompleteSystemExitTest.java
--- a/picocli-tests-java9plus/src/test/java/picocli/AutoCompleteSystemExitTest.java	
+++ b/picocli-tests-java9plus/src/test/java/picocli/AutoCompleteSystemExitTest.java	(date 1744598036814)
@@ -521,7 +521,7 @@
     }
 
     @Test
-    @DisabledForJreRange(min = JRE.JAVA_18, max = JRE.JAVA_21, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
+    @DisabledForJreRange(min = JRE.JAVA_18, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
     public void testAutoCompleteAppHelp() throws Exception {
         String[][] argsList = new String[][] {
             {"-h"},
@@ -559,7 +559,7 @@
     }
 
     @Test
-    @DisabledForJreRange(min = JRE.JAVA_18, max = JRE.JAVA_21, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
+    @DisabledForJreRange(min = JRE.JAVA_18, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
     public void testAutoCompleteRequiresCommandLineFQCN() throws Exception {
         int statusCode = catchSystemExit(() -> {
             restoreSystemProperties(() -> {
@@ -584,7 +584,7 @@
     }
 
     @Test
-    @DisabledForJreRange(min = JRE.JAVA_18, max = JRE.JAVA_21, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
+    @DisabledForJreRange(min = JRE.JAVA_18, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
     public void testAutoCompleteAppCannotInstantiate() throws Exception {
         @CommandLine.Command(name = "test")
         class TestApp {
@@ -619,7 +619,7 @@
     }
 
     @Test
-    @DisabledForJreRange(min = JRE.JAVA_18, max = JRE.JAVA_21, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
+    @DisabledForJreRange(min = JRE.JAVA_18, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
     public void testAutoCompleteAppCompletionScriptFileWillNotOverwrite() throws Exception {
         File dir = new File(System.getProperty("java.io.tmpdir"));
         final File completionScript = new File(dir, "App_completion");
@@ -668,7 +668,7 @@
     }
 
     @Test
-    @DisabledForJreRange(min = JRE.JAVA_18, max = JRE.JAVA_21, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
+    @DisabledForJreRange(min = JRE.JAVA_18, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
     public void testAutoCompleteAppCommandScriptFileWillNotOverwrite() throws Exception {
         File dir = new File(System.getProperty("java.io.tmpdir"));
         final File commandScript = new File(dir, "picocli.AutoComplete");
@@ -721,7 +721,7 @@
     }
 
     @Test
-    @DisabledForJreRange(min = JRE.JAVA_18, max = JRE.JAVA_21, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
+    @DisabledForJreRange(min = JRE.JAVA_18, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
     public void testAutoCompleteAppCommandScriptFileWillOverwriteIfRequested() throws Exception {
         File dir = new File(System.getProperty("java.io.tmpdir"));
         final File commandScript = new File(dir, "picocli.AutoComplete");
@@ -751,7 +751,7 @@
     }
 
     @Test
-    @DisabledForJreRange(min = JRE.JAVA_18, max = JRE.JAVA_21, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
+    @DisabledForJreRange(min = JRE.JAVA_18, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
     public void testAutoCompleteAppBothScriptFilesForceOverwrite() throws Exception {
         File dir = new File(System.getProperty("java.io.tmpdir"));
         final File commandScript = new File(dir, "picocli.AutoComplete");
@@ -837,7 +837,7 @@
     }
 
     @Test
-    @DisabledForJreRange(min = JRE.JAVA_18, max = JRE.JAVA_21, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
+    @DisabledForJreRange(min = JRE.JAVA_18, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
     public void testAutoCompleteAppGeneratesScriptNameBasedOnCommandName() throws Exception {
 
         final String commandName = "bestCommandEver";
@@ -893,7 +893,7 @@
     }
 
     @Test
-    @DisabledForJreRange(min = JRE.JAVA_18, max = JRE.JAVA_21, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
+    @DisabledForJreRange(min = JRE.JAVA_18, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
     public void testAutoCompleteAppUsesCustomFactory() throws Exception {
 
         final String commandName = "nondefault";
@@ -925,7 +925,7 @@
     private static class PrivateCommandClass { }
     //Support generating autocompletion scripts for non-public @Command classes #306
     @Test
-    @DisabledForJreRange(min = JRE.JAVA_18, max = JRE.JAVA_21, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
+    @DisabledForJreRange(min = JRE.JAVA_18, disabledReason = "UnsupportedOperationException in SystemLambda.withSecurityManager")
     public void test306_SupportGeneratingAutocompletionScriptForNonPublicCommandClasses() throws Exception {
         File dir = new File(System.getProperty("java.io.tmpdir"));
         final File completionScript = new File(dir, "App_completion");


---------------------------------



