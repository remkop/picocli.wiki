```
Index: src/main/java/picocli/CommandLine.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/main/java/picocli/CommandLine.java	(revision )
+++ src/main/java/picocli/CommandLine.java	(revision )
@@ -2397,7 +2397,7 @@
 
         /** ResourceBundle key for this option. If not specified, (and a ResourceBundle {@linkplain Command#resourceBundle() exists for this command}) an attempt
          * is made to find the option description using any of the option names (without leading hyphens) as key.
-         * @see OptionSpec.Builder#description(String, String, ResourceBundle)
+         * @see OptionSpec.Builder#description(String, String, String, ResourceBundle)
          * @since 3.6
          */
         String descriptionKey() default "";
@@ -2575,7 +2575,7 @@
         /** ResourceBundle key for this option. If not specified, (and a ResourceBundle {@linkplain Command#resourceBundle() exists for this command}) an attempt
          * is made to find the positional parameter description using {@code paramLabel() + "." + index()} as key.
          *
-         * @see PositionalParamSpec.Builder#description(String, String, ResourceBundle)
+         * @see PositionalParamSpec.Builder#description(String, String, String, ResourceBundle)
          * @since 3.6
          */
         String descriptionKey() default "";
@@ -2961,7 +2961,7 @@
          * {@code commandName + "."} to specify different values for different commands. The most specific key wins.</p>
          *
          * @return the base name of the ResourceBundle for usage help strings
-         * @see UsageMessageSpec#initFromResourceBundle(ResourceBundle, String)
+         * @see UsageMessageSpec#initFromResourceBundle(ResourceBundle, String, String)
          * @since 3.6
          */
         String resourceBundle() default "";
@@ -3397,7 +3397,7 @@
              * @param userObject the user object annotated with {@link Command}, {@link Option} and/or {@link Parameters} annotations.
              * @throws InitializationException if the specified object has no picocli annotations or has invalid annotations
              */
-            public static CommandSpec forAnnotatedObject(Object userObject) { return forAnnotatedObject(userObject, new DefaultFactory(), null); }
+            public static CommandSpec forAnnotatedObject(Object userObject) { return forAnnotatedObject(userObject, new DefaultFactory(), null, null); }
 
             /** Creates and returns a new {@code CommandSpec} initialized from the specified associated user object. The specified
              * user object must have at least one {@link Command}, {@link Option} or {@link Parameters} annotation.
@@ -3405,20 +3405,21 @@
              * @param factory the factory used to create instances of {@linkplain Command#subcommands() subcommands}, {@linkplain Option#converter() converters}, etc., that are registered declaratively with annotation attributes
              * @throws InitializationException if the specified object has no picocli annotations or has invalid annotations
              */
-            public static CommandSpec forAnnotatedObject(Object userObject, IFactory factory) { return forAnnotatedObject(userObject, factory, null); }
+            public static CommandSpec forAnnotatedObject(Object userObject, IFactory factory) { return forAnnotatedObject(userObject, factory, null, null); }
 
             /** Creates and returns a new {@code CommandSpec} initialized from the specified associated user object. The specified
              * user object must have at least one {@link Command}, {@link Option} or {@link Parameters} annotation.
              * @param userObject the user object annotated with {@link Command}, {@link Option} and/or {@link Parameters} annotations.
              * @param factory the factory used to create instances of {@linkplain Command#subcommands() subcommands}, {@linkplain Option#converter() converters}, etc., that are registered declaratively with annotation attributes
+             * @param parentCommandQualifiedName fully qualified name of the parent command (may be used to prefix keys in the resource bundle)
              * @param rb the ResourceBundle to use to get descriptions and other usage help elements from.
              *           If not {@code null}, this bundle overrides any default bundles found with {@code ResourceBundle.getBundle(userObject.getClass().getName() + "_Messages"}
              *           as well as resource bundles specified with the {@code @Command(resourceBundle = "...")} annotation.
              * @throws InitializationException if the specified object has no picocli annotations or has invalid annotations
              * @since 3.6
              */
-            public static CommandSpec forAnnotatedObject(Object userObject, IFactory factory, ResourceBundle rb) {
-                return CommandReflection.extractCommandSpec(userObject, factory, true, rb);
+            public static CommandSpec forAnnotatedObject(Object userObject, IFactory factory, String parentCommandQualifiedName, ResourceBundle rb) {
+                return CommandReflection.extractCommandSpec(userObject, factory, true, parentCommandQualifiedName, rb);
             }
 
             /** Creates and returns a new {@code CommandSpec} initialized from the specified associated user object. If the specified
@@ -3434,7 +3435,7 @@
              * @param factory the factory used to create instances of {@linkplain Command#subcommands() subcommands}, {@linkplain Option#converter() converters}, etc., that are registered declaratively with annotation attributes
              * @throws InitializationException if the specified object has invalid annotations
              */
-            public static CommandSpec forAnnotatedObjectLenient(Object userObject, IFactory factory) { return CommandReflection.extractCommandSpec(userObject, factory, false, null); }
+            public static CommandSpec forAnnotatedObjectLenient(Object userObject, IFactory factory) { return CommandReflection.extractCommandSpec(userObject, factory, false, null, null); }
 
             /** Ensures all attributes of this {@code CommandSpec} have a valid value; throws an {@link InitializationException} if this cannot be achieved. */
             void validate() {
@@ -3670,12 +3671,17 @@
             }
 
             /** Returns the String to use as the program name in the synopsis line of the help message:
-             * this command's {@link #name() name}, preceded by the qualified name of the parent command, if any.
+             * this command's {@link #name() name}, preceded by the qualified name of the parent command, if any, separated by a space.
              * {@link #DEFAULT_COMMAND_NAME} by default, initialized from {@link Command#name()} if defined.
              * @since 3.0.1 */
-            public String qualifiedName() {
+            public String qualifiedName() { return qualifiedName(" "); }
+            /** Returns this command's {@link #name() name}, preceded by the specified separator and the qualified name of the parent command, if any.
+             * {@link #DEFAULT_COMMAND_NAME} by default, initialized from {@link Command#name()} if defined.
+             * @param separator the string to put between the names of the commands in the hierarchy
+             * @since 3.6 */
+            public String qualifiedName(String separator) {
                 String result = name();
-                if (parent() != null) { result = parent().qualifiedName() + " " + result; }
+                if (parent() != null) { result = parent().qualifiedName(separator) + separator + result; }
                 return result;
             }
 
@@ -3755,7 +3761,7 @@
             public CommandSpec mixinStandardHelpOptions(boolean newValue) {
                 if (newValue) {
                     ResourceBundle rb = usageMessage().resourceBundle();
-                    CommandSpec mixin = CommandSpec.forAnnotatedObject(new AutoHelpMixin(), new DefaultFactory(), rb);
+                    CommandSpec mixin = CommandSpec.forAnnotatedObject(new AutoHelpMixin(), new DefaultFactory(), this.qualifiedName("."), rb);
                     addMixin(AutoHelpMixin.KEY, mixin);
                 } else {
                     CommandSpec helpMixin = mixins.remove(AutoHelpMixin.KEY);
@@ -4088,7 +4094,7 @@
              * @since 3.6 */
             public ResourceBundle resourceBundle() { return resourceBundle; }
             /** Sets the resource bundle for this usage help message specification. Does not initialize any description text.
-             * @see #initFromResourceBundle(ResourceBundle, String)
+             * @see #initFromResourceBundle(ResourceBundle, String, String)
              * @since 3.6 */
             public UsageMessageSpec resourceBundle(ResourceBundle rb) { resourceBundle = rb; return this; }
             /** Sets the <a href="https://docs.oracle.com/javase/8/docs/api/java/util/ResourceBundle.html">ResourceBundle</a>
@@ -4127,41 +4133,41 @@
              * shared by multiple commands (so you don't need to repeat them for every command), but keys can be prefixed with
              * {@code commandName + "."} to specify different values for different commands. The most specific key wins.</p>
              * @see Command#resourceBundle()
-             * @see OptionSpec.Builder#description(String, String, ResourceBundle)
-             * @see PositionalParamSpec.Builder#description(String, String, ResourceBundle)
+             * @see OptionSpec.Builder#description(String, String, String, ResourceBundle)
+             * @see PositionalParamSpec.Builder#description(String, String, String, ResourceBundle)
              * @since 3.6 */
-            public UsageMessageSpec initFromResourceBundle(ResourceBundle rb, String commandName) {
+            public UsageMessageSpec initFromResourceBundle(ResourceBundle rb, String parentCommandQualifiedName, String commandName) {
                 resourceBundle(rb);
                 Set<String> keys = keys(rb);
-                description(getStringArray(rb, keys, commandName, "usage.description", description));
-                customSynopsis(getStringArray(rb, keys, commandName, "usage.customSynopsis", customSynopsis));
-                header(getStringArray(rb, keys, commandName, "usage.header", header));
-                footer(getStringArray(rb, keys, commandName, "usage.footer", footer));
-                headerHeading(getString(rb, keys, commandName, "usage.headerHeading", headerHeading));
-                synopsisHeading(getString(rb, keys, commandName, "usage.synopsisHeading", synopsisHeading));
-                descriptionHeading(getString(rb, keys, commandName, "usage.descriptionHeading", descriptionHeading));
-                parameterListHeading(getString(rb, keys, commandName, "usage.parameterListHeading", parameterListHeading));
-                optionListHeading(getString(rb, keys, commandName, "usage.optionListHeading", optionListHeading));
-                commandListHeading(getString(rb, keys, commandName, "usage.commandListHeading", commandListHeading));
-                footerHeading(getString(rb, keys, commandName, "usage.footerHeading", footerHeading));
+                description(getStringArray(rb, keys, parentCommandQualifiedName, commandName, "usage.description", description));
+                customSynopsis(getStringArray(rb, keys, parentCommandQualifiedName, commandName, "usage.customSynopsis", customSynopsis));
+                header(getStringArray(rb, keys, parentCommandQualifiedName, commandName, "usage.header", header));
+                footer(getStringArray(rb, keys, parentCommandQualifiedName, commandName, "usage.footer", footer));
+                headerHeading(getString(rb, keys, parentCommandQualifiedName, commandName, "usage.headerHeading", headerHeading));
+                synopsisHeading(getString(rb, keys, parentCommandQualifiedName, commandName, "usage.synopsisHeading", synopsisHeading));
+                descriptionHeading(getString(rb, keys, parentCommandQualifiedName, commandName, "usage.descriptionHeading", descriptionHeading));
+                parameterListHeading(getString(rb, keys, parentCommandQualifiedName, commandName, "usage.parameterListHeading", parameterListHeading));
+                optionListHeading(getString(rb, keys, parentCommandQualifiedName, commandName, "usage.optionListHeading", optionListHeading));
+                commandListHeading(getString(rb, keys, parentCommandQualifiedName, commandName, "usage.commandListHeading", commandListHeading));
+                footerHeading(getString(rb, keys, parentCommandQualifiedName, commandName, "usage.footerHeading", footerHeading));
                 return this;
             }
-            UsageMessageSpec updateFromResourceBundle(ResourceBundle rb, String commandName) {
+            UsageMessageSpec updateFromResourceBundle(ResourceBundle rb, String parentCommandQualifiedName, String commandName) {
                 if (rb != null) { resourceBundle(rb); }
                 Set<String> keys = keys(rb);
                 String[] arr = null;
-                if ((arr = getStringArray(rb, keys, commandName, "usage.description", description)) != null) { description(arr);}
-                if ((arr = getStringArray(rb, keys, commandName, "usage.customSynopsis", customSynopsis)) != null) {customSynopsis(arr);}
-                if ((arr = getStringArray(rb, keys, commandName, "usage.header", header)) != null) {header(arr);}
-                if ((arr = getStringArray(rb, keys, commandName, "usage.footer", footer)) != null) {footer(arr); }
+                if ((arr = getStringArray(rb, keys, parentCommandQualifiedName, commandName, "usage.description", description)) != null) { description(arr);}
+                if ((arr = getStringArray(rb, keys, parentCommandQualifiedName, commandName, "usage.customSynopsis", customSynopsis)) != null) {customSynopsis(arr);}
+                if ((arr = getStringArray(rb, keys, parentCommandQualifiedName, commandName, "usage.header", header)) != null) {header(arr);}
+                if ((arr = getStringArray(rb, keys, parentCommandQualifiedName, commandName, "usage.footer", footer)) != null) {footer(arr); }
                 String str = null;
-                if ((str = getString(rb, keys, commandName, "usage.headerHeading", headerHeading)) != null) {headerHeading(str);}
-                if ((str = getString(rb, keys, commandName, "usage.synopsisHeading", synopsisHeading)) != null) {synopsisHeading(str);}
-                if ((str = getString(rb, keys, commandName, "usage.descriptionHeading", descriptionHeading)) != null) {descriptionHeading(str);}
-                if ((str = getString(rb, keys, commandName, "usage.parameterListHeading", parameterListHeading)) != null) {parameterListHeading(str);}
-                if ((str = getString(rb, keys, commandName, "usage.optionListHeading", optionListHeading)) != null) {optionListHeading(str);}
-                if ((str = getString(rb, keys, commandName, "usage.commandListHeading", commandListHeading)) != null) {commandListHeading(str);}
-                if ((str = getString(rb, keys, commandName, "usage.footerHeading", footerHeading)) != null) {footerHeading(str);}
+                if ((str = getString(rb, keys, parentCommandQualifiedName, commandName, "usage.headerHeading", headerHeading)) != null) {headerHeading(str);}
+                if ((str = getString(rb, keys, parentCommandQualifiedName, commandName, "usage.synopsisHeading", synopsisHeading)) != null) {synopsisHeading(str);}
+                if ((str = getString(rb, keys, parentCommandQualifiedName, commandName, "usage.descriptionHeading", descriptionHeading)) != null) {descriptionHeading(str);}
+                if ((str = getString(rb, keys, parentCommandQualifiedName, commandName, "usage.parameterListHeading", parameterListHeading)) != null) {parameterListHeading(str);}
+                if ((str = getString(rb, keys, parentCommandQualifiedName, commandName, "usage.optionListHeading", optionListHeading)) != null) {optionListHeading(str);}
+                if ((str = getString(rb, keys, parentCommandQualifiedName, commandName, "usage.commandListHeading", commandListHeading)) != null) {commandListHeading(str);}
+                if ((str = getString(rb, keys, parentCommandQualifiedName, commandName, "usage.footerHeading", footerHeading)) != null) {footerHeading(str);}
                 return this;
             }
             void updateFromCommand(Command cmd) {
@@ -5023,16 +5029,21 @@
                 public Builder versionHelp(boolean versionHelp) { this.versionHelp = versionHelp; return self(); }
 
                 /** Sets the description from the resource bundle, and returns this builder.
-                 * If the resource bundle has no entry for the specified {@code commandName + "." + descriptionKey} or for {@code descriptionKey},
+                 * If the resource bundle has no entry for the specified {@code parentCommandQualifiedName + "." + commandName + "." + descriptionKey}
+                 * or for {@code commandName + "." + descriptionKey} or for {@code descriptionKey},
                  * an attempt is made to find the option description using any of the option names (without leading hyphens) as key,
                  * first with the specified {@code commandName + "."} prefix, then without.
+                 * @param parentCommandQualifiedName parent command hierarchy string of the form {@code top.sub.subsub}, may be {@code null}
+                 * @param commandName name of the command this option belongs to, may be {@code null}
+                 * @param descriptionKey unqualified resource bundle key, may be {@code null}
+                 * @param rb the resource bundle key, may be {@code null}
                  * @see Option#descriptionKey()
                  * @since 3.6 */
-                public Builder description(String commandName, String descriptionKey, ResourceBundle rb) {
-                    String[] newValue = getStringArray(rb, keys(rb), commandName, descriptionKey, null);
+                public Builder description(String parentCommandQualifiedName, String commandName, String descriptionKey, ResourceBundle rb) {
+                    String[] newValue = getStringArray(rb, keys(rb), parentCommandQualifiedName, commandName, descriptionKey, null);
                     if (newValue != null) { return this.description(newValue); }
                     for (String name : names()) {
-                        newValue = getStringArray(rb, keys(rb), commandName, CommandSpec.stripPrefix(name), null);
+                        newValue = getStringArray(rb, keys(rb), parentCommandQualifiedName, commandName, CommandSpec.stripPrefix(name), null);
                         if (newValue != null) { return this.description(newValue); }
                     }
                     return self();
@@ -5152,15 +5163,20 @@
                 Builder capacity(Range capacity)   { this.capacity = capacity; return self(); }
 
                 /** Sets the description from the resource bundle, and returns this builder.
-                 * If the resource bundle has no entry for the specified {@code commandName + "." + descriptionKey} or for {@code descriptionKey},
+                 * If the resource bundle has no entry for the specified {@code parentCommandQualifiedName + "." + commandName + "." + descriptionKey}
+                 * or for {@code commandName + "." + descriptionKey} or for {@code descriptionKey},
                  * an attempt is made to find the positional parameter description using {@code paramLabel() + "[" + index() + "]"} as key,
                  * first with the specified {@code commandName + "."} prefix, then without.
+                 * @param parentCommandQualifiedName parent command hierarchy string of the form {@code top.sub.subsub}, may be {@code null}
+                 * @param commandName name of the command this positional parameter belongs to, may be {@code null}
+                 * @param descriptionKey unqualified resource bundle key, may be {@code null}
+                 * @param rb the resource bundle key, may be {@code null}
                  * @see Parameters#descriptionKey()
                  * @since 3.6 */
-                public Builder description(String commandName, String descriptionKey, ResourceBundle rb) {
-                    String[] newValue = getStringArray(rb, keys(rb), commandName, descriptionKey, null);
+                public Builder description(String parentCommandQualifiedName, String commandName, String descriptionKey, ResourceBundle rb) {
+                    String[] newValue = getStringArray(rb, keys(rb), parentCommandQualifiedName, commandName, descriptionKey, null);
                     if (newValue != null) { return this.description(newValue); }
-                    newValue = getStringArray(rb, keys(rb), commandName, paramLabel() + "[" + index() + "]", null);
+                    newValue = getStringArray(rb, keys(rb), parentCommandQualifiedName, commandName, paramLabel() + "[" + index() + "]", null);
                     if (newValue != null) { return this.description(newValue); }
                     return self();
                 }
@@ -5387,16 +5403,19 @@
             for (Enumeration<String> k = rb.getKeys(); k.hasMoreElements(); keys.add(k.nextElement()));
             return keys;
         }
-        private static String[] getStringArray(ResourceBundle rb, Set<String> keys, String cmd, String key, String[] defaultValues) {
+        private static String[] getStringArray(ResourceBundle rb, Set<String> keys, String parentCommandQualifiedName, String cmd, String key, String[] defaultValues) {
             if (rb == null || keys.isEmpty()) { return defaultValues; }
-            List<String> result = addAllWithPrefix(rb, cmd + "." + key, keys, new ArrayList<String>());
+            List<String> result = addAllWithPrefix(rb, parentCommandQualifiedName + "." + cmd + "." + key, keys, new ArrayList<String>());
+            if (!result.isEmpty()) { return result.toArray(new String[0]); }
+            result = addAllWithPrefix(rb, cmd + "." + key, keys, new ArrayList<String>());
             if (!result.isEmpty()) { return result.toArray(new String[0]); }
             addAllWithPrefix(rb, key, keys, result);
             return result.isEmpty() ? defaultValues : result.toArray(new String[0]);
         }
 
-        private static String getString(ResourceBundle rb, Set<String> keys, String cmd, String key, String defaultValue) {
+        private static String getString(ResourceBundle rb, Set<String> keys, String parentCommandQualifiedName, String cmd, String key, String defaultValue) {
             if (rb == null || keys.isEmpty()) { return defaultValue; }
+            if (keys.contains(parentCommandQualifiedName + "." + cmd + "." + key)) { return rb.getString(parentCommandQualifiedName + "." + cmd + "." + key); }
             if (keys.contains(cmd + "." + key)) { return rb.getString(cmd + "." + key); }
             if (keys.contains(key)) { return rb.getString(key); }
             return defaultValue;
@@ -5417,6 +5436,7 @@
             static CommandSpec extractCommandSpec(Object command,
                                                   IFactory factory,
                                                   boolean annotationsAreMandatory,
+                                                  String parentCommandQualifiedName,
                                                   ResourceBundle rb) {
                 Class<?> cls = command.getClass();
                 Tracer t = new Tracer();
@@ -5453,9 +5473,9 @@
                 boolean mixinStandardHelpOptions = false;
                 while (!hierarchy.isEmpty()) {
                     cls = hierarchy.pop();
-                    boolean thisCommandHasAnnotation = updateCommandAttributes(cls, result, factory, rb, getBundleOrNull(cls.getName() + "_Messages"));
+                    boolean thisCommandHasAnnotation = updateCommandAttributes(cls, result, factory, rb, getBundleOrNull(cls.getName() + "_Messages"), parentCommandQualifiedName);
                     hasCommandAnnotation |= thisCommandHasAnnotation;
-                    hasCommandAnnotation |= initFromAnnotatedFields(instance, cls, result, factory);
+                    hasCommandAnnotation |= initFromAnnotatedFields(instance, cls, result, factory, parentCommandQualifiedName);
                     if (cls.isAnnotationPresent(Command.class)) {
                         mixinStandardHelpOptions |= cls.getAnnotation(Command.class).mixinStandardHelpOptions();
                     }
@@ -5465,9 +5485,9 @@
                     Method method = (Method) command;
                     t.debug("Using method %s as command %n", method);
                     commandClassName = method.toString();
-                    hasCommandAnnotation |= updateCommandAttributes(method, result, factory, rb, null);
+                    hasCommandAnnotation |= updateCommandAttributes(method, result, factory, rb, null, parentCommandQualifiedName);
                     result.mixinStandardHelpOptions(method.getAnnotation(Command.class).mixinStandardHelpOptions());
-                    initFromMethodParameters(instance, method, result, factory);
+                    initFromMethodParameters(instance, method, result, factory, parentCommandQualifiedName);
                     // set command name to method name, unless @Command#name is set
                     result.initName(((Method)command).getName());
                 }
@@ -5476,7 +5496,7 @@
                 return result;
             }
 
-            private static boolean updateCommandAttributes(Class<?> cls, CommandSpec commandSpec, IFactory factory, ResourceBundle mandatory, ResourceBundle fallback) {
+            private static boolean updateCommandAttributes(Class<?> cls, CommandSpec commandSpec, IFactory factory, ResourceBundle mandatory, ResourceBundle fallback, String parentCommandQualifiedName) {
                 // superclass values should not overwrite values if both class and superclass have a @Command annotation
                 if (!cls.isAnnotationPresent(Command.class)) {
                     commandSpec.usageMessage.resourceBundle(mandatory);
@@ -5484,15 +5504,16 @@
                 }
 
                 Command cmd = cls.getAnnotation(Command.class);
-                return updateCommandAttributes(cmd, commandSpec, factory, mandatory, fallback);
+                return updateCommandAttributes(cmd, commandSpec, factory, mandatory, fallback, parentCommandQualifiedName);
             }
-            private static boolean updateCommandAttributes(Method method, CommandSpec commandSpec, IFactory factory, ResourceBundle mandatory, ResourceBundle fallback) {
+            private static boolean updateCommandAttributes(Method method, CommandSpec commandSpec, IFactory factory, ResourceBundle mandatory, ResourceBundle fallback, String parentCommandQualifiedName) {
                 Command cmd = method.getAnnotation(Command.class);
-                return updateCommandAttributes(cmd, commandSpec, factory, mandatory, fallback);
+                return updateCommandAttributes(cmd, commandSpec, factory, mandatory, fallback, parentCommandQualifiedName);
             }
-            private static boolean updateCommandAttributes(Command cmd, CommandSpec commandSpec, IFactory factory, ResourceBundle mandatory, ResourceBundle fallback) {
+            private static boolean updateCommandAttributes(Command cmd, CommandSpec commandSpec, IFactory factory, ResourceBundle mandatory, ResourceBundle fallback, String parentCommandQualifiedName) {
+                ResourceBundle actual = mandatory != null ? mandatory : empty(cmd.resourceBundle()) ? fallback : ResourceBundle.getBundle(cmd.resourceBundle());
                 commandSpec.aliases(cmd.aliases());
-                initSubcommands(cmd, commandSpec, factory);
+                initSubcommands(cmd, commandSpec, factory, actual, parentCommandQualifiedName);
 
                 commandSpec.parser().updateSeparator(cmd.separator());
                 commandSpec.updateName(cmd.name());
@@ -5502,19 +5523,15 @@
                 commandSpec.initDefaultValueProvider(cmd.defaultValueProvider(), factory);
                 UsageMessageSpec usageMessage = commandSpec.usageMessage();
                 usageMessage.updateFromCommand(cmd);
-                if (mandatory != null) {
-                    usageMessage.updateFromResourceBundle(mandatory, commandSpec.name);
-                } else {
-                    ResourceBundle rb = empty(cmd.resourceBundle()) ? fallback : ResourceBundle.getBundle(cmd.resourceBundle());
-                    usageMessage.updateFromResourceBundle(rb, commandSpec.name);
-                }
+                usageMessage.updateFromResourceBundle(actual, parentCommandQualifiedName, commandSpec.name);
                 return true;
             }
-            private static void initSubcommands(Command cmd, CommandSpec parent, IFactory factory) {
+            private static void initSubcommands(Command cmd, CommandSpec parent, IFactory factory, ResourceBundle rb, String parentCommandQualifiedName) {
                 for (Class<?> sub : cmd.subcommands()) {
                     try {
                         if (Help.class == sub) { throw new InitializationException(Help.class.getName() + " is not a valid subcommand. Did you mean " + HelpCommand.class.getName() + "?"); }
-                        CommandLine subcommandLine = toCommandLine(factory.create(sub), factory);
+                        CommandSpec subSpec = CommandSpec.forAnnotatedObject(factory.create(sub), factory, parentCommandQualifiedName, rb);
+                        CommandLine subcommandLine = toCommandLine(subSpec, factory);
                         parent.addSubcommand(subcommandName(sub), subcommandLine);
                         initParentCommand(subcommandLine.getCommandSpec().userObject(), parent.userObject());
                     }
@@ -5555,17 +5572,17 @@
                 }
                 return subCommand.name();
             }
-            private static boolean initFromAnnotatedFields(Object scope, Class<?> cls, CommandSpec receiver, IFactory factory) {
+            private static boolean initFromAnnotatedFields(Object scope, Class<?> cls, CommandSpec receiver, IFactory factory, String parentCommandQualifiedName) {
                 boolean result = false;
                 for (Field field : cls.getDeclaredFields()) {
-                    result |= initFromAnnotatedTypedMembers(TypedMember.createIfAnnotated(field, scope), receiver, factory);
+                    result |= initFromAnnotatedTypedMembers(TypedMember.createIfAnnotated(field, scope), receiver, factory, parentCommandQualifiedName);
                 }
                 for (Method method : cls.getDeclaredMethods()) {
-                    result |= initFromAnnotatedTypedMembers(TypedMember.createIfAnnotated(method, scope), receiver, factory);
+                    result |= initFromAnnotatedTypedMembers(TypedMember.createIfAnnotated(method, scope), receiver, factory, parentCommandQualifiedName);
                 }
                 return result;
             }
-            private static boolean initFromAnnotatedTypedMembers(TypedMember member, CommandSpec receiver, IFactory factory) {
+            private static boolean initFromAnnotatedTypedMembers(TypedMember member, CommandSpec receiver, IFactory factory, String parentCommandQualifiedName) {
                 boolean result = false;
                 if (member == null) { return result; }
                 if (member.isMixin()) {
@@ -5581,9 +5598,9 @@
                     validateArgSpecField(member);
                     ResourceBundle rb = receiver.usageMessage.resourceBundle();
                     String name = receiver.name();
-                    if (member.isOption())         { receiver.addOption(ArgsReflection.extractOptionSpec(member, factory, name, rb)); }
-                    else if (member.isParameter()) { receiver.addPositional(ArgsReflection.extractPositionalParamSpec(member, factory, name, rb)); }
-                    else                           { receiver.addPositional(ArgsReflection.extractUnannotatedPositionalParamSpec(member, factory, name, rb)); }
+                    if (member.isOption())         { receiver.addOption(ArgsReflection.extractOptionSpec(member, factory, parentCommandQualifiedName, name, rb)); }
+                    else if (member.isParameter()) { receiver.addPositional(ArgsReflection.extractPositionalParamSpec(member, factory, parentCommandQualifiedName, name, rb)); }
+                    else                           { receiver.addPositional(ArgsReflection.extractUnannotatedPositionalParamSpec(member, factory, parentCommandQualifiedName, name, rb)); }
                 }
                 if (member.isInjectSpec()) {
                     validateInjectSpec(member);
@@ -5591,7 +5608,7 @@
                 }
                 return result;
             }
-            private static boolean initFromMethodParameters(Object scope, Method method, CommandSpec receiver, IFactory factory) {
+            private static boolean initFromMethodParameters(Object scope, Method method, CommandSpec receiver, IFactory factory, String parentCommandQualifiedName) {
                 boolean result = false;
                 int optionCount = 0;
                 for (int i = 0, count = method.getParameterTypes().length; i < count; i++) {
@@ -5601,7 +5618,7 @@
                     } else {
                         param.position = i - optionCount;
                     }
-                    result |= initFromAnnotatedTypedMembers(new TypedMember(param, scope), receiver, factory);
+                    result |= initFromAnnotatedTypedMembers(new TypedMember(param, scope), receiver, factory, parentCommandQualifiedName);
                 }
                 return result;
             }
@@ -5690,7 +5707,7 @@
         /** Helper class to reflectively create OptionSpec and PositionalParamSpec objects from annotated elements.
          * Package protected for testing. CONSIDER THIS CLASS PRIVATE.  */
         static class ArgsReflection {
-            static OptionSpec extractOptionSpec(TypedMember member, IFactory factory, String commandName, ResourceBundle rb) {
+            static OptionSpec extractOptionSpec(TypedMember member, IFactory factory, String parentCommandQualifiedName, String commandName, ResourceBundle rb) {
                 Option option = member.getAnnotation(Option.class);
                 OptionSpec.Builder builder = OptionSpec.builder(option.names());
                 initCommon(builder, member);
@@ -5711,14 +5728,14 @@
                 builder.paramLabel(inferLabel(option.paramLabel(), member.name(), member.getType(), elementTypes));
                 builder.hideParamSyntax(option.hideParamSyntax());
                 builder.description(option.description());
-                builder.description(commandName, option.descriptionKey(), rb);
+                builder.description(parentCommandQualifiedName, commandName, option.descriptionKey(), rb);
                 builder.splitRegex(option.split());
                 builder.hidden(option.hidden());
                 builder.defaultValue(option.defaultValue());
                 builder.converters(DefaultFactory.createConverter(factory, option.converter()));
                 return builder.build();
             }
-            static PositionalParamSpec extractPositionalParamSpec(TypedMember member, IFactory factory, String commandName, ResourceBundle rb) {
+            static PositionalParamSpec extractPositionalParamSpec(TypedMember member, IFactory factory, String parentCommandQualifiedName, String commandName, ResourceBundle rb) {
                 PositionalParamSpec.Builder builder = PositionalParamSpec.builder();
                 initCommon(builder, member);
                 Range arity = Range.parameterArity(member);
@@ -5734,7 +5751,7 @@
                 builder.paramLabel(inferLabel(parameters.paramLabel(), member.name(), member.getType(), elementTypes));
                 builder.hideParamSyntax(parameters.hideParamSyntax());
                 builder.description(parameters.description());
-                builder.description(commandName, parameters.descriptionKey(), rb);
+                builder.description(parentCommandQualifiedName, commandName, parameters.descriptionKey(), rb);
                 builder.splitRegex(parameters.split());
                 builder.hidden(parameters.hidden());
                 builder.defaultValue(parameters.defaultValue());
@@ -5745,7 +5762,7 @@
                 }
                 return builder.build();
             }
-            static PositionalParamSpec extractUnannotatedPositionalParamSpec(TypedMember member, IFactory factory, String commandName, ResourceBundle rb) {
+            static PositionalParamSpec extractUnannotatedPositionalParamSpec(TypedMember member, IFactory factory, String parentCommandQualifiedName, String commandName, ResourceBundle rb) {
                 PositionalParamSpec.Builder builder = PositionalParamSpec.builder();
                 initCommon(builder, member);
                 Range arity = Range.parameterArity(member);
@@ -5760,7 +5777,7 @@
                 builder.paramLabel(inferLabel(null, member.name(), member.getType(), elementTypes));
                 builder.hideParamSyntax(false);
                 builder.description(new String[0]);
-                builder.description(commandName, "", rb);
+                builder.description(parentCommandQualifiedName, commandName, "", rb);
                 builder.splitRegex("");
                 builder.hidden(false);
                 builder.defaultValue(null);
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
@@ -18,11 +18,8 @@
 import org.junit.Rule;
 import org.junit.Test;
 import org.junit.contrib.java.lang.system.ProvideSystemProperty;
-import org.junit.contrib.java.lang.system.SystemErrRule;
-import org.junit.contrib.java.lang.system.SystemOutRule;
 
 import static org.junit.Assert.*;
-import static picocli.HelpTestUtil.usageString;
 
 /**
  * Tests internationalization (i18n) and localization (l12n)-related functionality.
@@ -32,12 +29,6 @@
     @Rule
     public final ProvideSystemProperty ansiOFF = new ProvideSystemProperty("picocli.ansi", "false");
 
-    @Rule
-    public final SystemErrRule systemErrRule = new SystemErrRule().enableLog().muteForSuccessfulTests();
-
-    @Rule
-    public final SystemOutRule systemOutRule = new SystemOutRule().enableLog().muteForSuccessfulTests();
-
     @Test
     public void testLocalizedCommandWithResourceBundle() {
         String expected = String.format("" +
@@ -152,4 +143,17 @@
                 "sub footer%n");
         assertEquals(expected, new CommandLine(new I18nSubclassBean2()).getUsageMessage());
     }
+
+    @Test
+    public void testCommandHierarchyWithSharedResourceBundle_TopCommand() {
+        String expected = String.format("");
+        assertEquals(expected, new CommandLine(new I18nCommand()).getUsageMessage());
+    }
+
+    @Test
+    public void testCommandHierarchyWithSharedResourceBundle_SubCommand() {
+        String expected = String.format("");
+        assertEquals(expected, new CommandLine(new I18nSubcommand()).getUsageMessage());
+    }
+
 }
```

----
I18nCommand

```
package picocli;

import picocli.CommandLine.Command;
import picocli.CommandLine.Option;
import picocli.CommandLine.Parameters;

@Command(name = "i18l-top",
        resourceBundle = "picocli.SharedMessages",
        subcommands = {CommandLine.HelpCommand.class, I18nSubcommand.class },
        mixinStandardHelpOptions = true,
        description = {"orig desc 1", "orig desc 2", "orig desc 3"},
        descriptionHeading = "orig desc heading%n",
        header = {"orig header 1", "orig header 2", "orig header 3"},
        headerHeading = "orig header heading%n",
        footer = {"orig footer 1", "orig footer 2", "orig footer 3"},
        footerHeading = "orig footer heading%n",
        commandListHeading = "Orig command list heading%n",
        optionListHeading = "Orig option list heading%n",
        parameterListHeading = "Orig param list heading%n")
public class I18nCommand {
    @Option(names = {"-x", "--xxx"})
    String x;

    @Option(names = {"-y", "--yyy"}, description = {"orig yyy description 1", "orig yyy description 2"})
    String y;

    @Option(names = {"-z", "--zzz"}, description = "orig zzz description")
    String z;

    @Parameters(index = "0")
    String param0;

    @Parameters(index = "1", description = "orig param1 description")
    String param1;
}
```

I18nSubcommand

```
package picocli;

import picocli.CommandLine.Command;
import picocli.CommandLine.Option;
import picocli.CommandLine.Parameters;

@Command(name = "i18l-sub",
        resourceBundle = "picocli.SharedMessages",
        subcommands = CommandLine.HelpCommand.class,
        mixinStandardHelpOptions = true,
        description = {"orig desc 1", "orig desc 2", "orig desc 3"},
        descriptionHeading = "orig desc heading%n",
        header = {"orig header 1", "orig header 2", "orig header 3"},
        headerHeading = "orig header heading%n",
        footer = {"orig footer 1", "orig footer 2", "orig footer 3"},
        footerHeading = "orig footer heading%n",
        commandListHeading = "Orig command list heading%n",
        optionListHeading = "Orig option list heading%n",
        parameterListHeading = "Orig param list heading%n")
public class I18nSubcommand {
    @Option(names = {"-x", "--xxx"})
    String x;

    @Option(names = {"-y", "--yyy"}, description = {"orig yyy description 1", "orig yyy description 2"})
    String y;

    @Option(names = {"-z", "--zzz"}, description = "orig zzz description")
    String z;

    @Parameters(index = "0")
    String param0;

    @Parameters(index = "1", description = "orig param1 description")
    String param1;
}
```

SharedMessages.properties

```
usage.headerHeading = Shared header heading%n
i18l-top.usage.headerHeading = i18l-top header heading%n
i18l-sub.usage.headerHeading = i18l-sub header heading%n
usage.header   = Shared header first line
usage.header.0 = Shared header second line
i18l-top.usage.descriptionHeading = i18l-top description heading:%n
i18l-sub.usage.descriptionHeading = i18l-sub description heading:%n
usage.description.0 = Shared description 0
usage.description.1 = Shared description 1
usage.description.2 = Shared description 2
usage.footerHeading = Shared footer heading%n
usage.footer = Shared footer

i18l-top.usage.footer = footer for i18l-top
i18l-sub.usage.footer = footer for i18l-sub

help = Shared help option description.
i18l-sub.<main\u0020class>.version = Special version for i18l-sub.

x = shared X option description
i18l-top.x = X option description for i18l-top
i18l-sub.x = X option description for i18l-sub

i18l-top.<param0>[0] = param0 desc for i18l-top
i18l-sub.<param0>[0] = param0 desc for i18l-sub

<param1>[1].0 = shared param1 desc line 0
<param1>[1].1 = shared param1 desc line 1

help.header = Shared HELP command header
i18l-top.help.header = i18l-top HELP command header


```

