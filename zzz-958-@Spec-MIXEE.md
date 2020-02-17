```
Index: src/main/java/picocli/CommandLine.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/main/java/picocli/CommandLine.java	(date 1581911945736)
+++ src/main/java/picocli/CommandLine.java	(date 1581911945736)
@@ -4012,7 +4012,11 @@
      */
     @Retention(RetentionPolicy.RUNTIME)
     @Target({ElementType.FIELD, ElementType.METHOD})
-    public @interface Spec { }
+    public @interface Spec {
+        enum Target { SELF, MIXEE}
+
+        Target value() default Target.SELF;
+    }
 
     /**
      * <p>Annotate your class with {@code @Command} when you want more control over the format of the generated help
@@ -9987,7 +9991,13 @@
                         throw new InitializationException("@Mixins are not supported on @ArgGroups");
                         // TODO groupBuilder.addMixin(member.getMixinName(), buildMixinForMember(member, factory));
                     } else {
-                        commandSpec.addMixin(member.getMixinName(), buildMixinForMember(member, factory), member);
+                        CommandSpec mixin = buildMixinForMember(member, factory);
+                        commandSpec.addMixin(member.getMixinName(), mixin, member);
+                        for (IAnnotatedElement specElement : mixin.specElements) {
+                            if (specElement.getAnnotation(Spec.class).value() == Spec.Target.MIXEE) {
+                                try { specElement.setter().set(commandSpec); } catch (Exception ex) { throw new InitializationException("Could not inject MIXEE spec", ex); }
+                            }
+                        }
                     }
                     result = true;
                 }
@@ -10021,7 +10031,9 @@
                 if (member.isSpec()) {
                     validateInjectSpec(member);
                     commandSpec.addSpecElement(member);
-                    try { member.setter().set(commandSpec); } catch (Exception ex) { throw new InitializationException("Could not inject spec", ex); }
+                    if (member.getAnnotation(Spec.class).value() == Spec.Target.SELF) {
+                        try { member.setter().set(commandSpec); } catch (Exception ex) { throw new InitializationException("Could not inject spec", ex); }
+                    }
                 }
                 if (member.isParentCommand()) {
                     commandSpec.addParentCommandElement(member);
```


test

```
static class VerbosityMixin {
    @Spec CommandSpec mySpec;
    @Spec(Spec.Target.MIXEE) CommandSpec commandSpec;

    @Option(names = "-v") boolean verbose;
}

@Test
public void testMixinSpecTarget() {
    class MyApp {
        @Mixin VerbosityMixin verbosityMixin;
    }

    MyApp myApp = new MyApp();
    new CommandLine(myApp).parseArgs("-v");
    assertNotNull(myApp.verbosityMixin.mySpec);
    assertNotNull(myApp.verbosityMixin.commandSpec);

    assertNotSame(myApp.verbosityMixin.commandSpec, myApp.verbosityMixin.mySpec);
    assertTrue(myApp.verbosityMixin.mySpec.userObject() instanceof VerbosityMixin);

    assertSame(myApp, myApp.verbosityMixin.commandSpec.userObject());
}

```

```java
package picocli.examples.logging;

import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;
import picocli.CommandLine.Command;
import picocli.CommandLine.Mixin;

@Command(name = "sub", subcommands = LoggingSubSub.class)
public class LoggingSub implements Runnable {
    private static Logger logger = LogManager.getLogger();

    @Mixin Verbosity verbosity;

    @Override
    public void run() {
        String synopsis = verbosity.spec.commandLine().getHelp().synopsis(0).trim();

        logger.trace("Hi (tracing)   from {}", synopsis);
        logger.debug("Hi (debugging) from {}", synopsis);
        logger.info("Hi (info)      from {}", synopsis);
        logger.warn("Hi (warning)   from {}", synopsis);
    }

    @Command
    void commandMethodSub(@Mixin Verbosity myVerbosity) {
        String synopsis = myVerbosity.spec.commandLine().getHelp().synopsis(0).trim();

        logger.trace("Hi (tracing)   from {}", synopsis);
        logger.debug("Hi (debugging) from {}", synopsis);
        logger.info("Hi (info)      from {}", synopsis);
        logger.warn("Hi (warning)   from {}", synopsis);
    }
}
```