```
/*
   Copyright 2017 Remko Popma

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
 */
package picocli;

import org.junit.Ignore;
import org.junit.Rule;
import org.junit.Test;
import org.junit.contrib.java.lang.system.ProvideSystemProperty;
import org.junit.contrib.java.lang.system.SystemErrRule;
import org.junit.contrib.java.lang.system.SystemOutRule;
import picocli.CommandLine.ExitCode;
import picocli.CommandLine.IExecutionExceptionHandler;
import picocli.CommandLine.IExitCodeExceptionMapper;
import picocli.CommandLine.IParameterExceptionHandler;
import picocli.CommandLine.Model.CommandSpec;

import java.io.*;
import java.util.Arrays;
import java.util.List;
import java.util.concurrent.Callable;

import static java.lang.String.format;
import static org.junit.Assert.*;
import static picocli.CommandLine.Command;
import static picocli.CommandLine.DefaultExceptionHandler;
import static picocli.CommandLine.ExecutionException;
import static picocli.CommandLine.Help;
import static picocli.CommandLine.IExecutionStrategy;
import static picocli.CommandLine.InitializationException;
import static picocli.CommandLine.Option;
import static picocli.CommandLine.ParameterException;
import static picocli.CommandLine.Parameters;
import static picocli.CommandLine.ParseResult;
import static picocli.CommandLine.RunAll;
import static picocli.CommandLine.RunFirst;
import static picocli.CommandLine.RunLast;
import static picocli.CommandLine.Spec;

public class ExecuteTest {
    @Rule
    public final ProvideSystemProperty ansiOFF = new ProvideSystemProperty("picocli.ansi", "false");

    @Rule
    public final SystemErrRule systemErrRule = new SystemErrRule().enableLog().muteForSuccessfulTests();

    @Rule
    public final SystemOutRule systemOutRule = new SystemOutRule().enableLog().muteForSuccessfulTests();

    interface Factory { Object create(); }
    @Test
    public void testExecutionStrategyRunXxxFailsIfNotRunnableOrCallable() {
        @Command class App {
            @Parameters String[] params;
        }
        Factory factory = new Factory() {
            public Object create() {return new App();}
        };
        String[] args = { "abc" };
        verifyAllFail(factory, "Parsed command (picocli.ExecuteTest$",
                ") is not a Method, Runnable or Callable", args);
    }

    @Test
    public void testExecutionStrategyRunXxxCatchesAndRethrowsExceptionFromRunnable() {
        @Command class App implements Runnable {
            @Parameters String[] params;
            public void run() { throw new IllegalStateException("TEST EXCEPTION"); }
        }
        Factory factory = new Factory() {
            public Object create() {return new App();}
        };
        verifyAllFail(factory, "TEST EXCEPTION", "", new String[0]);
    }

    @Test
    public void testExecutionStrategyRunXxxCatchesAndRethrowsExceptionFromCallable() {
        @Command class App implements Callable<Object> {
            @Parameters String[] params;
            public Object call() { throw new IllegalStateException("TEST EXCEPTION2"); }
        }
        Factory factory = new Factory() {
            public Object create() {return new App();}
        };
        verifyAllFail(factory, "TEST EXCEPTION2", "", new String[0]);
    }

    private void verifyAllFail(Factory factory, String prefix, String suffix, String[] args) {
        IExecutionStrategy[] strategies = new IExecutionStrategy[] {
                new RunFirst(), new RunLast(), new RunAll()
        };
        for (IExecutionStrategy strategy : strategies) {
            String descr = strategy.getClass().getSimpleName();
            try {
                new CommandLine(factory.create())
                        .setExecutionStrategy(strategy)
                        .tryExecute(args);
                fail(descr + ": expected exception");
            } catch (IllegalStateException ex) {
                String actual = ex.getMessage();
                assertTrue(descr + ": " + actual, actual.startsWith(prefix));
                assertTrue(descr + ": " + actual, actual.endsWith(suffix));
            } catch (ExecutionException ex) {
                String actual = ex.getMessage();
                assertTrue(descr + ": " + actual, actual.startsWith(prefix));
                assertTrue(descr + ": " + actual, actual.endsWith(suffix));
            } catch (Exception ex) {
                fail("Unexpected exception " + ex);
            }
        }
    }

    @Test
    public void testReturnDefaultExitCodeIfHelpRequested() {
        @Command(version = "abc 1.3.4")
        class App implements Callable<Object> {
            @Option(names = "-h", usageHelp = true) boolean requestHelp;
            @Option(names = "-V", versionHelp = true) boolean requestVersion;
            public Object call() { return "RETURN VALUE"; }
        }
        CommandLineFactory factory = new CommandLineFactory() {
            public CommandLine create() {return new CommandLine(new App());}
        };
        verifyExitCodeForBuiltInHandlers(factory, ExitCode.OK, new String[] {"-h"});
        verifyExitCodeForBuiltInHandlers(factory, ExitCode.OK, new String[] {"-V"});
    }

    @Test
    public void testReturnExitCodeFromAnnotationIfHelpRequested_NonNumericCallable() {
        @Command(version = "abc 1.3.4", exitCodeOnUsageHelp = 234, exitCodeOnVersionHelp = 543)
        class App implements Callable<Object> {
            @Option(names = "-h", usageHelp = true) boolean requestHelp;
            @Option(names = "-V", versionHelp = true) boolean requestVersion;
            public Object call() { return "RETURN VALUE"; }
        }
        CommandLineFactory factory = new CommandLineFactory() {
            public CommandLine create() {return new CommandLine(new App());}
        };
        verifyExitCodeForBuiltInHandlers(factory, 234, new String[] {"-h"});
        verifyExitCodeForBuiltInHandlers(factory, 543, new String[] {"-V"});
    }

    @Test
    public void testReturnExitCodeFromAnnotationIfHelpRequested_NumericCallable() {
        @Command(version = "abc 1.3.4", exitCodeOnUsageHelp = 234, exitCodeOnVersionHelp = 543)
        class App implements Callable<Object> {
            @Option(names = "-h", usageHelp = true) boolean requestHelp;
            @Option(names = "-V", versionHelp = true) boolean requestVersion;
            public Object call() { return 999; } // ignored (not executed)
        }
        CommandLineFactory factory = new CommandLineFactory() {
            public CommandLine create() {return new CommandLine(new App());}
        };
        verifyExitCodeForBuiltInHandlers(factory, 234, new String[] {"-h"});
        verifyExitCodeForBuiltInHandlers(factory, 543, new String[] {"-V"});
    }

    @Test
    public void testReturnDefaultExitCodeOnSuccess() {
        @Command
        class App implements Callable<Object> {
            public Object call() { return "RETURN VALUE"; }
        }
        CommandLineFactory factory = new CommandLineFactory() {
            public CommandLine create() {return new CommandLine(new App());}
        };
        verifyExitCodeForBuiltInHandlers(factory, ExitCode.OK, new String[0]);
    }

    @Test
    public void testReturnExitCodeFromAnnotationOnSuccess_NonNumericCallable() {
        @Command(exitCodeOnSuccess = 123)
        class App implements Callable<Object> {
            public Object call() { return "RETURN VALUE"; }
        }
        CommandLineFactory factory = new CommandLineFactory() {
            public CommandLine create() {return new CommandLine(new App());}
        };
        verifyExitCodeForBuiltInHandlers(factory, 123, new String[0]);
    }

    @Test
    public void testReturnExitCodeFromAnnotationOnSuccess_NumericCallable() {
        @Command(exitCodeOnSuccess = 123)
        class App implements Callable<Object> {
            public Object call() { return 987; }
        }
        CommandLineFactory factory = new CommandLineFactory() {
            public CommandLine create() {return new CommandLine(new App());}
        };
        verifyExitCodeForBuiltInHandlers(factory, 987, new String[0]);
    }

    interface CommandLineFactory {
        CommandLine create();
    }

    private void verifyExitCodeForBuiltInHandlers(CommandLineFactory factory, int expected, String[] args) {
        IExecutionStrategy[] strategies = new IExecutionStrategy[] {
                new RunFirst(), new RunLast(), new RunAll()
        };
        for (IExecutionStrategy strategy : strategies) {
            String descr = strategy.getClass().getSimpleName();
            int actual = factory.create().setExecutionStrategy(strategy).execute(args);
            assertEquals(descr + ": return value", expected, actual);
        }
        for (IExecutionStrategy strategy : strategies) {
            String descr = strategy.getClass().getSimpleName();
            try {
                int actual = factory.create().setExecutionStrategy(strategy).tryExecute(args);
                assertEquals(descr + ": return value", expected, actual);
            } catch (Exception ex) {
                fail("Unexpected exception " + ex);
            }
        }
    }

    @Test
    public void testRunsRunnableIfParseSucceeds() throws Exception {
        final int[] runWasCalled = {0};
        @Command class App implements Runnable {
            public void run() {
                runWasCalled[0]++;
            }
        }
        new CommandLine(new App()).execute();
        assertEquals(1, runWasCalled[0]);

        new CommandLine(new App()).tryExecute();
        assertEquals(2, runWasCalled[0]);
    }

    @Test
    public void testCallsCallableIfParseSucceeds() throws Exception {
        final int[] runWasCalled = {0};
        @Command class App implements Callable<Object> {
            public Object call() {
                return runWasCalled[0]++;
            }
        }
        new CommandLine(new App()).execute();
        assertEquals(1, runWasCalled[0]);

        new CommandLine(new App()).tryExecute();
        assertEquals(2, runWasCalled[0]);
    }

    @Test
    public void testInvokesMethodIfParseSucceeds() throws Exception {
        final int[] runWasCalled = {0};
        @Command class App {
            @Command
            public Object mySubcommand() {
                return runWasCalled[0]++;
            }
        }
        new CommandLine(new App()).execute("mySubcommand");
        assertEquals(1, runWasCalled[0]);

        new CommandLine(new App()).tryExecute("mySubcommand");
        assertEquals(2, runWasCalled[0]);
    }

    @Test
    public void testPrintErrorOnInvalidInput() throws Exception {
        final int[] runWasCalled = {0};
        class App implements Runnable {
            @Option(names = "-number") int number;
            public void run() {
                runWasCalled[0]++;
            }
        }
        {
            StringWriter sw = new StringWriter();
            new CommandLine(new App()).setErr(new PrintWriter(sw)).execute("-number", "not a number");

            assertEquals(0, runWasCalled[0]);
            assertEquals(String.format(
                    "Invalid value for option '-number': 'not a number' is not an int%n" +
                            "Usage: <main class> [-number=<number>]%n" +
                            "      -number=<number>%n"), sw.toString());
        }
        {
            StringWriter sw = new StringWriter();
            new CommandLine(new App()).setErr(new PrintWriter(sw)).tryExecute("-number", "not a number");

            assertEquals(0, runWasCalled[0]);
            assertEquals(String.format(
                    "Invalid value for option '-number': 'not a number' is not an int%n" +
                            "Usage: <main class> [-number=<number>]%n" +
                            "      -number=<number>%n"), sw.toString());
        }
    }

    @Test
    public void testReturnDefaultExitCodeOnInvalidInput() throws Exception {
        class App implements Callable<Boolean> {
            @Option(names = "-number") int number;
            public Boolean call() { return true; }
        }
        {
            int exitCode = new CommandLine(new App()).execute("-number", "not a number");
            assertEquals(ExitCode.USAGE, exitCode);
        }
        {
            int exitCode = new CommandLine(new App()).tryExecute("-number", "not a number");
            assertEquals(ExitCode.USAGE, exitCode);
        }
    }

    @Test
    public void testReturnExitCodeFromAnnotationOnInvalidInput_NumericCallable() throws Exception {
        @Command(exitCodeOnInvalidInput = 987)
        class App implements Callable<Boolean> {
            @Option(names = "-number") int number;
            public Boolean call() { return true; }
        }
        {
            int exitCode = new CommandLine(new App()).execute("-number", "not a number");
            assertEquals(987, exitCode);
        }
        {
            int exitCode = new CommandLine(new App()).tryExecute("-number", "not a number");
            assertEquals(987, exitCode);
        }
    }

    @Test
    public void testExitCodeFromParameterExceptionHandlerHandler() {
        @Command class App implements Runnable {
            public void run() {
                throw new ParameterException(new CommandLine(this), "blah");
            }
        }
        CustomParameterExceptionHandler handler = new CustomParameterExceptionHandler();
        int exitCode = new CommandLine(new App()).setParameterExceptionHandler(handler).execute();
        assertEquals(format("" +
                "Hi, this is my custom error message%n"), systemErrRule.getLog());
        assertEquals(125, exitCode);
    }

    static class CustomParameterExceptionHandler implements IParameterExceptionHandler {
        public int handleParseException(ParameterException ex, String[] args) throws Exception {
            ex.getCommandLine().getErr().println("Hi, this is my custom error message");
            return 125;
        }
    }

    @Command(name = "mycmd", mixinStandardHelpOptions = true, version = "MyCallable-1.0")
    static class MyCallable implements Callable<Object> {
        @Option(names = "-x", description = "this is an option")
        String option;
        public Object call() { throw new IllegalStateException("this is a test"); }
    }

    @Command(name = "mycmd", mixinStandardHelpOptions = true, version = "MyRunnable-1.0")
    static class MyRunnable implements Runnable {
        @Option(names = "-x", description = "this is an option")
        String option;
        public void run() { throw new IllegalStateException("this is a test"); }
    }
    private static final String MYCALLABLE_USAGE = format("" +
            "Usage: mycmd [-hV] [-x=<option>]%n" +
            "  -h, --help      Show this help message and exit.%n" +
            "  -V, --version   Print version information and exit.%n" +
            "  -x=<option>     this is an option%n");

    private static final String INVALID_INPUT = format("" +
            "Unmatched argument: invalid input%n");

    private static final String MYCALLABLE_INVALID_INPUT = INVALID_INPUT + MYCALLABLE_USAGE;

    private static final String MYCALLABLE_USAGE_ANSI = Help.Ansi.ON.new Text(format("" +
            "Usage: @|bold mycmd|@ [@|yellow -hV|@] [@|yellow -x|@=@|italic <option>|@]%n" +
            "  @|yellow -h|@, @|yellow --help|@      Show this help message and exit.%n" +
            "  @|yellow -V|@, @|yellow --version|@   Print version information and exit.%n" +
            "  @|yellow -x|@=@|italic <|@@|italic option>|@     this is an option%n")).toString();

    @Test
    public void testExecuteWithInvalidInput() {
        int exitCode = new CommandLine(new MyCallable()).execute("invalid input");
        assertEquals(MYCALLABLE_INVALID_INPUT, systemErrRule.getLog());
        assertEquals("", systemOutRule.getLog());
        assertEquals(ExitCode.USAGE, exitCode);
    }

    @Test
    public void testExecuteWithInvalidInput_Ansi_ON() {
        new CommandLine(new MyCallable())
                .setColorScheme(Help.defaultColorScheme(Help.Ansi.ON)).execute("invalid input");
        assertEquals(INVALID_INPUT + MYCALLABLE_USAGE_ANSI, systemErrRule.getLog());
        assertEquals("", systemOutRule.getLog());
    }

    @Test
    public void testExecuteWithInvalidInput_Ansi_ON_CustomErr() {
        new CommandLine(new MyCallable())
                .setErr(new PrintWriter(System.out, true))
                .setColorScheme(Help.defaultColorScheme(Help.Ansi.ON)).execute("invalid input");
        assertEquals("", systemErrRule.getLog());
        assertEquals(INVALID_INPUT + MYCALLABLE_USAGE_ANSI, systemOutRule.getLog());
    }

    @Test
    public void testErrIsSystemErrByDefault() {
        new CommandLine(new MyCallable()).getErr().println("hi");
        assertEquals(String.format("hi%n"), systemErrRule.getLog());
        assertEquals("", systemOutRule.getLog());
    }

    @Test
    public void testOutIsSystemOutByDefault() {
        new CommandLine(new MyCallable()).getOut().println("hi");
        assertEquals("", systemErrRule.getLog());
        assertEquals(String.format("hi%n"), systemOutRule.getLog());
    }

    @Test
    public void testExitCodeExceptionMapper_nullByDefault() {
        CommandLine cmd = new CommandLine(new MyCallable());
        assertNull(cmd.getExitCodeExceptionMapper());
    }

    @Test
    public void testExitCodeExceptionMapper() {
        @Command
        class MyCommand implements Callable  {
            public Void call() throws IOException {
                throw new IOException("error");
            }
        }
        IExitCodeExceptionMapper mapper = new IExitCodeExceptionMapper() {
            public int getExitCode(Throwable t) {
                if (t instanceof IOException && "error".equals(t.getMessage())) {
                    return 123;
                }
                return 987;
            }
        };
        CommandLine cmd = new CommandLine(new MyCommand());
        cmd.setExitCodeExceptionMapper(mapper);
        int exitCode = cmd.execute();
        assertEquals(123, exitCode);
    }

    @Test
    public void testExecuteCallableThrowsException() {
        int exitCode = new CommandLine(new MyCallable()).execute("-x", "abc");
        String cmd = "mycmd";
        String msg = "java.lang.IllegalStateException: this is a test";
        assertTrue(systemErrRule.getLog().startsWith(msg));
        assertEquals(ExitCode.SOFTWARE, exitCode);
    }


    @Test
    public void testExecuteCallableWithHelpRequest() {
        int exitCode = new CommandLine(new MyCallable()).execute("--help");
        assertEquals("", systemErrRule.getLog());
        assertEquals(MYCALLABLE_USAGE, systemOutRule.getLog());
        assertEquals(ExitCode.OK, exitCode);
    }

    @Test
    public void testExecuteCallableWithHelpRequest_Ansi_OFF_ToCustomWriter() {
        StringWriter sw = new StringWriter();
        int exitCode = new CommandLine(new MyCallable())
                .setOut(new PrintWriter(sw))
                .execute("--help");
        assertEquals("", systemErrRule.getLog());
        assertEquals("", systemOutRule.getLog());
        assertEquals(MYCALLABLE_USAGE, sw.toString());
        assertEquals(ExitCode.OK, exitCode);
    }

    @Test
    public void testExecuteCallableWithHelpRequest_Ansi_ON_ToCustomWriter() {
        StringWriter sw = new StringWriter();
        new CommandLine(new MyCallable())
                .setOut(new PrintWriter(sw))
                .setColorScheme(Help.defaultColorScheme(Help.Ansi.ON))
                .execute("--help");
        assertEquals("", systemErrRule.getLog());
        assertEquals("", systemOutRule.getLog());
        assertEquals(MYCALLABLE_USAGE_ANSI, sw.toString());
    }

    @Test
    public void testCallWithFactory() {
        try {
            new CommandLine(MyCallable.class, new InnerClassFactory(this)).tryExecute("-x", "a");
            fail("Expected exception");
        } catch (IllegalStateException ex) {
            assertEquals("this is a test", ex.getMessage());
        } catch (Exception ex) {
            fail("Unexpected exception " + ex);
        }
    }

    @Test
    public void testRunWithFactory() {
        try {
            new CommandLine(MyRunnable.class, new InnerClassFactory(this)).tryExecute("-x", "a");
            fail("Expected exception");
        } catch (IllegalStateException ex) {
            assertEquals("this is a test", ex.getMessage());
        } catch (Exception ex) {
            fail("Unexpected exception " + ex);
        }
    }

    @Test
    public void testCallWithFactoryVersionHelp() {
        new CommandLine(MyCallable.class, new InnerClassFactory(this)).execute("--version");
        assertEquals(String.format("MyCallable-1.0%n"), systemOutRule.getLog());
        assertEquals("", systemErrRule.getLog());
    }

    @Test
    public void testCallWithFactoryInvalidInput() {
        String expected = String.format("" +
                "Missing required parameter for option '-x' (<option>)%n" +
                "Usage: mycmd [-hV] [-x=<option>]%n" +
                "  -h, --help      Show this help message and exit.%n" +
                "  -V, --version   Print version information and exit.%n" +
                "  -x=<option>     this is an option%n");
        new CommandLine(MyCallable.class, new InnerClassFactory(this)).execute("-x");
        assertEquals(expected, systemErrRule.getLog());
        assertEquals("", systemOutRule.getLog());
    }

    @Test
    public void testRunWithFactoryVersionHelp() {
        new CommandLine(MyRunnable.class, new InnerClassFactory(this)).execute("--version");
        assertEquals(String.format("MyRunnable-1.0%n"), systemOutRule.getLog());
        assertEquals("", systemErrRule.getLog());
    }

    @Test
    public void testRunWithFactoryInvalidInput() {
        String expected = String.format("" +
                "Missing required parameter for option '-x' (<option>)%n" +
                "Usage: mycmd [-hV] [-x=<option>]%n" +
                "  -h, --help      Show this help message and exit.%n" +
                "  -V, --version   Print version information and exit.%n" +
                "  -x=<option>     this is an option%n");
        new CommandLine(MyRunnable.class, new InnerClassFactory(this)).execute("-x");
        assertEquals(expected, systemErrRule.getLog());
        assertEquals("", systemOutRule.getLog());
    }

    @Test
    public void testExecutionExceptionIfRunnableThrowsExecutionException() throws Exception {
        @Command
        class App implements Runnable {
            @Spec CommandSpec spec;
            public void run() {
                throw new ExecutionException(spec.commandLine(), "abc");
            }
        }
        try {
            new CommandLine(new App()).tryExecute();
            fail("Expected exception");
        } catch (ExecutionException ex) {
            assertEquals("abc", ex.getMessage());
        }
    }

    @Test
    public void testExecutionExceptionIfCallableThrowsExecutionException() throws Exception {
        @Command
        class App implements Callable<Void> {
            @Spec CommandSpec spec;
            public Void call() {
                throw new ExecutionException(spec.commandLine(), "abc");
            }
        }
        try {
            new CommandLine(new App()).tryExecute();
            fail("Expected exception");
        } catch (ExecutionException ex) {
            assertEquals("abc", ex.getMessage());
        }
    }

    @Test
    public void testNoParameterExceptionIfCallableThrowsParameterException() throws Exception {
        @Command
        class App implements Callable<Void> {
            @Spec CommandSpec spec;
            public Void call() {
                throw new ParameterException(spec.commandLine(), "xxx");
            }
        }
        int exitCode = new CommandLine(new App()).tryExecute();
        assertEquals(ExitCode.USAGE, exitCode);
    }

    @Test
    public void testRunAllSelf() {
        RunAll runAll = new RunAll();
        assertSame(runAll, runAll.self());
    }

    @Test
    public void testExecuteWhenExecutionStrategyThrowsOtherException() {
        @Command
        class App { }

        class FailingExecutionStrategy implements IExecutionStrategy {
            public int execute(ParseResult parseResult) throws ExecutionException {
                throw new IllegalArgumentException("abc");
            }
        }

        CommandLine cmd = new CommandLine(new App()).setExecutionStrategy(new FailingExecutionStrategy());
        assertEquals(ExitCode.SOFTWARE, cmd.execute());

        String prefix = String.format("" +
                "java.lang.IllegalArgumentException: abc%n" +
                "\tat picocli.ExecuteTest$1FailingExecutionStrategy.execute(ExecuteTest.java");
        assertTrue(systemErrRule.getLog().startsWith(prefix));

        systemErrRule.clearLog();
        systemOutRule.clearLog();
        try {
            cmd.tryExecute();
            fail("Expected exception");
        } catch (IllegalArgumentException ex) {
            assertEquals("abc", ex.getMessage());
        } catch (Exception ex) {
            fail("Unexpected exception " + ex);
        }
    }

    @Test
    public void testExecuteWhenExecutionStrategyThrowsExecutionException() {
        @Command
        class App { }

        class FailingExecutionStrategy implements IExecutionStrategy {
            public int execute(ParseResult parseResult) throws ExecutionException {
                throw new ExecutionException(new CommandLine(new App()), "abc");
            }
        }

        CommandLine cmd = new CommandLine(new App()).setExecutionStrategy(new FailingExecutionStrategy());
        assertEquals(ExitCode.SOFTWARE, cmd.execute());
        try {
            cmd.tryExecute();
            fail("Expected exception");
        } catch (ExecutionException ex) {
            assertEquals("abc", ex.getMessage());
        } catch (Exception ex) {
            fail("Unexpected exception " + ex);
        }
    }

    @Test
    public void testExecutionExceptionHandlerCanChangeExitCode() throws Exception {
        @Command
        class App { }

        IExecutionStrategy handler = new IExecutionStrategy() {
            public int execute(ParseResult parseResult) throws ExecutionException, ParameterException {
                throw new ExecutionException(new CommandLine(new App()), "xyz");
            }
        };
        IExecutionExceptionHandler exceptionHandler = new IExecutionExceptionHandler() {
            public int handleExecutionException(ExecutionException ex, ParseResult parseResult) {
                return 9876;
            }
        };
        CommandLine cmd = new CommandLine(new App()).setExecutionStrategy(handler).setExecutionExceptionHandler(exceptionHandler);
        assertEquals(9876, cmd.execute());
        assertEquals(9876, cmd.tryExecute());
    }
}

```

docs

```
Index: src/main/java/picocli/CommandLine.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/main/java/picocli/CommandLine.java	(date 1556286934886)
+++ src/main/java/picocli/CommandLine.java	(date 1556286934886)
@@ -117,13 +117,13 @@
  *     public static void main(String[] args) throws Exception {
  *         // CheckSum implements Callable, so parsing, error handling and handling user
  *         // requests for usage help or version help can be done with one line of code.
+ *
  *         int exitCode = new CommandLine(new CheckSum()).execute(args);
  *         // System.exit(exitCode);
  *     }
  *
  *     &#064;Override
- *     public Integer call() throws Exception {
- *         // your business logic goes here...
+ *     public Integer call() throws Exception { // your business logic goes here...
  *         byte[] fileContents = Files.readAllBytes(file.toPath());
  *         byte[] digest = MessageDigest.getInstance(algorithm).digest(fileContents);
  *         System.out.printf("%0" + (digest.length*2) + "x%n", new BigInteger(1,digest));
@@ -150,6 +150,27 @@
     private final Interpreter interpreter;
     private final IFactory factory;
 
+    private PrintWriter out;
+    private PrintWriter err;
+    private Help.ColorScheme colorScheme = Help.defaultColorScheme(Help.Ansi.AUTO);
+    private IExitCodeExceptionMapper exitCodeExceptionMapper;
+    private IExecutionStrategy executionStrategy = new RunLast();
+    private IParameterExceptionHandler parameterExceptionHandler = new IParameterExceptionHandler() {
+        public int handleParseException(ParameterException ex, String[] args) {
+            CommandLine cmd = ex.getCommandLine();
+            DefaultExceptionHandler.internalHandleParseException(ex, cmd.getErr(), cmd.getColorScheme());
+            return mappedExitCode(ex, cmd.getExitCodeExceptionMapper(), cmd.getCommandSpec().exitCodeOnInvalidInput());
+        }
+    };
+    private IExecutionExceptionHandler executionExceptionHandler = new IExecutionExceptionHandler() {
+        public int handleExecutionException(ExecutionException ex, ParseResult parseResult) throws Exception {
+            Throwable cause = ex.getCause() == null ? ex : ex.getCause();
+            if (cause instanceof Exception) { throw (Exception) cause; }
+            if (cause instanceof Error)     { throw (Error)     cause; }
+            return ex.getCommandLine().getCommandSpec().exitCodeOnExecutionException;
+        }
+    };
+
     /**
      * Constructs a new {@code CommandLine} interpreter with the specified object (which may be an annotated user object or a {@link CommandSpec CommandSpec}) and a default subcommand factory.
      * <p>The specified object may be a {@link CommandSpec CommandSpec} object, or it may be a {@code @Command}-annotated
@@ -785,39 +806,85 @@
     public List<String> getUnmatchedArguments() {
         return interpreter.parseResultBuilder == null ? Collections.<String>emptyList() : UnmatchedArgumentException.stripErrorMessage(interpreter.parseResultBuilder.unmatched);
     }
+
+    /**
+     * Defines some exit codes used by picocli as default return values from the {@link #execute(String...) execute},
+     * {@link #tryExecute(String...) tryExecute} and {@link #executeHelpRequest(ParseResult) executeHelpRequest} methods.
+     * <p>Commands can override these defaults with annotations (e.g. {@code @Command(exitCodeOnInvalidInput = 12345)}
+     * or programmatically (e.g. {@link CommandSpec#exitCodeOnInvalidInput(int)}).</p>
+     * <p>Additionally, there are several mechanisms for commands to return custom exit codes.
+     * See the javadoc of the {@link #execute(String...) execute} and {@link #tryExecute(String...) tryExecute} methods for details.</p>
+     * @since 4.0 */
+    public static final class ExitCode {
+        /** Return value from the {@link #execute(String...) execute}, {@link #tryExecute(String...) tryExecute} and
+         * {@link #executeHelpRequest(ParseResult) executeHelpRequest} methods signifying successful termination.
+         * <p>The value of this constant is {@value}, following unix C/C++ system programming <a href="https://www.freebsd.org/cgi/man.cgi?query=sysexits&sektion=3">conventions</a>.</p> */
+        public static final int OK = 0;
+        /** Return value from the {@link #execute(String...) execute} and {@link #tryExecute(String...) tryExecute} methods signifying command line usage error: user input for the command was incorrect, e.g., the wrong number of arguments, a bad flag, a bad syntax in a parameter, or whatever. <p>The value of this constant is {@value}, following unix C/C++ system programming <a href="https://www.freebsd.org/cgi/man.cgi?query=sysexits&sektion=3">conventions</a>.</p>*/
+        public static final int USAGE = 64;
+        /** Return value from the {@link #execute(String...) execute} method signifying internal software error: an exception occurred when invoking the Runnable, Callable or Method user object of a command. <p>The value of this constant is {@value}, following unix C/C++ system programming <a href="https://www.freebsd.org/cgi/man.cgi?query=sysexits&sektion=3">conventions</a>.</p> */
+        public static final int SOFTWARE = 70;
+        private ExitCode() {} // don't instantiate
+    }
+
+    /** {@code @Command}-annotated classes can implement this interface to specify an exit code that will be returned
+     * from the {@link #execute(String...) execute} and {@link #tryExecute(String...) tryExecute} methods when the command is successfully invoked.
+     *
+     * <p>Example usage:</p>
+     * <pre>
+     * &#064Command
+     * class MyCommand implements Runnable, IExitCodeGenerator {
+     *     public void run() { System.out.println("Hello"); }
+     *     public int getExitCode() { return 123; }
+     * }
+     * CommandLine cmd = new CommandLine(new MyCommand());
+     * int exitCode = cmd.execute(args);
+     * assert exitCode == 123;
+     * System.exit(exitCode);
+     * </pre>
+     * @since 4.0
+     */
     public interface IExitCodeGenerator {
+        /** Returns the exit code that should be returned from the {@link #execute(String...) execute} and {@link #tryExecute(String...) tryExecute} methods.
+         * @return the exit code
+         */
         int getExitCode();
     }
+    /** Interface that provides the appropriate exit code that will be returned from the {@link #execute(String...) execute}
+     * method for an exception that occurred during parsing or while invoking the command's Runnable, Callable, or Method.
+     * <p>Example usage:</p>
+     * <pre>
+     * &#064Command
+     * class FailingCommand implements Callable&lt;Void&gt; {
+     *     public Void call() throws IOException {
+     *         throw new IOException("error");
+     *     }
+     * }
+     * IExitCodeExceptionMapper mapper = new IExitCodeExceptionMapper() {
+     *     public int getExitCode(Throwable t) {
+     *         if (t instanceof IOException && "error".equals(t.getMessage())) {
+     *             return 123;
+     *         }
+     *         return 987;
+     *     }
+     * }
+     *
+     * CommandLine cmd = new CommandLine(new FailingCommand());
+     * cmd.setExitCodeExceptionMapper(mapper);
+     * int exitCode = cmd.execute(args);
+     * assert exitCode == 123;
+     * System.exit(exitCode);
+     * </pre>
+     * @see #setExitCodeExceptionMapper(IExitCodeExceptionMapper)
+     * @since 4.0
+     */
     public interface IExitCodeExceptionMapper {
+        /** Returns the exit code that should be returned from the {@link #execute(String...) execute} and {@link #tryExecute(String...) tryExecute} methods.
+         * @param exception the exception that occurred during parsing or while invoking the command's Runnable, Callable, or Method.
+         * @return the exit code
+         */
         int getExitCode(Throwable exception);
     }
-    private PrintWriter out;
-    private PrintWriter err;
-    private Help.ColorScheme colorScheme = Help.defaultColorScheme(Help.Ansi.AUTO);
-    private IExitCodeExceptionMapper exitCodeExceptionMapper = new IExitCodeExceptionMapper() {
-        public int getExitCode(Throwable exception) {
-            if (exception instanceof IExitCodeGenerator) {
-                return ((IExitCodeGenerator) exception).getExitCode();
-            }
-            return 1;
-        }
-    };
-    private IExecutionStrategy executionStrategy = new RunLast();
-    private IParameterExceptionHandler parameterExceptionHandler = new IParameterExceptionHandler() {
-        public int handleParseException(ParameterException ex, String[] args) {
-            CommandLine cmd = ex.getCommandLine();
-            DefaultExceptionHandler.internalHandleParseException(ex, cmd.getErr(), cmd.getColorScheme());
-            return mappedExitCode(ex, cmd.getExitCodeExceptionMapper(), cmd.getCommandSpec().exitCodeOnInvalidInput());
-        }
-    };
-    private IExecutionExceptionHandler executionExceptionHandler = new IExecutionExceptionHandler() {
-        public int handleExecutionException(ExecutionException ex, ParseResult parseResult) throws Exception {
-            Throwable cause = ex.getCause() == null ? ex : ex.getCause();
-            if (cause instanceof Exception) { throw (Exception) cause; }
-            if (cause instanceof Error)     { throw (Error)     cause; }
-            return ex.getCommandLine().getCommandSpec().exitCodeOnExecutionException;
-        }
-    };
     private static int mappedExitCode(Throwable t, IExitCodeExceptionMapper mapper, int defaultExitCode) {
         return (mapper != null) ? mapper.getExitCode(t) : defaultExitCode;
     }
@@ -837,7 +904,7 @@
      * By <a href="http://www.gnu.org/prep/standards/html_node/_002d_002dhelp.html">convention</a>, when the user requests
      * help with a {@code --help} or similar option, the usage help message is printed to the standard output stream so that it can be easily searched and paged.</p>
      * @since 4.0 */
-    public PrintWriter getOut() { return out != null ? out : new PrintWriter(System.out); }
+    public PrintWriter getOut() { return out != null ? out : new PrintWriter(System.out, true); }
 
     public CommandLine setOut(PrintWriter out) {
         this.out = Assert.notNull(out, "out");
@@ -852,7 +919,7 @@
      * should use this stream to print error messages (which may include a usage help message) when an unexpected error occurs.
      * </p>
      * @since 4.0 */
-    public PrintWriter getErr() { return err != null ? err : new PrintWriter(System.err); }
+    public PrintWriter getErr() { return err != null ? err : new PrintWriter(System.err, true); }
 
     public CommandLine setErr(PrintWriter err) {
         this.err = Assert.notNull(err, "err");
@@ -1218,7 +1285,7 @@
     @SuppressWarnings("deprecation")
     public static class DefaultExceptionHandler<R> extends AbstractHandler<R, DefaultExceptionHandler<R>> implements IExceptionHandler, IExceptionHandler2<R> {
         public List<Object> handleException(ParameterException ex, PrintStream out, Help.Ansi ansi, String... args) {
-            internalHandleParseException(ex, new PrintWriter(out), Help.defaultColorScheme(ansi)); return Collections.<Object>emptyList(); }
+            internalHandleParseException(ex, new PrintWriter(out, true), Help.defaultColorScheme(ansi)); return Collections.<Object>emptyList(); }
 
         /** Prints the message of the specified exception, followed by the usage message for the command or subcommand
          * whose input was invalid, to the stream returned by {@link #err()}.
@@ -1228,14 +1295,13 @@
          * @return the empty list
          * @since 3.0 */
         public R handleParseException(ParameterException ex, String[] args) {
-            internalHandleParseException(ex, new PrintWriter(err()), colorScheme()); return returnResultOrExit(null); }
+            internalHandleParseException(ex, new PrintWriter(err(), true), colorScheme()); return returnResultOrExit(null); }
 
         static void internalHandleParseException(ParameterException ex, PrintWriter writer, Help.ColorScheme colorScheme) {
             writer.println(ex.getMessage());
             if (!UnmatchedArgumentException.printSuggestions(ex, writer)) {
                 ex.getCommandLine().usage(writer, colorScheme);
             }
-            writer.flush();
         }
         /** This implementation always simply rethrows the specified exception.
          * @param ex the ExecutionException describing the problem that occurred while executing the {@code Runnable} or {@code Callable} command
@@ -1286,7 +1352,7 @@
      * @since 3.6 */
     @Deprecated public static boolean printHelpIfRequested(List<CommandLine> parsedCommands, PrintStream out, PrintStream err, Help.ColorScheme colorScheme) {
         // for backwards compatibility
-        for (CommandLine cmd : parsedCommands) { cmd.setOut(new PrintWriter(out)).setErr(new PrintWriter(err)).setColorScheme(colorScheme); }
+        for (CommandLine cmd : parsedCommands) { cmd.setOut(new PrintWriter(out, true)).setErr(new PrintWriter(err, true)).setColorScheme(colorScheme); }
         return executeHelpRequest(parsedCommands) != null;
     }
 
@@ -1406,13 +1472,24 @@
      * and {@link #invoke(String, Class, String...) invoke} convenience methods, except that this method is an
      * instance method, not a static method, so it allows more configuration.
      * </p><p>
-     * A second difference is that this method provides exit code support.
+     * A second difference is that this method returns an exit code that applications can use to call {@code System.exit()}.
      * If the user object {@code Callable} or {@code Method} returns an {@code int} or {@code Integer},
      * this will be used as the exit code. Additionally, if the user object implements {@link CommandLine.IExitCodeGenerator IExitCodeGenerator},
      * an exit code is obtained by calling its {@code getExitCode()} method (after invoking the user object).
      * </p><p>
      * In the case of multiple exit codes the highest value will be used (or if all values are negative, the lowest value will be used).
      * </p><p>Example usage:</p>
+     * <pre>
+     * &#064Command
+     * class MyCommand implements Callable&lt;Integer&gt; {
+     *     public Integer call() { return 123; }
+     * }
+     * CommandLine cmd = new CommandLine(new MyCommand());
+     * int exitCode = cmd.execute(args);
+     * assert exitCode == 123;
+     * System.exit(exitCode);
+     * </pre>
+     * <p>Since {@code execute} is an instance method, not a static method, applications can do configuration before invoking the command:</p>
      * <pre>{@code
      * CommandLine cmd = new CommandLine(new MyCallable())
      *         .setCaseInsensitiveEnumValuesAllowed(true) // configure a non-default parser option
@@ -1420,14 +1497,14 @@
      *         .setErr(myErrWriter()) // configure an alternative to System.err
      *         .setColorScheme(myColorScheme()); // configure a custom color scheme
      * int exitCode = cmd.execute(args);
-     * //System.exit(exitCode);
+     * System.exit(exitCode);
      * }</pre>
      * <p>
      * If the specified command has subcommands, the {@linkplain RunLast last} subcommand specified on the
      * command line is executed. This can be configured by setting the {@linkplain #setExecutionStrategy(IExecutionStrategy) execution strategy}.
      * Built-in alternatives are executing the {@linkplain RunFirst first} subcommand, or executing {@linkplain RunAll all} specified subcommands.
      * </p><p>
-     * This method never throws an exception.
+     * This method never throws an exception (see {@link #tryExecute(String...) tryExecute} for an alternative).
      * </p><p>
      * If the user specified invalid input, the {@linkplain #getParameterExceptionHandler() parameter exception handler} is invoked.
      * By default this prints an error message and the usage help message, and returns an exit code.
@@ -1435,18 +1512,21 @@
      * If an exception occurred while the user object {@code Runnable}, {@code Callable}, or {@code Method}
      * was invoked, this exception is caught, wrapped in an {@link ExecutionException ExecutionException}, and
      * passed to the {@linkplain #getExecutionExceptionHandler() execution exception handler}.
-     * The default {@code IExecutionExceptionHandler} will rethrow the <em>cause</em> Exception.
-     * This method will catch any exceptions thrown by the execution exception handler and return an exit code.
+     * The default {@code IExecutionExceptionHandler} will unwrap the {@code ExecutionException} and rethrow the <em>cause</em> Exception, which
+     * is then caught by this method and mapped to an exit code.
      * </p><p>
      * If an {@link CommandLine.IExitCodeExceptionMapper IExitCodeExceptionMapper} is {@linkplain #setExitCodeExceptionMapper(IExitCodeExceptionMapper) configured},
      * this mapper is used to determine the exit code based on the exception.
      * </p><p>
-     * If no {@code IExitCodeExceptionMapper} is set, by default this method will return the {@code @Command} annotation's
-     * {@link Command#exitCodeOnInvalidInput() exitCodeOnInvalidInput} or {@link Command#exitCodeOnExecutionException() exitCodeOnExecutionException}.
+     * If an {@code IExitCodeExceptionMapper} is not set, by default this method will return the {@code @Command} annotation's
+     * {@link Command#exitCodeOnInvalidInput() exitCodeOnInvalidInput} or {@link Command#exitCodeOnExecutionException() exitCodeOnExecutionException} value, respectively.
      * </p>
      * @param args the command line arguments to parse
      * @return the exit code
      * @see #tryExecute(String...)
+     * @see ExitCode
+     * @see IExitCodeGenerator
+     * @see IExitCodeExceptionMapper
      * @since 4.0
      */
     public int execute(String... args) {
@@ -1457,58 +1537,66 @@
             try {
                 return getExecutionExceptionHandler().handleExecutionException(ex, parseResult[0]);
             } catch (Exception ex2) {
-                PrintWriter err = getErr();
-                ex2.printStackTrace(err);
-                err.flush();
+                ex2.printStackTrace(getErr());
                 CommandLine cmd = ex.getCommandLine();
-                return mappedExitCode(ex2, cmd.getExitCodeExceptionMapper(), cmd.getCommandSpec().exitCodeOnInvalidInput());
+                return mappedExitCode(ex2, cmd.getExitCodeExceptionMapper(), cmd.getCommandSpec().exitCodeOnExecutionException());
             }
+        } catch (Exception ex) {
+            ex.printStackTrace(getErr());
+            return mappedExitCode(ex, getExitCodeExceptionMapper(), getCommandSpec().exitCodeOnExecutionException());
         }
     }
     /**
      * Convenience method to allow command line application authors to avoid some boilerplate code in their application.
      * To use this method, the annotated object that this {@code CommandLine} is constructed with needs to
      * either implement {@link Runnable}, {@link Callable}, or be a {@code Method} object.
-     * <p>This method is equivalent to the {@link #run(Runnable, String...) run}, {@link #call(Callable, String...) call}
-     * and {@link #invoke(String, Class, String...) invoke} convenience methods, except that this method is an
-     * instance method, not a static method, so it allows more configuration.
-     * </p><p>
-     * A second difference is that this method provides exit code support.
-     * If the user object {@code Callable} or {@code Method} returns an {@code int} or {@code Integer},
-     * this will be used as the exit code. Additionally, if the user object implements {@link CommandLine.IExitCodeGenerator IExitCodeGenerator},
-     * an exit code is obtained by calling its {@code getExitCode()} method (after invoking the user object).
-     * </p><p>
-     * In the case of multiple exit codes the highest value will be used (or if all values are negative, the lowest value will be used).
-     * </p><p>Example usage:</p>
-     * <pre>{@code
-     * CommandLine cmd = new CommandLine(new MyCallable())
-     *         .setCaseInsensitiveEnumValuesAllowed(true) // configure a non-default parser option
-     *         .setOut(myOutWriter()) // configure an alternative to System.out
-     *         .setErr(myErrWriter()) // configure an alternative to System.err
-     *         .setColorScheme(myColorScheme()); // configure a custom color scheme
-     * int exitCode = cmd.execute(args);
-     * //System.exit(exitCode);
-     * }</pre>
+     * </p><p>This method differs from {@link #execute(String...) execute} in that this method will not suppress any
+     * exception that occurred while the user object {@code Runnable}, {@code Callable}, or {@code Method} was invoked. (This can be configured with a custom {@link IExecutionExceptionHandler IExecutionExceptionHandler}.)</p>
+     * <p>Example usage:</p>
+     * <pre>
+     * &#064Command(name = "md5sum")
+     * class MyCommand implements Callable&lt;Integer&gt; {
+     *     &#064Parameters(index = "0", description = "File whose MD5 checksum to calculate")
+     *     Path path;
+     *
+     *     public Integer call() throws IOException, NoSuchAlgorithmException {
+     *         byte[] fileContents = Files.readAllBytes(path);
+     *         byte[] digest = MessageDigest.getInstance("MD5").digest(fileContents);
+     *         System.out.printf("%0" + (digest.length*2) + "x%n", new BigInteger(1, digest));
+     *         return 0;
+     *     }
+     * }
+     * CommandLine cmd = new CommandLine(new MyCommand());
+     * int exitCode;
+     * try {
+     *     exitCode = cmd.tryExecute(args);
+     *     assert exitCode == 0; // success
+     * } catch (IOException ex) {
+     *     System.err.println("Could not read specified file: ", ex.getMessage());
+     *     exitCode = 66;
+     * } catch (Exception unexpectedException) {
+     *     unexpectedException.printStackTrace(); // handle somehow...
+     *     exitCode = ExitCode.SOFTWARE; // ...for example
+     * }
+     * System.exit(exitCode);
+     * </pre>
      * <p>
-     * If the specified command has subcommands, the {@linkplain RunLast last} subcommand specified on the
-     * command line is executed. This can be configured by setting the {@linkplain #setExecutionStrategy(IExecutionStrategy) execution strategy}.
-     * Built-in alternatives are executing the {@linkplain RunFirst first} subcommand, or executing {@linkplain RunAll all} specified subcommands.
-     * </p><p>
-     * If the user specified invalid input, the {@linkplain #getParameterExceptionHandler() parameter exception handler} is invoked.
-     * By default this prints an error message and the usage help message, and returns an exit code.
-     * The returned exit code is determined by the {@linkplain #setExitCodeExceptionMapper(IExitCodeExceptionMapper) configured}
-     * {@code IExitCodeExceptionMapper}, or, if this is not set, by default this method will return the {@code @Command} annotation's
-     * {@link Command#exitCodeOnInvalidInput() exitCodeOnInvalidInput}.
-     * </p><p>
      * If an exception occurred while the user object {@code Runnable}, {@code Callable}, or {@code Method}
      * was invoked, this exception is caught, wrapped in an {@link ExecutionException ExecutionException}, and
      * passed to the {@linkplain #getExecutionExceptionHandler() execution exception handler}.
-     * The default {@code IExecutionExceptionHandler} will rethrow the <em>cause</em> Exception.
-     * This method will not handle any exceptions thrown by the execution exception handler, this is the responsibility of the application.
+     * The default {@code IExecutionExceptionHandler} will not map the exception to an exit code, but unwrap the {@code ExecutionException} and rethrow the <em>cause</em> Exception instead.
+     * Handling this exception is the responsibility of the application.
+     * </p><p>
+     * If the user specified invalid input, the parameter exception handler is invoked,
+     * and an exit code is returned, similarly to what the {@link #execute(String...) execute} method does.
+     * (This can be configured with a custom {@link IParameterExceptionHandler IParameterExceptionHandler}.)
      * </p>
      * @param args the command line arguments to parse
      * @return the exit code
      * @see #execute(String...)
+     * @see ExitCode
+     * @see IExitCodeGenerator
+     * @see IExitCodeExceptionMapper
      * @since 4.0
      */
     public int tryExecute(String... args) throws Exception {
@@ -1528,9 +1616,7 @@
             try {
                 exitCode = getParameterExceptionHandler().handleParseException(ex, args);
             } catch (Exception ex2) {
-                PrintWriter err = getErr();
-                ex2.printStackTrace(err);
-                err.flush();
+                ex2.printStackTrace(getErr());
                 CommandLine cmd = ex.getCommandLine();
                 exitCode = mappedExitCode(ex2, cmd.getExitCodeExceptionMapper(), cmd.getCommandSpec().exitCodeOnInvalidInput());
             }
@@ -1543,8 +1629,8 @@
         // called from one of the deprecated convenience methods like run(Runnable, OutputStream, OutputStream, Ansi, String[])
         if (obj instanceof AbstractHandler<?, ?>) {
             AbstractHandler<?, ?> handler = (AbstractHandler<?, ?>) obj;
-            if (handler.out()  != System.out)     { setOut(new PrintWriter(handler.out())); }
-            if (handler.err()  != System.err)     { setErr(new PrintWriter(handler.err())); }
+            if (handler.out()  != System.out)     { setOut(new PrintWriter(handler.out(), true)); }
+            if (handler.err()  != System.err)     { setErr(new PrintWriter(handler.err(), true)); }
             if (handler.ansi() != Help.Ansi.AUTO) { setColorScheme(handler.colorScheme()); }
         }
         return obj;
@@ -3698,30 +3784,31 @@
          */
         int usageHelpWidth() default 80;
 
-        /** Exit code for successful termination. {@value picocli.CommandLine.Model.CommandSpec#DEFAULT_EXIT_CODE_OK}  by default, following C/C++ <a href="https://www.freebsd.org/cgi/man.cgi?query=sysexits&sektion=3">conventions</a>.
+        /** Exit code for successful termination. {@value picocli.CommandLine.ExitCode#OK} by default.
          * @see #execute(String...)
          * @since 4.0 */
-        int exitCodeOnSuccess() default CommandSpec.DEFAULT_EXIT_CODE_OK;
+        int exitCodeOnSuccess() default ExitCode.OK;
 
-        /** Exit code for successful termination after printing usage help on user request. {@value Model.CommandSpec#DEFAULT_EXIT_CODE_OK} by default, following unix C/C++ <a href="https://www.freebsd.org/cgi/man.cgi?query=sysexits&sektion=3">conventions</a>.
+        /** Exit code for successful termination after printing usage help on user request. {@value picocli.CommandLine.ExitCode#OK} by default.
          * @see #execute(String...)
          * @since 4.0 */
-        int exitCodeOnUsageHelp() default CommandSpec.DEFAULT_EXIT_CODE_OK;
+        int exitCodeOnUsageHelp() default ExitCode.OK;
 
-        /** Exit code for successful termination after printing version help on user request. {@value CommandSpec#DEFAULT_EXIT_CODE_OK}  by default, following unix C/C++ <a href="https://www.freebsd.org/cgi/man.cgi?query=sysexits&sektion=3">conventions</a>.
+        /** Exit code for successful termination after printing version help on user request. {@value picocli.CommandLine.ExitCode#OK} by default.
          * @see #execute(String...)
          * @since 4.0 */
-        int exitCodeOnVersionHelp() default CommandSpec.DEFAULT_EXIT_CODE_OK;
+        int exitCodeOnVersionHelp() default ExitCode.OK;
 
-        /** Exit code for command line usage error. {@value CommandSpec#DEFAULT_EXIT_CODE_USAGE}  by default, following unix C/C++ <a href="https://www.freebsd.org/cgi/man.cgi?query=sysexits&sektion=3">conventions</a>.
+        /** Exit code for command line usage error. {@value picocli.CommandLine.ExitCode#USAGE} by default.
          * @see #execute(String...)
          * @since 4.0 */
-        int exitCodeOnInvalidInput() default CommandSpec.DEFAULT_EXIT_CODE_USAGE;
+        int exitCodeOnInvalidInput() default ExitCode.USAGE;
 
-        /** Exit code for internal software error. {@value CommandSpec#DEFAULT_EXIT_CODE_SOFTWARE}  by default, following unix C/C++ <a href="https://www.freebsd.org/cgi/man.cgi?query=sysexits&sektion=3">conventions</a>.
+        /** Exit code signifying that an exception occurred when invoking the Runnable, Callable or Method user object of a command.
+         * {@value picocli.CommandLine.ExitCode#SOFTWARE} by default.
          * @see #execute(String...)
          * @since 4.0 */
-        int exitCodeOnExecutionException() default CommandSpec.DEFAULT_EXIT_CODE_SOFTWARE;
+        int exitCodeOnExecutionException() default ExitCode.SOFTWARE;
     }
     /** A {@code Command} may define one or more {@code ArgGroups}: a group of options, positional parameters or a mixture of the two.
      * Groups can be used to:
@@ -4264,15 +4351,6 @@
             /** Constant Boolean holding the default setting for whether variables should be interpolated in String values: <code>{@value}</code>.*/
             static final Boolean DEFAULT_INTERPOLATE_VARIABLES = Boolean.TRUE;
 
-            /** Exit code for successful termination. {@value CommandSpec#DEFAULT_EXIT_CODE_OK}  by default, following unix C/C++ <a href="https://www.freebsd.org/cgi/man.cgi?query=sysexits&sektion=3">conventions</a>. */
-            static final int DEFAULT_EXIT_CODE_OK = 0;
-
-            /** Exit code for command line usage error. {@value CommandSpec#DEFAULT_EXIT_CODE_USAGE}  by default, following unix C/C++ <a href="https://www.freebsd.org/cgi/man.cgi?query=sysexits&sektion=3">conventions</a>. */
-            static final int DEFAULT_EXIT_CODE_USAGE = 64;
-
-            /** Exit code for internal software error. {@value CommandSpec#DEFAULT_EXIT_CODE_SOFTWARE}  by default, following unix C/C++ <a href="https://www.freebsd.org/cgi/man.cgi?query=sysexits&sektion=3">conventions</a>. */
-            static final int DEFAULT_EXIT_CODE_SOFTWARE = 70;
-
             private final Map<String, CommandLine> commands = new LinkedHashMap<String, CommandLine>();
             private final Map<String, OptionSpec> optionsByNameMap = new LinkedHashMap<String, OptionSpec>();
             private final Map<Character, OptionSpec> posixOptionsByKeyMap = new LinkedHashMap<Character, OptionSpec>();
@@ -4814,11 +4892,27 @@
              * @see Command#helpCommand() */
             public boolean helpCommand() { return (isHelpCommand == null) ? DEFAULT_IS_HELP_COMMAND : isHelpCommand; }
 
-            public int exitCodeOnSuccess() { return exitCodeOnSuccess == null ? DEFAULT_EXIT_CODE_OK : exitCodeOnSuccess; }
-            public int exitCodeOnUsageHelp() { return exitCodeOnUsageHelp == null ? DEFAULT_EXIT_CODE_OK : exitCodeOnUsageHelp; }
-            public int exitCodeOnVersionHelp() { return exitCodeOnVersionHelp == null ? DEFAULT_EXIT_CODE_OK : exitCodeOnVersionHelp; }
-            public int exitCodeOnInvalidInput() { return exitCodeOnInvalidInput == null ? DEFAULT_EXIT_CODE_USAGE : exitCodeOnInvalidInput; }
-            public int exitCodeOnExecutionException() { return exitCodeOnExecutionException == null ? DEFAULT_EXIT_CODE_SOFTWARE : exitCodeOnExecutionException; }
+            /** Returns exit code for successful termination. {@value picocli.CommandLine.ExitCode#OK} by default, may be set programmatically or via the {@link Command#exitCodeOnSuccess() exitCodeOnSuccess} annotation.
+             * @see #execute(String...)
+             * @since 4.0 */
+            public int exitCodeOnSuccess() { return exitCodeOnSuccess == null ? ExitCode.OK : exitCodeOnSuccess; }
+            /** Returns exit code for successful termination after printing usage help on user request. {@value picocli.CommandLine.ExitCode#OK} by default, may be set programmatically or via the {@link Command#exitCodeOnVersionHelp() exitCodeOnVersionHelp} annotation.
+             * @see #execute(String...)
+             * @since 4.0 */
+            public int exitCodeOnUsageHelp() { return exitCodeOnUsageHelp == null ? ExitCode.OK : exitCodeOnUsageHelp; }
+            /** Returns exit code for successful termination after printing version help on user request. {@value picocli.CommandLine.ExitCode#OK} by default, may be set programmatically or via the {@link Command#exitCodeOnUsageHelp() exitCodeOnUsageHelp} annotation.
+             * @see #execute(String...)
+             * @since 4.0 */
+            public int exitCodeOnVersionHelp() { return exitCodeOnVersionHelp == null ? ExitCode.OK : exitCodeOnVersionHelp; }
+            /** Returns exit code for command line usage error. {@value picocli.CommandLine.ExitCode#USAGE} by default, may be set programmatically or via the {@link Command#exitCodeOnInvalidInput() exitCodeOnInvalidInput} annotation.
+             * @see #execute(String...)
+             * @since 4.0 */
+            public int exitCodeOnInvalidInput() { return exitCodeOnInvalidInput == null ? ExitCode.USAGE : exitCodeOnInvalidInput; }
+            /** Returns exit code signifying that an exception occurred when invoking the Runnable, Callable or Method user object of a command.
+             * {@value picocli.CommandLine.ExitCode#SOFTWARE} by default, may be set programmatically or via the {@link Command#exitCodeOnExecutionException() exitCodeOnExecutionException} annotation.
+             * @see #execute(String...)
+             * @since 4.0 */
+            public int exitCodeOnExecutionException() { return exitCodeOnExecutionException == null ? ExitCode.SOFTWARE : exitCodeOnExecutionException; }
 
             /** Returns {@code true} if the standard help options have been mixed in with this command, {@code false} otherwise. */
             public boolean mixinStandardHelpOptions() { return mixins.containsKey(AutoHelpMixin.KEY); }
@@ -4864,10 +4958,26 @@
              * @see Command#helpCommand() */
             public CommandSpec helpCommand(boolean newValue) {isHelpCommand = newValue; return this;}
 
+            /** Sets exit code for successful termination. {@value picocli.CommandLine.ExitCode#OK} by default.
+             * @see #execute(String...)
+             * @since 4.0 */
             public CommandSpec exitCodeOnSuccess(int newValue) { exitCodeOnSuccess = newValue; return this; }
+            /** Sets exit code for successful termination after printing usage help on user request. {@value picocli.CommandLine.ExitCode#OK} by default.
+             * @see #execute(String...)
+             * @since 4.0 */
             public CommandSpec exitCodeOnUsageHelp(int newValue) { exitCodeOnUsageHelp = newValue; return this; }
+            /** Sets exit code for successful termination after printing version help on user request. {@value picocli.CommandLine.ExitCode#OK} by default.
+             * @see #execute(String...)
+             * @since 4.0 */
             public CommandSpec exitCodeOnVersionHelp(int newValue) { exitCodeOnVersionHelp = newValue; return this; }
+            /** Sets exit code for command line usage error. {@value picocli.CommandLine.ExitCode#USAGE} by default.
+             * @see #execute(String...)
+             * @since 4.0 */
             public CommandSpec exitCodeOnInvalidInput(int newValue) { exitCodeOnInvalidInput = newValue; return this; }
+            /** Sets exit code signifying that an exception occurred when invoking the Runnable, Callable or Method user object of a command.
+             * {@value picocli.CommandLine.ExitCode#SOFTWARE} by default.
+             * @see #execute(String...)
+             * @since 4.0 */
             public CommandSpec exitCodeOnExecutionException(int newValue) { exitCodeOnExecutionException = newValue; return this; }
 
             /** Sets whether the standard help options should be mixed in with this command.
@@ -4935,11 +5045,11 @@
             void initDefaultValueProvider(Class<? extends IDefaultValueProvider> value, IFactory factory) {
                 if (initializable(defaultValueProvider, value, NoDefaultProvider.class)) { defaultValueProvider = (DefaultFactory.createDefaultValueProvider(factory, value)); }
             }
-            void initExitCodeOnSuccess(int exitCode)            { if (initializable(exitCodeOnSuccess, exitCode, DEFAULT_EXIT_CODE_OK)) { exitCodeOnSuccess = exitCode; } }
-            void initExitCodeOnUsageHelp(int exitCode)          { if (initializable(exitCodeOnUsageHelp, exitCode, DEFAULT_EXIT_CODE_OK)) { exitCodeOnUsageHelp = exitCode; } }
-            void initExitCodeOnVersionHelp(int exitCode)        { if (initializable(exitCodeOnVersionHelp, exitCode, DEFAULT_EXIT_CODE_OK)) { exitCodeOnVersionHelp = exitCode; } }
-            void initExitCodeOnInvalidInput(int exitCode)       { if (initializable(exitCodeOnInvalidInput, exitCode, DEFAULT_EXIT_CODE_USAGE)) { exitCodeOnInvalidInput = exitCode; } }
-            void initExitCodeOnExecutionException(int exitCode) { if (initializable(exitCodeOnExecutionException, exitCode, DEFAULT_EXIT_CODE_SOFTWARE)) { exitCodeOnExecutionException = exitCode; } }
+            void initExitCodeOnSuccess(int exitCode)            { if (initializable(exitCodeOnSuccess, exitCode, ExitCode.OK)) { exitCodeOnSuccess = exitCode; } }
+            void initExitCodeOnUsageHelp(int exitCode)          { if (initializable(exitCodeOnUsageHelp, exitCode, ExitCode.OK)) { exitCodeOnUsageHelp = exitCode; } }
+            void initExitCodeOnVersionHelp(int exitCode)        { if (initializable(exitCodeOnVersionHelp, exitCode, ExitCode.OK)) { exitCodeOnVersionHelp = exitCode; } }
+            void initExitCodeOnInvalidInput(int exitCode)       { if (initializable(exitCodeOnInvalidInput, exitCode, ExitCode.USAGE)) { exitCodeOnInvalidInput = exitCode; } }
+            void initExitCodeOnExecutionException(int exitCode) { if (initializable(exitCodeOnExecutionException, exitCode, ExitCode.SOFTWARE)) { exitCodeOnExecutionException = exitCode; } }
             void updateName(String value)               { if (isNonDefault(value, DEFAULT_COMMAND_NAME))                 {name = value;} }
             void updateHelpCommand(boolean value)       { if (isNonDefault(value, DEFAULT_IS_HELP_COMMAND))              {isHelpCommand = value;} }
             void updateAddMethodSubcommands(boolean value) { if (isNonDefault(value, DEFAULT_IS_ADD_METHOD_SUBCOMMANDS)) {isAddMethodSubcommands = value;} }
@@ -4947,11 +5057,11 @@
             void updateVersionProvider(Class<? extends IVersionProvider> value, IFactory factory) {
                 if (isNonDefault(value, NoVersionProvider.class)) { versionProvider = (DefaultFactory.createVersionProvider(factory, value)); }
             }
-            void updateExitCodeOnSuccess(int exitCode)            { if (isNonDefault(exitCode, DEFAULT_EXIT_CODE_OK)) { exitCodeOnSuccess = exitCode; } }
-            void updateExitCodeOnUsageHelp(int exitCode)          { if (isNonDefault(exitCode, DEFAULT_EXIT_CODE_OK)) { exitCodeOnUsageHelp = exitCode; } }
-            void updateExitCodeOnVersionHelp(int exitCode)        { if (isNonDefault(exitCode, DEFAULT_EXIT_CODE_OK)) { exitCodeOnVersionHelp = exitCode; } }
-            void updateExitCodeOnInvalidInput(int exitCode)       { if (isNonDefault(exitCode, DEFAULT_EXIT_CODE_USAGE)) { exitCodeOnInvalidInput = exitCode; } }
-            void updateExitCodeOnExecutionException(int exitCode) { if (isNonDefault(exitCode, DEFAULT_EXIT_CODE_SOFTWARE)) { exitCodeOnExecutionException = exitCode; } }
+            void updateExitCodeOnSuccess(int exitCode)            { if (isNonDefault(exitCode, ExitCode.OK))       { exitCodeOnSuccess = exitCode; } }
+            void updateExitCodeOnUsageHelp(int exitCode)          { if (isNonDefault(exitCode, ExitCode.OK))       { exitCodeOnUsageHelp = exitCode; } }
+            void updateExitCodeOnVersionHelp(int exitCode)        { if (isNonDefault(exitCode, ExitCode.OK))       { exitCodeOnVersionHelp = exitCode; } }
+            void updateExitCodeOnInvalidInput(int exitCode)       { if (isNonDefault(exitCode, ExitCode.USAGE))    { exitCodeOnInvalidInput = exitCode; } }
+            void updateExitCodeOnExecutionException(int exitCode) { if (isNonDefault(exitCode, ExitCode.SOFTWARE)) { exitCodeOnExecutionException = exitCode; } }
 
             /** Returns the option with the specified short name, or {@code null} if no option with that name is defined for this command. */
             public OptionSpec findOption(char shortName) { return findOption(shortName, options()); }
@@ -8981,7 +9091,7 @@
          * <p>
          * The {@code ParseResult} may have more than one {@code GroupMatchContainer} for an {@code ArgGroupSpec}, when the
          * group was matched more often than its maximum {@linkplain ArgGroup#multiplicity() multiplicity}.
-         * This is not necessarily a problem: the parser will add a match to the {@linkplain GroupMatchContainer#parentContainer() parent matched group}
+         * This is not necessarily a problem: the parser will add a match to the parent matched group
          * until the maximum multiplicity of the parent group is exceeded, in which case parser will add a match to the parent's parent group, etc.
          * </p><p>
          * Ultimately, as long as the {@link ParseResult#getGroupMatches()} method does not return more than one match, the maximum number of elements is not exceeded.
@@ -13428,7 +13538,7 @@
         public boolean isUnknownOption() { return isUnknownOption(unmatched, getCommandLine()); }
         /** Returns {@code true} and prints suggested solutions to the specified stream if such solutions exist, otherwise returns {@code false}.
          * @since 3.3.0 */
-        public boolean printSuggestions(PrintStream out) { return printSuggestions(new PrintWriter(out)); }
+        public boolean printSuggestions(PrintStream out) { return printSuggestions(new PrintWriter(out, true)); }
         /** Returns {@code true} and prints suggested solutions to the specified stream if such solutions exist, otherwise returns {@code false}.
          * @since 4.0 */
         public boolean printSuggestions(PrintWriter writer) {
```