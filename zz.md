```
Index: src/main/java/picocli/CommandLine.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/main/java/picocli/CommandLine.java	(revision )
+++ src/main/java/picocli/CommandLine.java	(revision )
@@ -1985,6 +1985,28 @@
         return this;
     }
 
+    /** Returns the ResourceBundle of this command or {@code null} if no resource bundle is set.
+     * @see Command#resourceBundle()
+     * @since 3.6 */
+    public ResourceBundle getResourceBundle() { return getCommandSpec().resourceBundle(); }
+
+    /** Sets the ResourceBundle containing usage help message strings.
+     * <p>The specified bundle will be registered with this {@code CommandLine} and the full hierarchy of its
+     * subcommands and nested sub-subcommands <em>at the moment this method is called</em>. Subcommands added
+     * later will not be impacted. To ensure a setting is applied to all
+     * subcommands, call the setter last, after adding subcommands.</p>
+     * @param bundle the ResourceBundle containing usage help message strings
+     * @return this {@code CommandLine} object, to allow method chaining
+     * @see Command#resourceBundle()
+     * @since 3.6 */
+    public CommandLine setResourceBundle(ResourceBundle bundle) {
+        getCommandSpec().resourceBundle(bundle);
+        for (CommandLine command : getCommandSpec().subcommands().values()) {
+            command.getCommandSpec().resourceBundle(bundle);
+        }
+        return this;
+    }
+
     /** Returns the maximum width of the usage help message. The default is 80.
      * @see UsageMessageSpec#width() */
     public int getUsageHelpWidth() { return getCommandSpec().usageMessage().width(); }
@@ -2926,46 +2948,12 @@
          */
         boolean hidden() default false;
 
-        /** Set the base name of the <a href="https://docs.oracle.com/javase/8/docs/api/java/util/ResourceBundle.html">ResourceBundle</a>
-         * to find option and positional parameters descriptions, as well as usage help message sections and section headings.
-         * <p>Example:</p><pre>
-         * # Usage Help Message Sections
-         * # ---------------------------
-         * # Numbered resource keys can be used to create multi-line sections.
-         * usage.description.0 = first line
-         * usage.description.1 = second line
-         * usage.description.2 = third line
-         * # Leading whitespace is removed by default. Start with &#92;u0020 to keep the leading whitespace.
-         * usage.customSynopsis.0 =      Usage: ln [OPTION]... [-T] TARGET LINK_NAME   (1st form)
-         * usage.customSynopsis.1 = &#92;u0020 or:  ln [OPTION]... TARGET                  (2nd form)
-         * usage.customSynopsis.2 = &#92;u0020 or:  ln [OPTION]... TARGET... DIRECTORY     (3rd form)
-         * usage.header   = header first line
-         * usage.header.0 = header second line
-         * usage.footer = footer
-         * usage.headerHeading = This is my app. There are other apps like it but this one is mine.
-         * usage.synopsisHeading = Usage:&#92;u0020
-         * # Headings can contain the %n character to create multi-line values.
-         * usage.descriptionHeading = Description:%n
-         * usage.parameterListHeading = %nPositional parameters:%n
-         * usage.optionListHeading = %nOptions:%n
-         * usage.commandListHeading = %nCommands:%n
-         * usage.footerHeading = Powered by picocli
-         *
-         * # Option Descriptions
-         * # -------------------
-         * # Use numbered keys to create multi-line descriptions.
-         * help = Show this help message and exit.
-         * version = Print version information and exit.
-         * </pre>
-         * <p>Resources for multiple commands can be specified in a single ResourceBundle. Keys and their value can be
-         * shared by multiple commands (so you don't need to repeat them for every command), but keys can be prefixed with
-         * {@code fully qualified commandName + "."} to specify different values for different commands. The most specific key wins.</p>
-         *
+        /** Set the base name of the ResourceBundle to find option and positional parameters descriptions, as well as
+         * usage help message sections and section headings. <p>See {@link Messages} for more details and an example.</p>
          * @return the base name of the ResourceBundle for usage help strings
          * @see ArgSpec#messages()
          * @see UsageMessageSpec#messages()
          * @see Messages
-         * @see CommandSpec#qualifiedName(String)
          * @since 3.6
          */
         String resourceBundle() default "";
@@ -3485,10 +3473,32 @@
             /** Initializes the usageMessage specification for this command from the specified settings and returns this commandSpec.*/
             public CommandSpec usageMessage(UsageMessageSpec settings) { usageMessage.initFrom(settings, this); return this; }
 
+            /** Returns the resource bundle for this command.
+             * @since 3.6 */
+            public ResourceBundle resourceBundle() { return Messages.resourceBundle(usageMessage.messages()); }
+            /** Initializes the resource bundle for this command: sets the {@link UsageMessageSpec#messages(Messages) UsageMessageSpec.messages} to
+             * a {@link Messages Messages} object created from this command spec and the specified bundle, and then sets the
+             * {@link ArgSpec#messages(Messages) ArgSpec.messages} of all options and positional parameters in this command
+             * to the same {@code Messages} instance. Subcommands are not modified.
+             * @param bundle the ResourceBundle to set, may be {@code null}
+             * @return this commandSpec
+             * @see #addSubcommand(String, CommandSpec)
+             * @since 3.6 */
+            public CommandSpec resourceBundle(ResourceBundle bundle) {
+                usageMessage().messages(new Messages(this, bundle));
+                updateArgSpecMessages();
+                return this;
+            }
+            private void updateArgSpecMessages() {
+                for (OptionSpec opt : options()) { opt.messages(usageMessage().messages()); }
+                for (PositionalParamSpec pos : positionalParameters()) { pos.messages(usageMessage().messages()); }
+            }
+
             /** Returns a read-only view of the subcommand map. */
             public Map<String, CommandLine> subcommands() { return Collections.unmodifiableMap(commands); }
     
             /** Adds the specified subcommand with the specified name.
+             * If the specified subcommand does not have a ResourceBundle set, it is initialized to the ResourceBundle of this command spec.
              * @param name subcommand name - when this String is encountered in the command line arguments the subcommand is invoked
              * @param subcommand describes the subcommand to envoke when the name is encountered on the command line
              * @return this {@code CommandSpec} object for method chaining */
@@ -3497,6 +3507,7 @@
             }
     
             /** Adds the specified subcommand with the specified name.
+             * If the specified subcommand does not have a ResourceBundle set, it is initialized to the ResourceBundle of this command spec.
              * @param name subcommand name - when this String is encountered in the command line arguments the subcommand is invoked
              * @param subCommandLine the subcommand to envoke when the name is encountered on the command line
              * @return this {@code CommandSpec} object for method chaining */
@@ -3510,22 +3521,17 @@
                     previous = commands.put(alias, subCommandLine);
                     if (previous != null && previous != subCommandLine) { throw new InitializationException("Alias '" + alias + "' for subcommand '" + name + "' is already used by another subcommand of '" + this.name() + "'"); }
                 }
-                subSpec.updateMessages(usageMessage().messages());
+                subSpec.initResourceBundle(resourceBundle());
                 return this;
             }
-            private void updateMessages(Messages parentCommandMessages) {
-                if (Messages.empty(usageMessage().messages())) {
-                    usageMessage().messages(Messages.copy(this, parentCommandMessages));
+            private void initResourceBundle(ResourceBundle bundle) {
+                if (resourceBundle() == null) {
+                    resourceBundle(bundle);
                 }
-                updateArgSpecMessages();
-                for (CommandLine sub : commands.values()) { // perculate down the hierarchy
-                    sub.getCommandSpec().updateMessages(usageMessage().messages());
+                for (CommandLine sub : commands.values()) { // percolate down the hierarchy
+                    sub.getCommandSpec().initResourceBundle(resourceBundle());
                 }
             }
-            private void updateArgSpecMessages() {
-                for (OptionSpec opt : options()) { opt.messages(usageMessage().messages()); }
-                for (PositionalParamSpec pos : positionalParameters()) { pos.messages(usageMessage().messages()); }
-            }
 
             /** Registers any class method(s) annotated with {@code @Command} as subcommands. See also {@link #addSubcommand(String, CommandLine)}.
             *
@@ -5361,28 +5367,28 @@
         /** Utility class for getting resource bundle strings.
          * Enhances the standard <a href="https://docs.oracle.com/javase/8/docs/api/java/util/ResourceBundle.html">ResourceBundle</a>
          * with support for String arrays and qualified keys: keys that may or may not be prefixed with the fully qualified command name.
-         * <p>Example:</p><pre>
+         * <p>Example properties resource bundle:</p><pre>
          * # Usage Help Message Sections
          * # ---------------------------
          * # Numbered resource keys can be used to create multi-line sections.
+         * usage.headerHeading = This is my app. There are other apps like it but this one is mine.%n
+         * usage.header   = header first line
+         * usage.header.0 = header second line
+         * usage.descriptionHeading = Description:%n
          * usage.description.0 = first line
          * usage.description.1 = second line
          * usage.description.2 = third line
+         * usage.synopsisHeading = Usage:&#92;u0020
          * # Leading whitespace is removed by default. Start with &#92;u0020 to keep the leading whitespace.
          * usage.customSynopsis.0 =      Usage: ln [OPTION]... [-T] TARGET LINK_NAME   (1st form)
          * usage.customSynopsis.1 = &#92;u0020 or:  ln [OPTION]... TARGET                  (2nd form)
          * usage.customSynopsis.2 = &#92;u0020 or:  ln [OPTION]... TARGET... DIRECTORY     (3rd form)
-         * usage.header   = header first line
-         * usage.header.0 = header second line
-         * usage.footer = footer
-         * usage.headerHeading = This is my app. There are other apps like it but this one is mine.
-         * usage.synopsisHeading = Usage:&#92;u0020
          * # Headings can contain the %n character to create multi-line values.
-         * usage.descriptionHeading = Description:%n
          * usage.parameterListHeading = %nPositional parameters:%n
          * usage.optionListHeading = %nOptions:%n
          * usage.commandListHeading = %nCommands:%n
-         * usage.footerHeading = Powered by picocli
+         * usage.footerHeading = Powered by picocli%n
+         * usage.footer = footer
          *
          * # Option Descriptions
          * # -------------------
@@ -5392,10 +5398,27 @@
          * </pre>
          * <p>Resources for multiple commands can be specified in a single ResourceBundle. Keys and their value can be
          * shared by multiple commands (so you don't need to repeat them for every command), but keys can be prefixed with
-         * {@code commandName + "."} to specify different values for different commands. The most specific key wins.</p>
+         * {@code fully qualified command name + "."} to specify different values for different commands.
+         * The most specific key wins. For example: </p>
+         * <pre>
+         * jfrog.rt.usage.header = Artifactory commands
+         * jfrog.rt.config.usage.header = Configure Artifactory details.
+         * jfrog.rt.upload.usage.header = Upload files.
+         *
+         * jfrog.bt.usage.header = Bintray commands
+         * jfrog.bt.config.usage.header = Configure Bintray details.
+         * jfrog.bt.upload.usage.header = Upload files.
+         *
+         * # shared between all commands
+         * usage.footerHeading = Environment Variables:
+         * usage.footer.0 = footer line 0
+         * usage.footer.1 = footer line 1
+         * </pre>
          * @see Command#resourceBundle()
+         * @see Option#descriptionKey()
          * @see OptionSpec#description()
          * @see PositionalParamSpec#description()
+         * @see CommandSpec#qualifiedName(String)
          * @since 3.6 */
         public static class Messages {
             private final CommandSpec spec;
@@ -5463,6 +5486,8 @@
                     }
                 }
             }
+            /** Returns the ResourceBundle of the specified Messages object or {@code null} if the specified Messages object is {@code null}. */
+            public static ResourceBundle resourceBundle(Messages messages) { return messages == null ? null : messages.resourceBundle(); }
             /** Returns the ResourceBundle of this object or {@code null}. */
             public ResourceBundle resourceBundle() { return rb; }
             /** Returns the CommandSpec of this object or {@code null}. */
```

----

```
Index: src/test/java/picocli/I18nTest.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/test/java/picocli/I18nTest.java	(revision )
+++ src/test/java/picocli/I18nTest.java	(revision )
@@ -19,6 +19,17 @@
 import org.junit.Rule;
 import org.junit.Test;
 import org.junit.contrib.java.lang.system.ProvideSystemProperty;
+import picocli.CommandLine.Command;
+import picocli.CommandLine.Model.ArgSpec;
+import picocli.CommandLine.Model.OptionSpec;
+import picocli.CommandLine.Model.PositionalParamSpec;
+import picocli.CommandLine.Option;
+import picocli.CommandLine.Parameters;
+
+import java.io.File;
+import java.util.List;
+import java.util.Locale;
+import java.util.ResourceBundle;
 
 import static org.junit.Assert.*;
 
@@ -172,7 +183,49 @@
                 "  i18n-sub  i18n-sub header (only one line)%n" +
                 "Shared footer heading%n" +
                 "footer for i18n-top%n");
-        assertEquals(expected, new CommandLine(new I18nCommand()).getUsageMessage());
+        Locale original = Locale.getDefault();
+        Locale.setDefault(Locale.ENGLISH);
+        try {
+            assertEquals(expected, new CommandLine(new I18nCommand()).getUsageMessage());
+        } finally {
+            Locale.setDefault(original);
+        }
+    }
+
+    @Test
+    public void testParentCommandWithSharedResourceBundle_ja() {
+        String expected = String.format("" +
+                "i18n-top \u30d8\u30c3\u30c0\u30fc\u898b\u51fa\u3057%n" +
+                "\u5171\u901a\u30d8\u30c3\u30c0\u30fc\uff11\u884c\u76ee%n" +
+                "\u5171\u901a\u30d8\u30c3\u30c0\u30fc\uff12\u884c\u76ee%n" +
+                "Usage: i18n-top [-hV] [-x=<x>] [-y=<y>] [-z=<z>] <param0> <param1> [COMMAND]%n" +
+                "i18n-top \u8aac\u660e\u898b\u51fa\u3057:%n" +
+                "\u5171\u901a\u8aac\u660e0%n" +
+                "\u5171\u901a\u8aac\u660e1%n" +
+                "\u5171\u901a\u8aac\u660e2%n" +
+                "top param list heading%n" +
+                "      <param0>    i18n-top\u7528 param0 \u8aac\u660e%n" +
+                "      <param1>    \u5171\u901a param1 \u8aac\u660e\uff11\u884c\u76ee%n" +
+                "                  \u5171\u901a param1 \u8aac\u660e\uff12\u884c\u76ee%n" +
+                "top option list heading%n" +
+                "  -h, --help      \u5171\u901a help \u30aa\u30d7\u30b7\u30e7\u30f3\u8aac\u660e.%n" +
+                "  -V, --version   Print version information and exit.%n" +
+                "  -x, --xxx=<x>   i18n-top\u7528 X \u30aa\u30d7\u30b7\u30e7\u30f3\u8aac\u660e%n" +
+                "  -y, --yyy=<y>   top yyy description 1%n" +
+                "                  top yyy description 2%n" +
+                "  -z, --zzz=<z>   top zzz description%n" +
+                "top command list heading%n" +
+                "  help      i18n-top\u7528 HELP \u30b3\u30de\u30f3\u30c9\u30d8\u30c3\u30c0\u30fc%n" +
+                "  i18n-sub  i18n-sub \u30d8\u30c3\u30c0\u30fc\uff08\u4e00\u884c\u306e\u307f\uff09%n" +
+                "\u5171\u901a\u30d5\u30c3\u30bf\u30fc\u898b\u51fa\u3057%n" +
+                "i18n-top\u7528\u30d5\u30c3\u30bf\u30fc%n");
+        Locale original = Locale.getDefault();
+        Locale.setDefault(Locale.JAPAN);
+        try {
+            assertEquals(expected, new CommandLine(new I18nCommand()).getUsageMessage());
+        } finally {
+            Locale.setDefault(original);
+        }
     }
 
     @Test
@@ -201,9 +254,266 @@
                 "  help  i18n-sub HELP command header%n" +
                 "Shared footer heading%n" +
                 "footer for i18n-sub%n");
-        CommandLine top = new CommandLine(new I18nCommand());
-        CommandLine sub = top.getSubcommands().get("i18n-sub");
-        assertEquals(expected, sub.getUsageMessage());
+        Locale original = Locale.getDefault();
+        Locale.setDefault(Locale.ENGLISH);
+        try {
+            CommandLine top = new CommandLine(new I18nCommand());
+            CommandLine sub = top.getSubcommands().get("i18n-sub");
+            assertEquals(expected, sub.getUsageMessage());
+        } finally {
+            Locale.setDefault(original);
+        }
     }
 
+    @Test
+    public void testGetResourceBundle_nullIfNotSpecified() {
+        @Command class Noop {}
+        CommandLine cmd = new CommandLine(new Noop());
+        assertNull(cmd.getResourceBundle());
+    }
+
+    @Test
+    public void testGetResourceBundle_notNullIfSpecified() {
+        Locale original = Locale.getDefault();
+        Locale.setDefault(Locale.ENGLISH);
+        try {
+            CommandLine cmd = new CommandLine(new I18nCommand());
+            ResourceBundle rb = cmd.getResourceBundle();
+            assertNotNull(rb);
+            assertEquals("Shared footer heading%n", rb.getString("usage.footerHeading"));
+        } finally {
+            Locale.setDefault(original);
+        }
+    }
+
+    @Test
+    public void testSetResourceBundle_canBeObtainedWithGet() {
+        @Command class Noop {}
+        CommandLine cmd = new CommandLine(new Noop());
+        assertNull(cmd.getResourceBundle());
+
+        ResourceBundle rb = ResourceBundle.getBundle("picocli.SharedMessages");
+        cmd.setResourceBundle(rb);
+        assertSame(rb, cmd.getResourceBundle());
+    }
+
+    @Test
+    public void testSetResourceBundle_descriptionsFromBundle() {
+        @Command class Noop {}
+        CommandLine cmd = new CommandLine(new Noop());
+        assertNull(cmd.getResourceBundle());
+        assertArrayEquals(new String[0], cmd.getCommandSpec().usageMessage().header());
+
+        Locale original = Locale.getDefault();
+        Locale.setDefault(Locale.ENGLISH);
+        try {
+            ResourceBundle rb = ResourceBundle.getBundle("picocli.SharedMessages");
+            cmd.setResourceBundle(rb);
+            assertArrayEquals(new String[]{"Shared header first line", "Shared header second line"}, cmd.getCommandSpec().usageMessage().header());
+        } finally {
+            Locale.setDefault(original);
+        }
+    }
+
+    @Test
+    public void testSetResourceBundle_overwritesSubcommandBundle() {
+        Locale original = Locale.getDefault();
+        Locale.setDefault(Locale.ENGLISH);
+        try {
+            // init
+            CommandLine top = new CommandLine(new I18nCommand());
+            CommandLine sub = top.getSubcommands().get("i18n-sub");
+            CommandLine help = top.getSubcommands().get("i18n-sub");
+            ResourceBundle orig = top.getResourceBundle();
+            assertSame(orig, sub.getResourceBundle());
+            assertArgsHaveBundle(orig, sub.getCommandSpec().options());
+            assertArgsHaveBundle(orig, sub.getCommandSpec().positionalParameters());
+
+            assertSame(orig, help.getResourceBundle());
+            assertArgsHaveBundle(orig, help.getCommandSpec().options());
+            assertArgsHaveBundle(orig, help.getCommandSpec().positionalParameters());
+
+            ResourceBundle update = ResourceBundle.getBundle("picocli.I18nSuperclass_Messages");
+            assertNotSame(update, orig);
+            assertNotEquals(orig.getString("usage.header"), update.getString("usage.header"));
+
+            // exercise SUT
+            top.setResourceBundle(update);
+
+            // verify: command and subcommands modified
+            assertSame(update, top.getResourceBundle());
+            assertArgsHaveBundle(update, top.getCommandSpec().options());
+            assertArgsHaveBundle(update, top.getCommandSpec().positionalParameters());
+
+            assertSame(update, sub.getResourceBundle());
+            assertArgsHaveBundle(update, sub.getCommandSpec().options());
+            assertArgsHaveBundle(update, sub.getCommandSpec().positionalParameters());
+
+            assertSame(update, help.getResourceBundle());
+            assertArgsHaveBundle(update, help.getCommandSpec().options());
+            assertArgsHaveBundle(update, help.getCommandSpec().positionalParameters());
+
+        } finally {
+            Locale.setDefault(original);
+        }
+    }
+
+    @Test
+    public void testCommandSpecSetResourceBundle_doesNotOverwriteSubcommandBundle() {
+        Locale original = Locale.getDefault();
+        Locale.setDefault(Locale.ENGLISH);
+        try {
+            // init
+            CommandLine top = new CommandLine(new I18nCommand());
+            CommandLine sub = top.getSubcommands().get("i18n-sub");
+            CommandLine help = top.getSubcommands().get("i18n-sub");
+            ResourceBundle orig = top.getResourceBundle();
+
+            ResourceBundle update = ResourceBundle.getBundle("picocli.I18nSuperclass_Messages");
+            assertNotSame(update, orig);
+
+            // exercise SUT
+            top.getCommandSpec().resourceBundle(update);
+
+            // verify: command was modified
+            assertSame(update, top.getResourceBundle());
+            assertSame(update, top.getCommandSpec().resourceBundle());
+            assertArgsHaveBundle(update, top.getCommandSpec().options());
+            assertArgsHaveBundle(update, top.getCommandSpec().positionalParameters());
+
+            // verify: subcommands not modified
+            assertSame(orig, sub.getResourceBundle());
+            assertArgsHaveBundle(orig, sub.getCommandSpec().options());
+            assertArgsHaveBundle(orig, sub.getCommandSpec().positionalParameters());
+
+            assertSame(orig, help.getResourceBundle());
+            assertArgsHaveBundle(orig, help.getCommandSpec().options());
+            assertArgsHaveBundle(orig, help.getCommandSpec().positionalParameters());
+
+        } finally {
+            Locale.setDefault(original);
+        }
+    }
+
+    private void assertArgsHaveBundle(ResourceBundle orig, List<? extends ArgSpec> args) {
+        assertFalse("args should not be empty", args.isEmpty());
+        for (ArgSpec arg : args) {
+            assertNotNull("Messages for " + arg.toString(), arg.messages());
+            assertSame(arg.toString(), orig, arg.messages().resourceBundle());
+        }
+    }
+
+    @Command(name = "git", mixinStandardHelpOptions = true, version = "picocli-3.6.0")
+    static class Git {
+        @Option(names = "--git-dir", descriptionKey = "GITDIR")
+        File path;
+
+        @Command
+        void clone(@Option(names = {"-l", "--local"}) boolean local,
+                   @Option(names = "-q") boolean quiet,
+                   @Option(names = "-v") boolean verbose,
+                   @Option(names = {"-b", "--branch"}) String branch,
+                   @Parameters(index = "0", paramLabel = "<repository>") String repo) {
+            // ... implement business logic
+        }
+
+        @Command
+        void commit(@Option(names = {"-m", "--message"}) String commitMessage,
+                    @Option(names = "--squash", paramLabel = "<commit>") String squash,
+                    @Parameters(paramLabel = "<file>") File[] files) {
+            // ... implement business logic
+        }
+
+        @Command
+        void push(@Option(names = {"-f", "--force"}) boolean force,
+                  @Option(names = "--tags") boolean tags,
+                  @Parameters(index = "0", paramLabel = "<repository>") String repo) {
+            // ... implement business logic
+        }
+    }
+
+    @Test
+    public void testCommandMethodWithoutResources() {
+
+        CommandLine git = new CommandLine(new Git());
+        String gitUsage = String.format("" +
+                "Usage: git [-hV] [--git-dir=<path>] [COMMAND]%n" +
+                "      --git-dir=<path>%n" +
+                "  -h, --help             Show this help message and exit.%n" +
+                "  -V, --version          Print version information and exit.%n" +
+                "Commands:%n" +
+                "  clone%n" +
+                "  commit%n" +
+                "  push%n");
+        assertEquals(gitUsage, git.getUsageMessage());
+
+        String cloneUsage = String.format("" +
+                "Usage: git clone [-lqv] [-b=<arg3>] <repository>%n" +
+                "      <repository>%n" +
+                "  -b, --branch=<arg3>%n" +
+                "  -l, --local%n" +
+                "  -q%n" +
+                "  -v%n");
+        assertEquals(cloneUsage, git.getSubcommands().get("clone").getUsageMessage());
+
+        String commitUsage = String.format("" +
+                "Usage: git commit [--squash=<commit>] [-m=<arg0>] [<file>...]%n" +
+                "      [<file>...]%n" +
+                "      --squash=<commit>%n" +
+                "  -m, --message=<arg0>%n");
+        assertEquals(commitUsage, git.getSubcommands().get("commit").getUsageMessage());
+
+        String pushUsage = String.format("" +
+                "Usage: git push [-f] [--tags] <repository>%n" +
+                "      <repository>%n" +
+                "      --tags%n" +
+                "  -f, --force%n");
+        assertEquals(pushUsage, git.getSubcommands().get("push").getUsageMessage());
+    }
+
+    @Test
+    public void testCommandMethodWithResources() {
+
+        CommandLine git = new CommandLine(new Git());
+        git.setResourceBundle(ResourceBundle.getBundle("picocli.command-method-demo"));
+
+        String gitUsage = String.format("" +
+                "Usage: git [-hV] [--git-dir=<path>] [COMMAND]%n" +
+                "Version control system%n" +
+                "      --git-dir=<path>   Set the path to the repository%n" +
+                "  -h, --help             Show this help message and exit.%n" +
+                "  -V, --version          Print version information and exit.%n" +
+                "Commands:%n" +
+                "  clone   Clone a repository into a new directory%n" +
+                "  commit  Record changes to the repository%n" +
+                "  push    Update remote refs along with associated objects%n");
+        assertEquals(gitUsage, git.getUsageMessage());
+
+        String cloneUsage = String.format("" +
+                "Usage: git clone [-lqv] [-b=<arg3>] <repository>%n" +
+                "Clone a repository into a new directory%n" +
+                "      <repository>      The (possibly remote) repository to clone from.%n" +
+                "  -b, --branch=<arg3>   Point to <name> branch instead of HEAD.%n" +
+                "  -l, --local           Bypass the normal \"Git aware\" transport mechanism.%n" +
+                "  -q                    Operate quietly.%n" +
+                "  -v                    Run verbosely.%n");
+        assertEquals(cloneUsage, git.getSubcommands().get("clone").getUsageMessage());
+
+        String commitUsage = String.format("" +
+                "Usage: git commit [--squash=<commit>] [-m=<arg0>] [<file>...]%n" +
+                "Record changes to the repository%n" +
+                "      [<file>...]         The files to commit.%n" +
+                "      --squash=<commit>   Construct a commit message for use with rebase%n" +
+                "                            --autosquash.%n" +
+                "  -m, --message=<arg0>    Use the given <msg> as the commit message.%n");
+        assertEquals(commitUsage, git.getSubcommands().get("commit").getUsageMessage());
+
+        String pushUsage = String.format("" +
+                "Usage: git push [-f] [--tags] <repository>%n" +
+                "Update remote refs along with associated objects%n" +
+                "      <repository>   The \"remote\" repository that is destination of a push operation.%n" +
+                "      --tags         All refs under refs/tags are pushed.%n" +
+                "  -f, --force        Disable checks.%n");
+        assertEquals(pushUsage, git.getSubcommands().get("push").getUsageMessage());
+    }
 }

```

SharedMessages_ja.properties

```
usage.headerHeading = \u5171\u901a\u30d8\u30c3\u30c0\u30fc\u898b\u51fa\u3057%n
i18n-top.usage.headerHeading = i18n-top \u30d8\u30c3\u30c0\u30fc\u898b\u51fa\u3057%n
i18n-top.i18n-sub.usage.headerHeading = i18n-sub \u30d8\u30c3\u30c0\u30fc\u898b\u51fa\u3057%n
i18n-top.i18n-sub.usage.header   = i18n-sub \u30d8\u30c3\u30c0\u30fc\uff08\u4e00\u884c\u306e\u307f\uff09
usage.header   = \u5171\u901a\u30d8\u30c3\u30c0\u30fc\uff11\u884c\u76ee
usage.header.0 = \u5171\u901a\u30d8\u30c3\u30c0\u30fc\uff12\u884c\u76ee
i18n-top.usage.descriptionHeading = i18n-top \u8aac\u660e\u898b\u51fa\u3057:%n
i18n-top.i18n-sub.usage.descriptionHeading = i18n-sub \u8aac\u660e\u898b\u51fa\u3057:%n
usage.description.0 = \u5171\u901a\u8aac\u660e0
usage.description.1 = \u5171\u901a\u8aac\u660e1
usage.description.2 = \u5171\u901a\u8aac\u660e2
usage.footerHeading = \u5171\u901a\u30d5\u30c3\u30bf\u30fc\u898b\u51fa\u3057%n
usage.footer = \u5171\u901a\u30d5\u30c3\u30bf\u30fc

i18n-top.usage.footer = i18n-top\u7528\u30d5\u30c3\u30bf\u30fc
i18n-top.i18n-sub.usage.footer = i18n-sub\u7528\u30d5\u30c3\u30bf\u30fc

help = \u5171\u901a help \u30aa\u30d7\u30b7\u30e7\u30f3\u8aac\u660e.
i18n-top.i18n-sub.version = i18n-sub\u7528\u7279\u5225 version \u8aac\u660e.

x = \u5171\u901a X \u30aa\u30d7\u30b7\u30e7\u30f3\u8aac\u660e
i18n-top.x = i18n-top\u7528 X \u30aa\u30d7\u30b7\u30e7\u30f3\u8aac\u660e
i18n-top.i18n-sub.x = i18n-sub\u7528 X \u30aa\u30d7\u30b7\u30e7\u30f3\u8aac\u660e

i18n-top.<param0>[0] = i18n-top\u7528 param0 \u8aac\u660e
i18n-top.i18n-sub.<param0>[0] = i18n-sub\u7528 param0 \u8aac\u660e

<param1>[1].0 = \u5171\u901a param1 \u8aac\u660e\uff11\u884c\u76ee
<param1>[1].1 = \u5171\u901a param1 \u8aac\u660e\uff12\u884c\u76ee

help.usage.header = \u5171\u901a HELP \u30b3\u30de\u30f3\u30c9\u30d8\u30c3\u30c0\u30fc
i18n-top.help.usage.header = i18n-top\u7528 HELP \u30b3\u30de\u30f3\u30c9\u30d8\u30c3\u30c0\u30fc
i18n-top.i18n-sub.help.usage.header = i18n-sub\u7528 HELP \u30b3\u30de\u30f3\u30c9\u30d8\u30c3\u30c0\u30fc

```

command-method-demo

```
# shared between all commands
help = Show this help message and exit.
version = Print version information and exit.

# command-specific strings
git.usage.description = Version control system
git.GITDIR = Set the path to the repository

git.clone.usage.description = Clone a repository into a new directory
git.clone.local = Bypass the normal "Git aware" transport mechanism.
git.clone.q = Operate quietly.
git.clone.v = Run verbosely.
git.clone.branch = Point to <name> branch instead of HEAD.
git.clone.<repository>[0] = The (possibly remote) repository to clone from.

git.commit.usage.description = Record changes to the repository
git.commit.message = Use the given <msg> as the commit message.
git.commit.squash = Construct a commit message for use with rebase --autosquash.
git.commit.<file>[0..*] = The files to commit.

git.push.usage.description = Update remote refs along with associated objects
git.push.force = Disable checks.
git.push.tags = All refs under refs/tags are pushed.
git.push.<repository>[0] = The "remote" repository that is destination of a push operation.
```
