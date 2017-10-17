```
Index: src/main/java/picocli/CommandLine.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/main/java/picocli/CommandLine.java	(revision )
+++ src/main/java/picocli/CommandLine.java	(revision )
@@ -78,7 +78,8 @@
  * </p><h2>Example</h2>
  * <pre>import static picocli.CommandLine.*;
  *
- * &#064;Command(header = "Encrypt FILE(s), or standard input, to standard output or to the output file.")
+ * &#064;Command(header = "Encrypt FILE(s), or standard input, to standard output or to the output file.",
+ *          version = "v1.2.3")
  * public class Encrypt {
  *
  *     &#064;Parameters(type = File.class, description = "Any number of input files")
@@ -90,24 +91,26 @@
  *     &#064;Option(names = { "-v", "--verbose"}, description = "Verbosely list files processed")
  *     private boolean verbose;
  *
- *     &#064;Option(names = { "-h", "--help", "-?", "-help"}, help = true, description = "Display this help and exit")
+ *     &#064;Option(names = { "-h", "--help", "-?", "-help"}, usageHelp = true, description = "Display this help and exit")
  *     private boolean help;
+ *
+ *     &#064;Option(names = { "-V", "--version"}, versionHelp = true, description = "Display version info and exit")
+ *     private boolean versionHelp;
  * }
  * </pre>
  * <p>
  * Use {@code CommandLine} to initialize a domain object as follows:
  * </p><pre>
  * public static void main(String... args) {
+ *     Encrypt encrypt = new Encrypt();
  *     try {
- *         Encrypt encrypt = CommandLine.populateCommand(new Encrypt(), args);
- *         if (encrypt.help) {
- *             CommandLine.usage(encrypt, System.out);
- *         } else {
+ *         List&lt;CommandLine&gt; parsedCommands = new CommandLine(encrypt).parse(args);
+ *         if (!CommandLine.printHelpIfRequested(parsedCommands, System.err, Help.Ansi.AUTO)) {
  *             runProgram(encrypt);
  *         }
  *     } catch (ParameterException ex) { // command line arguments could not be parsed
  *         System.err.println(ex.getMessage());
- *         CommandLine.usage(new Encrypt(), System.err);
+ *         ex.getCommandLine().usage(System.err);
  *     }
  * }
  * </pre><p>
@@ -145,7 +148,7 @@
      * When the {@link #parse(String...)} method is called, fields of the specified object that are annotated
      * with {@code @Option} or {@code @Parameters} will be initialized based on command line arguments.
      * @param command the object to initialize from the command line arguments
-     * @throws IllegalArgumentException if the specified command object does not have a {@link Command}, {@link Option} or {@link Parameters} annotation
+     * @throws InitializationException if the specified command object does not have a {@link Command}, {@link Option} or {@link Parameters} annotation
      */
     public CommandLine(Object command) {
         interpreter = new Interpreter(command);
@@ -216,8 +219,8 @@
         return parent;
     }
 
-    /**
-     * Returns the annotated object that this {@code CommandLine} instance was constructed with.
+    /** Returns the annotated object that this {@code CommandLine} instance was constructed with.
+     * @param <T> the type of the variable that the return value is being assigned to
      * @return the annotated object that this {@code CommandLine} instance was constructed with
      * @since 0.9.7
      */
@@ -226,11 +229,13 @@
     }
 
     /** Returns {@code true} if an option annotated with {@link Option#usageHelp()} was specified on the command line.
-     * @return whether the parser encountered an option annotated with {@link Option#usageHelp()}  */
+     * @return whether the parser encountered an option annotated with {@link Option#usageHelp()}.
+     * @since 0.9.8 */
     public boolean isUsageHelpRequested() { return usageHelpRequested; }
 
     /** Returns {@code true} if an option annotated with {@link Option#versionHelp()} was specified on the command line.
-     * @return whether the parser encountered an option annotated with {@link Option#versionHelp()}  */
+     * @return whether the parser encountered an option annotated with {@link Option#versionHelp()}.
+     * @since 0.9.8 */
     public boolean isVersionHelpRequested() { return versionHelpRequested; }
 
     /** Returns whether options for single-value fields can be specified multiple times on the command line.
@@ -314,7 +319,7 @@
      * @param args the command line arguments to parse
      * @param <T> the type of the annotated object
      * @return the specified annotated object
-     * @throws IllegalArgumentException if the specified command object does not have a {@link Command}, {@link Option} or {@link Parameters} annotation
+     * @throws InitializationException if the specified command object does not have a {@link Command}, {@link Option} or {@link Parameters} annotation
      * @throws ParameterException if the specified command line arguments are invalid
      * @since 0.9.7
      */
@@ -324,67 +329,296 @@
         return command;
     }
 
-    /**
+    /** Parses the specified command line arguments and returns a list of {@code CommandLine} objects representing the
+     * top-level command and any subcommands (if any) that were recognized and initialized during the parsing process.
      * <p>
-     * Initializes the annotated object that this {@code CommandLine} was constructed with as well as
-     * possibly any registered commands, based on the specified command line arguments,
-     * and returns a list of all commands and subcommands that were initialized by this method.
+     * If parsing succeeds, the first element in the returned list is always {@code this CommandLine} object. The
+     * returned list may contain more elements if subcommands were {@linkplain #addSubcommand(String, Object) registered}
+     * and these subcommands were initialized by matching command line arguments. If parsing fails, a
+     * {@link ParameterException} is thrown.
      * </p>
      *
      * @param args the command line arguments to parse
-     * @return a list with all commands and subcommands initialized by this method
+     * @return a list with the top-level command and any subcommands initialized by this method
      * @throws ParameterException if the specified command line arguments are invalid; use
      *      {@link ParameterException#getCommandLine()} to get the command or subcommand whose user input was invalid
      */
     public List<CommandLine> parse(String... args) {
         return interpreter.parse(args);
     }
-    public static interface IParseResultHandler<T> {
-        T handle(List<CommandLine> parsedCommands, PrintStream out, Help.Ansi ansi) throws Exception;
+    /**
+     * Represents a function that can process a List of {@code CommandLine} objects resulting from successfully
+     * {@linkplain #parse(String...) parsing} the command line arguments. This is a
+     * <a href="https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html">functional interface</a>
+     * whose functional method is {@link #handleParseResult(List, PrintStream, CommandLine.Help.Ansi)}.
+     * @see RunAll
+     * @see RunLast
+     * @since 2.0 */
+    public static interface IParseResultHandler {
+        /** Processes a List of {@code CommandLine} objects resulting from successfully
+         * {@linkplain #parse(String...) parsing} the command line arguments and optionally returns a list of results.
+         * @param parsedCommands the {@code CommandLine} objects that resulted from successfully parsing the command line arguments
+         * @param out the {@code PrintStream} to print help to if requested
+         * @param ansi for printing help messages using ANSI styles and colors
+         * @return a list of results, or an empty list if there are no results
+         * @throws ExecutionException if a problem occurred while processing the parse results; use
+         *      {@link ExecutionException#getCommandLine()} to get the command or subcommand where processing failed
+         */
+        List<Object> handleParseResult(List<CommandLine> parsedCommands, PrintStream out, Help.Ansi ansi) throws ExecutionException;
     }
-    public static interface IExceptionHandler<T> {
-        T handleException(Exception ex, CommandLine commandLine, PrintStream out, Help.Ansi ansi, String... args);
+    /**
+     * Represents a function that can handle a {@code ParameterException} that occurred while
+     * {@linkplain #parse(String...) parsing} the command line arguments. This is a
+     * <a href="https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html">functional interface</a>
+     * whose functional method is {@link #handleException(CommandLine.ParameterException, PrintStream, CommandLine.Help.Ansi, String...)}.
+     * @see DefaultExceptionHandler
+     * @since 2.0 */
+    public static interface IExceptionHandler {
+        /** Handles a {@code ParameterException} that occurred while {@linkplain #parse(String...) parsing} the command
+         * line arguments and optionally returns a list of results.
+         * @param ex the ParameterException describing the problem that occurred while parsing the command line arguments,
+         *           and the CommandLine representing the command or subcommand whose input was invalid
+         * @param out the {@code PrintStream} to print help to if requested
+         * @param ansi for printing help messages using ANSI styles and colors
+         * @param args the command line arguments that could not be parsed
+         * @return a list of results, or an empty list if there are no results
+         */
+        List<Object> handleException(ParameterException ex, PrintStream out, Help.Ansi ansi, String... args);
     }
-    public static class DefaultExceptionHandler<T> implements IExceptionHandler<T> {
+    /**
+     * Default exception handler that prints the exception message to the specified {@code PrintStream}, followed by the
+     * usage message for the command or subcommand whose input was invalid.
+     * @since 2.0 */
+    public static class DefaultExceptionHandler implements IExceptionHandler {
         @Override
-        public T handleException(Exception ex, CommandLine commandLine, PrintStream out, Help.Ansi ansi, String... args) {
+        public List<Object> handleException(ParameterException ex, PrintStream out, Help.Ansi ansi, String... args) {
             out.println(ex.getMessage());
-            commandLine.usage(out, ansi);
-            return null;
+            ex.getCommandLine().usage(out, ansi);
+            return Collections.emptyList();
         }
     }
-    public static class RunLast<T> implements IParseResultHandler<T> {
-        public T handle(List<CommandLine> parsedCommands, PrintStream out, Help.Ansi ansi) throws Exception {
-            for (CommandLine parsed : parsedCommands) {
-                if (parsed.isUsageHelpRequested()) {
-                    parsed.usage(out, ansi);
-                    return null;
-                } else if (parsed.isVersionHelpRequested()) {
-                    parsed.printVersionHelp(out, ansi);
-                    return null;
-                }
+    /**
+     * Helper method that may be useful when processing the list of {@code CommandLine} objects that result from successfully
+     * {@linkplain #parse(String...) parsing} command line arguments. This method prints out
+     * {@linkplain #usage(PrintStream, Help.Ansi) usage help} if {@linkplain #isUsageHelpRequested() requested}
+     * or {@linkplain #printVersionHelp(PrintStream, Help.Ansi) version help} if {@linkplain #isVersionHelpRequested() requested}
+     * and returns {@code true}. Otherwise, if none of the specified {@code CommandLine} objects have help requested,
+     * this method returns {@code false}.
+     * @param parsedCommands the list of {@code CommandLine} objects to check if help was requested
+     * @param out the {@code PrintStream} to print help to if requested
+     * @param ansi for printing help messages using ANSI styles and colors
+     * @return {@code true} if help was printed, {@code false} otherwise
+     * @since 2.0 */
+    public static boolean printHelpIfRequested(List<CommandLine> parsedCommands, PrintStream out, Help.Ansi ansi) {
+        for (CommandLine parsed : parsedCommands) {
+            if (parsed.isUsageHelpRequested()) {
+                parsed.usage(out, ansi);
+                return true;
+            } else if (parsed.isVersionHelpRequested()) {
+                parsed.printVersionHelp(out, ansi);
+                return true;
+            }
+        }
+        return false;
+    }
+    private static Object execute(CommandLine parsed) {
+        Object command = parsed.getCommand();
+        if (command instanceof Runnable) {
+            try {
+                ((Runnable) command).run();
+                return null;
+            } catch (Exception ex) {
+                throw new ExecutionException(parsed, "Error while running command (" + command + ")", ex);
+            }
+        } else if (command instanceof Callable) {
+            try {
+                return ((Callable<Object>) command).call();
+            } catch (Exception ex) {
+                throw new ExecutionException(parsed, "Error while calling command (" + command + ")", ex);
             }
-            Object last = parsedCommands.get(parsedCommands.size() - 1).getCommand();
-            if (last instanceof Runnable) {
-                ((Runnable) last).run();
+        }
+        throw new ExecutionException(parsed, "Parsed command (" + command + ") is not Runnable or Callable");
+    }
+    /**
+     * Command line parse result handler that prints help if requested, and otherwise executes the top-level
+     * {@code Runnable} or {@code Callable} command.
+     * @since 2.0 */
+    public static class RunFirst implements IParseResultHandler {
+        /** Prints help if requested, and otherwise executes the top-level {@code Runnable} or {@code Callable} command.
+         * If the top-level command does not implement either {@code Runnable} or {@code Callable}, a {@code ExecutionException}
+         * is thrown detailing the problem and capturing the offending {@code CommandLine} object.
+         *
+         * @param parsedCommands the {@code CommandLine} objects that resulted from successfully parsing the command line arguments
+         * @param out the {@code PrintStream} to print help to if requested
+         * @param ansi for printing help messages using ANSI styles and colors
+         * @return an empty list if help was requested, or a list containing a single element: the result of calling the
+         *      {@code Callable}, or a {@code null} element if the top-level command was a {@code Runnable}
+         * @throws ExecutionException if a problem occurred while processing the parse results; use
+         *      {@link ExecutionException#getCommandLine()} to get the command or subcommand where processing failed
+         */
+        public List<Object> handleParseResult(List<CommandLine> parsedCommands, PrintStream out, Help.Ansi ansi) {
+            if (printHelpIfRequested(parsedCommands, out, ansi)) { return Collections.emptyList(); }
+            return Arrays.asList(execute(parsedCommands.get(0)));
+        }
+    }
+    /**
+     * Command line parse result handler that prints help if requested, and otherwise executes the most specific
+     * {@code Runnable} or {@code Callable} subcommand.
+     * @since 2.0 */
+    public static class RunLast implements IParseResultHandler {
+        /** Prints help if requested, and otherwise executes the most specific {@code Runnable} or {@code Callable} subcommand.
+         * If the last (sub)command does not implement either {@code Runnable} or {@code Callable}, a {@code ExecutionException}
+         * is thrown detailing the problem and capturing the offending {@code CommandLine} object.
+         *
+         * @param parsedCommands the {@code CommandLine} objects that resulted from successfully parsing the command line arguments
+         * @param out the {@code PrintStream} to print help to if requested
+         * @param ansi for printing help messages using ANSI styles and colors
+         * @return an empty list if help was requested, or a list containing a single element: the result of calling the
+         *      {@code Callable}, or a {@code null} element if the last (sub)command was a {@code Runnable}
+         * @throws ExecutionException if a problem occurred while processing the parse results; use
+         *      {@link ExecutionException#getCommandLine()} to get the command or subcommand where processing failed
+         */
+        public List<Object> handleParseResult(List<CommandLine> parsedCommands, PrintStream out, Help.Ansi ansi) {
+            if (printHelpIfRequested(parsedCommands, out, ansi)) { return Collections.emptyList(); }
+            CommandLine last = parsedCommands.get(parsedCommands.size() - 1);
+            return Arrays.asList(execute(last));
+        }
+    }
+    /**
+     * Command line parse result handler that prints help if requested, and otherwise executes the top-level command and
+     * all subcommands as {@code Runnable} or {@code Callable}.
+     * @since 2.0 */
+    public static class RunAll implements IParseResultHandler {
+        /** Prints help if requested, and otherwise executes the top-level command and all subcommands as {@code Runnable}
+         * or {@code Callable}. If any of the {@code CommandLine} commands does not implement either
+         * {@code Runnable} or {@code Callable}, a {@code ExecutionException}
+         * is thrown detailing the problem and capturing the offending {@code CommandLine} object.
+         *
+         * @param parsedCommands the {@code CommandLine} objects that resulted from successfully parsing the command line arguments
+         * @param out the {@code PrintStream} to print help to if requested
+         * @param ansi for printing help messages using ANSI styles and colors
+         * @return an empty list if help was requested, or a list containing the result of executing all commands:
+         *      the return values from calling the {@code Callable} commands, {@code null} elements for commands that implement {@code Runnable}
+         * @throws ExecutionException if a problem occurred while processing the parse results; use
+         *      {@link ExecutionException#getCommandLine()} to get the command or subcommand where processing failed
+         */
+        public List<Object> handleParseResult(List<CommandLine> parsedCommands, PrintStream out, Help.Ansi ansi) {
+            if (printHelpIfRequested(parsedCommands, out, ansi)) {
                 return null;
-            } else if (last instanceof Callable) {
-                return ((Callable<T>) last).call();
-            } else {
-                throw new IllegalArgumentException("Last subcommand (" + last + ") is not Runnable or Callable");
             }
+            List<Object> result = new ArrayList<Object>();
+            for (CommandLine parsed : parsedCommands) {
+                result.add(execute(parsed));
+            }
+            return result;
         }
     }
-    public <T> T parseWithHandler(IParseResultHandler<T> handler, PrintStream out, String... args) {
-        return parseWithHandlers(handler, out, Help.Ansi.AUTO, new DefaultExceptionHandler<T>(), args);
+    /**
+     * Returns the result of calling {@link #parseWithHandlers(IParseResultHandler, PrintStream, Help.Ansi, IExceptionHandler, String...)}
+     * with the specified parse result handler and {@code PrintStream}, {@code Help.Ansi.AUTO} and a new {@link DefaultExceptionHandler}
+     * and the specified command line arguments.
+     * <p>
+     * This is a convenience method intended to offer the same ease of use as the {@link #run(Runnable, PrintStream, Help.Ansi, String...) run}
+     * and {@link #call(Callable, PrintStream, Help.Ansi, String...) call} methods, but with more flexibility and better
+     * support for nested subcommands. For example, this single line of code can replace 15-20 lines of previous code:
+     * </p>
+     * <pre>
+     * CommandLine cmd = new CommandLine(new TopLevelCommand());
+     * List&lt;Object&gt; results = cmd.parseWithHandler(new RunLast(), System.err, args);
+     * return results;
+     * </pre>
+     * <p>Without this convenience method, client code would look like this:</p>
+     * <pre>
+     * CommandLine cmd = new CommandLine(new TopLevelCommand());
+     * try {
+     *     List&lt;CommandLine&gt; parsedCommands = cmd.parse(args);
+     *     if (CommandLine.printHelpIfRequested(parsedCommands, System.err, Help.Ansi.AUTO)) { return; }
+     *     CommandLine last = parsedCommands.get(parsedCommands.size() - 1);
+     *     Object command = last.getCommand();
+     *     if (command instanceof Runnable) {
+     *         try { ((Runnable) command).run(); } catch (Exception ex) { throw new ExecutionException(last, "Error in runnable " + command, ex); }
+     *     } else if (command instanceof Callable) {
+     *         Object result;
+     *         try { result = ((Callable) command).call(); } catch (Exception ex) { throw new ExecutionException(last, "Error in callable " + command, ex); }
+     *         // ...do something with result
+     *     } else {
+     *         throw new ExecutionException(last, "Parsed command (" + command + ") is not Runnable or Callable");
+     *     }
+     * } catch (ParameterException invalidUserInput) {
+     *     // DefaultExceptionHandler prints the error and usage help
+     *     System.err.println(invalidUserInput.getMessage());
+     *     invalidUserInput.getCommandLine().usage(System.err);
+     * }
+     * </pre>
+     * @param handler the function that will process the result of successfully parsing the command line arguments
+     * @param out the {@code PrintStream} to print help to if requested
+     * @param args the command line arguments
+     * @return a list of results, or an empty list if there are no results
+     * @throws ExecutionException if the command line arguments were parsed successfully but a problem occurred while processing the
+     *      parse results; use {@link ExecutionException#getCommandLine()} to get the command or subcommand where processing failed
+     * @see RunLast
+     * @see RunAll
+     * @since 2.0 */
+    public List<Object> parseWithHandler(IParseResultHandler handler, PrintStream out, String... args) {
+        return parseWithHandlers(handler, out, Help.Ansi.AUTO, new DefaultExceptionHandler(), args);
     }
-
-    public <T> T parseWithHandlers(IParseResultHandler<T> handler, PrintStream out, Help.Ansi ansi, IExceptionHandler<T> exceptionHandler, String... args) {
+    /**
+     * Tries to {@linkplain #parse(String...) parse} the specified command line arguments, and if successful, delegates
+     * to the specified {@linkplain IParseResultHandler handler} to process the parse result {@code CommandLine} objects.
+     * If the command line arguments were invalid, the {@code ParameterException} thrown from the {@code parse} method
+     * is caught and the specified {@link IExceptionHandler} is invoked.
+     * <p>
+     * This is a convenience method intended to offer the same ease of use as the {@link #run(Runnable, PrintStream, Help.Ansi, String...) run}
+     * and {@link #call(Callable, PrintStream, Help.Ansi, String...) call} methods, but with more flexibility and better
+     * support for nested subcommands. For example, this single line of code can replace 15-20 lines of previous code:
+     * </p>
+     * <pre>
+     * CommandLine cmd = new CommandLine(new TopLevelCommand());
+     * List&lt;Object&gt; results = cmd.parseWithHandlers(new RunLast(), System.err, Help.Ansi.AUTO, new DefaultExceptionHandler(), args);
+     * return results;
+     * </pre>
+     * <p>Without this convenience method, client code would look like this:</p>
+     * <pre>
+     * CommandLine cmd = new CommandLine(new TopLevelCommand());
+     * try {
+     *     List&lt;CommandLine&gt; parsedCommands = cmd.parse(args);
+     *     if (CommandLine.printHelpIfRequested(parsedCommands, System.err, Help.Ansi.AUTO)) { return; }
+     *     CommandLine last = parsedCommands.get(parsedCommands.size() - 1);
+     *     Object command = last.getCommand();
+     *     if (command instanceof Runnable) {
+     *         try { ((Runnable) command).run(); } catch (Exception ex) { throw new ExecutionException(last, "Error in runnable " + command, ex); }
+     *     } else if (command instanceof Callable) {
+     *         Object result;
+     *         try { result = ((Callable) command).call(); } catch (Exception ex) { throw new ExecutionException(last, "Error in callable " + command, ex); }
+     *         // ...do something with result
+     *     } else {
+     *         throw new ExecutionException(last, "Parsed command (" + command + ") is not Runnable or Callable");
+     *     }
+     * } catch (ParameterException invalidUserInput) {
+     *     // DefaultExceptionHandler prints the error and usage help
+     *     System.err.println(invalidUserInput.getMessage());
+     *     invalidUserInput.getCommandLine().usage(System.err);
+     * }
+     * </pre>
+     *
+     * @param handler the function that will process the result of successfully parsing the command line arguments
+     * @param out the {@code PrintStream} to print help to if requested
+     * @param ansi for printing help messages using ANSI styles and colors
+     * @param exceptionHandler the function that can handle the {@code ParameterException} thrown when the command line arguments are invalid
+     * @param args the command line arguments
+     * @return a list of results produced by the {@code IParseResultHandler} or the {@code IExceptionHandler}, or an empty list if there are no results
+     * @throws ExecutionException if the command line arguments were parsed successfully but a problem occurred while processing the parse
+     *      result {@code CommandLine} objects; use {@link ExecutionException#getCommandLine()} to get the command or subcommand where processing failed
+     * @see RunLast
+     * @see RunAll
+     * @see DefaultExceptionHandler
+     * @since 2.0 */
+    public List<Object> parseWithHandlers(IParseResultHandler handler, PrintStream out, Help.Ansi ansi, IExceptionHandler exceptionHandler, String... args) {
         try {
             List<CommandLine> result = parse(args);
-            return handler.handle(result, out, ansi);
-        } catch (Exception ex) {
-            return exceptionHandler.handleException(ex, this, out, ansi, args);
+            return handler.handleParseResult(result, out, ansi);
+        } catch (ParameterException ex) {
+            return exceptionHandler.handleException(ex, out, ansi, args);
         }
     }
     /**
@@ -543,17 +777,22 @@
 
     /**
      * Delegates to {@link #call(Callable, PrintStream, Help.Ansi, String...)} with {@link Help.Ansi#AUTO}.
-     * @param callable the command to call when {@linkplain #populateCommand(Object, String...) parsing} succeeds.
+     * <p>
+     * From picocli v2.0, this method prints usage help or version help if {@linkplain #printHelpIfRequested(List, PrintStream, Help.Ansi) requested},
+     * and any exceptions thrown by the {@code Callable} are caught and rethrown wrapped in an {@code ExecutionException}.
+     * </p>
+     * @param callable the command to call when {@linkplain #parse(String...) parsing} succeeds.
      * @param out the printStream to print to
      * @param args the command line arguments to parse
-     * @param <C> the annotated object must implement Runnable
-     * @param <T> the return type of the Callable
+     * @param <C> the annotated object must implement Callable
+     * @param <T> the return type of the most specific command (must implement {@code Callable})
      * @see #call(Callable, PrintStream, Help.Ansi, String...)
-     * @throws IllegalArgumentException if the specified command object does not have a {@link Command}, {@link Option} or {@link Parameters} annotation
-     * @throws Exception if the Callable throws an exception
+     * @throws InitializationException if the specified command object does not have a {@link Command}, {@link Option} or {@link Parameters} annotation
+     * @throws ExecutionException if the Callable throws an exception
      * @return {@code null} if an error occurred while parsing the command line options, otherwise returns the result of calling the Callable
+     * @see #parseWithHandlers(IParseResultHandler, PrintStream, Help.Ansi, IExceptionHandler, String...)
      */
-    public static <C extends Callable<T>, T> T call(C callable, PrintStream out, String... args) throws Exception {
+    public static <C extends Callable<T>, T> T call(C callable, PrintStream out, String... args) {
         return call(callable, out, Help.Ansi.AUTO, args);
     }
     /**
@@ -561,39 +800,62 @@
      * The annotated object needs to implement {@link Callable}. Calling this method is equivalent to:
      * <pre>
      * CommandLine cmd = new CommandLine(callable);
+     * List&lt;CommandLine&gt; parsedCommands;
      * try {
-     *     cmd.parse(args);
-     * } catch (Exception ex) {
+     *     parsedCommands = cmd.parse(args);
+     * } catch (ParameterException ex) {
      *     out.println(ex.getMessage());
      *     cmd.usage(out, ansi);
      *     return null;
      * }
-     * return callable.call();
+     * if (CommandLine.printHelpIfRequested(parsedCommands, out, ansi)) {
+     *     return null;
+     * }
+     * try {
+     *     return callable.call();
+     * } catch (Exception ex) {
+     *     throw new ExecutionException(cmd, "Error calling " + callable, ex);
+     * }
      * </pre>
-     * Note that this method is not suitable for commands with subcommands.
-     * @param callable the command to call when {@linkplain #populateCommand(Object, String...) parsing} succeeds.
+     * <p>
+     * If the specified Callable command has subcommands, they are ignored. This method only calls the top-level command.
+     * Commands with subcommands may be interested in calling the {@link #parseWithHandler(IParseResultHandler, PrintStream, String...) parseWithHandler}
+     * method with a {@link RunLast} or a {@link RunAll} handler.
+     * </p><p>
+     * From picocli v2.0, this method prints usage help or version help if {@linkplain #printHelpIfRequested(List, PrintStream, Help.Ansi) requested},
+     * and any exceptions thrown by the {@code Callable} are caught and rethrown wrapped in an {@code ExecutionException}.
+     * </p>
+     * @param callable the command to call when {@linkplain #parse(String...) parsing} succeeds.
      * @param out the printStream to print to
      * @param ansi whether the usage message should include ANSI escape codes or not
      * @param args the command line arguments to parse
      * @param <C> the annotated object must implement Callable
-     * @param <T> the return type of the Callable
-     * @throws IllegalArgumentException if the specified command object does not have a {@link Command}, {@link Option} or {@link Parameters} annotation
-     * @throws Exception if the Callable throws an exception
-     * @return {@code null} if an error occurred while parsing the command line options, otherwise returns the result of calling the Callable
+     * @param <T> the return type of the specified {@code Callable}
+     * @throws InitializationException if the specified command object does not have a {@link Command}, {@link Option} or {@link Parameters} annotation
+     * @throws ExecutionException if the Callable throws an exception
+     * @return {@code null} if an error occurred while parsing the command line options, or if help was requested and printed. Otherwise returns the result of calling the Callable
+     * @see #parseWithHandlers(IParseResultHandler, PrintStream, Help.Ansi, IExceptionHandler, String...)
      */
-    public static <C extends Callable<T>, T> T call(C callable, PrintStream out, Help.Ansi ansi, String... args) throws Exception {
+    public static <C extends Callable<T>, T> T call(C callable, PrintStream out, Help.Ansi ansi, String... args) {
         CommandLine cmd = new CommandLine(callable); // validate command outside of try-catch
-        return cmd.parseWithHandlers(new RunLast<T>(), out, ansi, new DefaultExceptionHandler<T>(), args);
+        List<Object> results = cmd.parseWithHandlers(new RunFirst(), out, ansi, new DefaultExceptionHandler(), args);
+        return results == null || results.isEmpty() ? null : (T) results.get(0);
     }
 
     /**
      * Delegates to {@link #run(Runnable, PrintStream, Help.Ansi, String...)} with {@link Help.Ansi#AUTO}.
-     * @param runnable the command to run when {@linkplain #populateCommand(Object, String...) parsing} succeeds.
+     * <p>
+     * From picocli v2.0, this method prints usage help or version help if {@linkplain #printHelpIfRequested(List, PrintStream, Help.Ansi) requested},
+     * and any exceptions thrown by the {@code Runnable} are caught and rethrown wrapped in an {@code ExecutionException}.
+     * </p>
+     * @param runnable the command to run when {@linkplain #parse(String...) parsing} succeeds.
      * @param out the printStream to print to
      * @param args the command line arguments to parse
      * @param <R> the annotated object must implement Runnable
      * @see #run(Runnable, PrintStream, Help.Ansi, String...)
-     * @throws IllegalArgumentException if the specified command object does not have a {@link Command}, {@link Option} or {@link Parameters} annotation
+     * @throws InitializationException if the specified command object does not have a {@link Command}, {@link Option} or {@link Parameters} annotation
+     * @throws ExecutionException if the Runnable throws an exception
+     * @see #parseWithHandlers(IParseResultHandler, PrintStream, Help.Ansi, IExceptionHandler, String...)
      */
     public static <R extends Runnable> void run(R runnable, PrintStream out, String... args) {
         run(runnable, out, Help.Ansi.AUTO, args);
@@ -603,26 +865,43 @@
      * The annotated object needs to implement {@link Runnable}. Calling this method is equivalent to:
      * <pre>
      * CommandLine cmd = new CommandLine(runnable);
+     * List&lt;CommandLine&gt; parsedCommands;
      * try {
-     *     cmd.parse(args);
-     * } catch (Exception ex) {
+     *     parsedCommands = cmd.parse(args);
+     * } catch (ParameterException ex) {
      *     out.println(ex.getMessage());
      *     cmd.usage(out, ansi);
-     *     return;
+     *     return null;
      * }
-     * runnable.run();
+     * if (CommandLine.printHelpIfRequested(parsedCommands, out, ansi)) {
+     *     return null;
+     * }
+     * try {
+     *     runnable.run();
+     * } catch (Exception ex) {
+     *     throw new ExecutionException(cmd, "Error running " + runnable, ex);
+     * }
      * </pre>
-     * Note that this method is not suitable for commands with subcommands.
-     * @param runnable the command to run when {@linkplain #populateCommand(Object, String...) parsing} succeeds.
+     * <p>
+     * If the specified Runnable command has subcommands, they are ignored. This method only runs the top-level command.
+     * Commands with subcommands may be interested in calling the {@link #parseWithHandler(IParseResultHandler, PrintStream, String...) parseWithHandler}
+     * method with a {@link RunLast} or a {@link RunAll} handler.
+     * </p><p>
+     * From picocli v2.0, this method prints usage help or version help if {@linkplain #printHelpIfRequested(List, PrintStream, Help.Ansi) requested},
+     * and any exceptions thrown by the {@code Runnable} are caught and rethrown wrapped in an {@code ExecutionException}.
+     * </p>
+     * @param runnable the command to run when {@linkplain #parse(String...) parsing} succeeds.
      * @param out the printStream to print to
      * @param ansi whether the usage message should include ANSI escape codes or not
      * @param args the command line arguments to parse
      * @param <R> the annotated object must implement Runnable
-     * @throws IllegalArgumentException if the specified command object does not have a {@link Command}, {@link Option} or {@link Parameters} annotation
+     * @throws InitializationException if the specified command object does not have a {@link Command}, {@link Option} or {@link Parameters} annotation
+     * @throws ExecutionException if the Runnable throws an exception
+     * @see #parseWithHandlers(IParseResultHandler, PrintStream, Help.Ansi, IExceptionHandler, String...)
      */
     public static <R extends Runnable> void run(R runnable, PrintStream out, Help.Ansi ansi, String... args) {
         CommandLine cmd = new CommandLine(runnable); // validate command outside of try-catch
-        cmd.parseWithHandlers(new RunLast<Void>(), out, ansi, new DefaultExceptionHandler<Void>(), args);
+        cmd.parseWithHandlers(new RunLast(), out, ansi, new DefaultExceptionHandler(), args);
     }
 
     /**
```