```
Index: RELEASE-NOTES.md
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- RELEASE-NOTES.md	(date 1553001010902)
+++ RELEASE-NOTES.md	(date 1553001010902)
@@ -29,11 +29,20 @@
 
 * mutually exclusive options
 * options that must co-occur (dependent options)
-* option grouping in the usage help message
+* option sections in the usage help message
 * repeating composite arguments
 
 #### Mutually Exclusive Options
 
+The example below defines a command with mutually exclusive options `-a`, `-b` and `-c`.
+The synopsis of this command is rendered as `<main class> (-a=<a> | -b=<b> | -c=<c>)`.
+
+Note that the options are defined as `required = true`; this means required _within the group_, not required within the command.
+
+The group itself has a `multiplicity` attribute that defines how many times the group may be specified within the command.
+The default is `multiplicity = "0..1"`, meaning that by default a group may be omitted or specified once.
+In this example the group has `multiplicity = "1"`, so one of the options must occur on the command line.
+
 ```java
 public class MutuallyExclusiveOptions {
 
@@ -41,9 +50,9 @@
     Exclusive exclusive;
 
     static class Exclusive {
-        @Option(names = "-a") int a;
-        @Option(names = "-b") int b;
-        @Option(names = "-c") int c;
+        @Option(names = "-a", required = true) int a;
+        @Option(names = "-b", required = true) int b;
+        @Option(names = "-c", required = true) int c;
     }
 
     public static void main(String[] args) {
@@ -53,24 +62,45 @@
         try {
             cmd.parseArgs("-a=1", "-b=2");
         } catch (MutuallyExclusiveArgsException ex) {
-            assert "Error: -a=<a>, -b=<b> are mutually dependent (specify only one)".equals(ex.getMessage());
+            assert "Error: -a=<a>, -b=<b> are mutually dependent (specify only one)"
+                    .equals(ex.getMessage());
         }
     }
 }
 ```
 
-#### Co-occurring (dependent) Options
+For the above group, the following input is valid:
+
+```
+# with any of the options in the group:
+<main class> -a=1
+<main class> -b=1
+<main class> -c=1
+```
+
+Any other combination of options, or the absence of options, is invalid.
+
+#### Co-occurring (Dependent) Options
+
+The example below sets `exclusive = false`, and defines a command with dependent options `-a`, `-b` and `-c` that must co-occur.
+The synopsis of this command is rendered as `<main class> [-a=<a> -b=<b> -c=<c>]`.
+
+Note that the options are defined as `required = true`; this means required _within the group_, not required within the command.
+
+The group itself has a `multiplicity` attribute that defines how many times the group may be specified within the command.
+In this example the group has the default multiplicity, `multiplicity = "0..1"`, meaning that the group may be omitted or specified once.
+
 
 ```java
 public class DependentOptions {
 
-    @ArgGroup(exclusive = false, multiplicity = "1")
+    @ArgGroup(exclusive = false)
     Dependent dependent;
 
     static class Dependent {
-        @Option(names = "-a") int a;
-        @Option(names = "-b") int b;
-        @Option(names = "-c") int c;
+        @Option(names = "-a", required = true) int a;
+        @Option(names = "-b", required = true) int b;
+        @Option(names = "-c", required = true) int c;
     }
 
     public static void main(String[] args) {
@@ -86,6 +116,111 @@
 }
 ```
 
+#### Option Sections in Usage Help
+
+The example below uses groups to define options sections in the usage help.
+When a group has a non-null `heading` (or `headingKey`), the options in the group are given the specified heading in the usage help message.
+The `headingKey` attribute can be used to get the heading text from the command's resource bundle.
+
+In this example, the groups are non-validating (`validate = false`), so the grouping is for display purposes only.
+
+
+```java
+@Command(name = "sectiondemo", description = "Section demo")
+public class OptionSectionDemo {
+
+    @ArgGroup(validate = false, heading = "This is the first section%n")
+    Section1 section1;
+
+    static class Section1 {
+        @Option(names = "-a", description = "Option A") int a;
+        @Option(names = "-b", description = "Option B") int b;
+        @Option(names = "-c", description = "Option C") int c;
+    }
+
+    @ArgGroup(validate = false, heading = "This is the second section%n")
+    Section2 section2;
+
+    static class Section2 {
+        @Option(names = "-x", description = "Option X") int x;
+        @Option(names = "-y", description = "Option Y") int y;
+        @Option(names = "-z", description = "Option X") int z;
+    }
+
+    public static void main(String[] args) {
+        new CommandLine(new OptionSectionDemo()).usage(System.out);
+    }
+}
+```
+
+This prints the following usage help message:
+```
+Usage: sectiondemo [-a=<a>] [-b=<b>] [-c=<c>] [-x=<x>] [-y=<y>] [-z=<z>]
+Section demo
+This is the first section
+  -a=<a>    Option A
+  -b=<b>    Option B
+  -c=<c>    Option C
+This is the second section
+  -x=<x>    Option X
+  -y=<y>    Option Y
+  -z=<z>    Option X
+```
+
+#### Repeating Composite Argument Groups
+
+The below example shows how groups can be composed of other groups, and how arrays and collections can be used to capture repeating groups (with a `multiplicity` greater than one).
+
+```java
+public class CompositeGroupDemo {
+
+    static class Dependent {
+        @Option(names = "-a", required = true) int a;
+        @Option(names = "-b", required = true) int b;
+        @Option(names = "-c", required = true) int c;
+    }
+
+    static class Exclusive {
+        @Option(names = "-x", required = true) boolean x;
+        @Option(names = "-y", required = true) boolean y;
+        @Option(names = "-z", required = true) boolean z;
+    }
+
+    @ArgGroup(exclusive = false, multiplicity = "1..*")
+    List<Composite> composites;
+
+    static class Composite {
+        @ArgGroup(exclusive = false, multiplicity = "1")
+        Dependent dependent;
+
+        @ArgGroup(exclusive = true, multiplicity = "1")
+        Exclusive exclusive;
+    }
+
+    public static void main(String[] args) {
+        CompositeGroupDemo example = new CompositeGroupDemo();
+        CommandLine cmd = new CommandLine(example);
+
+        cmd.parseArgs("-x", "-a=1", "-b=1", "-c=1", "-a=2", "-b=2", "-c=2", "-y");
+        assert example.composites.size() == 2;
+
+        Composite c1 = example.composites.get(0);
+        assert c1.exclusive.x;
+        assert c1.dependent.a == 1;
+        assert c1.dependent.b == 1;
+        assert c1.dependent.c == 1;
+
+        Composite c2 = example.composites.get(1);
+        assert c2.exclusive.y;
+        assert c2.dependent.a == 2;
+        assert c2.dependent.b == 2;
+        assert c2.dependent.c == 2;
+    }
+}
+```
+
+
+
 ## <a name="4.0.0-alpha-1-fixes"></a> Fixed issues
 - [#643] Change `%` to `%%` when using `${DEFAULT-VALUE}` in option description. Thanks to [Steffen Rehberg](https://github.com/StefRe) for the pull request. 
 - [#638] Document fallback descriptionKey for options and parameters in user manual. Thanks to [Mikusch](https://github.com/Mikusch) for the suggestion.
```




aaa

```
Index: src/main/java/picocli/CommandLine.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/main/java/picocli/CommandLine.java	(date 1553005660916)
+++ src/main/java/picocli/CommandLine.java	(date 1553005660916)
@@ -2479,8 +2479,10 @@
 
         /**
          * Indicates whether this option is required. By default this is false.
-         * If an option is required, but a user invokes the program without specifying the required option,
-         * a {@link MissingParameterException} is thrown from the {@link #parse(String...)} method.
+         * <p>If an option is required, but a user invokes the program without specifying the required option,
+         * a {@link MissingParameterException} is thrown from the {@link #parse(String...)} method.</p>
+         * <p>Required options that are part of a {@linkplain ArgGroup group} are required <em>within the group</em>, not required within the command:
+         * the group's {@linkplain ArgGroup#multiplicity() multiplicity} determines whether the group itself is required or optional.</p>
          * @return whether this option is required
          */
         boolean required() default false;
@@ -2823,6 +2825,9 @@
          * {@link MissingParameterException} is thrown by the {@link #parse(String...)} method.
          * <p>The default depends on the type of the parameter: booleans require no parameters, arrays and Collections
          * accept zero to any number of parameters, and any other type accepts one parameter.</p>
+         * <p>For single-value parameters, setting {@code arity = "0..1"} makes a positional parameter optional, while setting {@code arity = "1"} makes it required.</p>
+         * <p>Required parameters that are part of a {@linkplain ArgGroup group} are required <em>within the group</em>, not required within the command:
+         * the group's {@linkplain ArgGroup#multiplicity() multiplicity} determines whether the group itself is required or optional.</p>
          * @return the range of minimum and maximum parameters accepted by this command
          */
         String arity() default "";
@@ -3348,18 +3353,19 @@
         int usageHelpWidth() default 80;
     }
     /** A {@code Command} may define one or more {@code ArgGroups}: a group of options, positional parameters or a mixture of the two.
-     * Groups can be used:
+     * Groups can be used to:
      * <ul>
-     *     <li>to define mutually exclusive arguments. By default, options and positional parameters
-     *     in a group are mutually exclusive unless you set {@link #exclusive() exclusive = false}.
-     *     Picocli will throw a {@link MutuallyExclusiveArgsException} if the command line arguments contain multiple arguments that are mutually exclusive.</li>
-     *     <li>to define a set of arguments that must co-occur. Set {@link #exclusive() exclusive = false}
+     *     <li>define <b>mutually exclusive</b> arguments. By default, options and positional parameters
+     *     in a group are mutually exclusive. This can be controlled with the {@link #exclusive() exclusive} attribute.
+     *     Picocli will throw a {@link MutuallyExclusiveArgsException} if the command line contains multiple arguments that are mutually exclusive.</li>
+     *     <li>define a set of arguments that <b>must co-occur</b>. Set {@link #exclusive() exclusive = false}
      *     to define a group of options and positional parameters that must always be specified together.
      *     Picocli will throw a {@link MissingParameterException MissingParameterException} if not all the options and positional parameters in a co-occurring group are specified together.</li>
-     *     <li>to create option sections in the usage help message.
+     *     <li>create an <b>option section</b> in the usage help message.
      *     To be shown in the usage help message, a group needs to have a {@link #heading() heading} (which may come from a {@linkplain #headingKey() resource bundle}).
-     *     Groups without a heading are just used for validation and do not change the usage help message.
+     *     Groups without a heading are only used for validation.
      *     Set {@link #validate() validate = false} for groups whose purpose is only to customize the usage help message.</li>
+     *     <li>define <b>composite repeating argument groups</b>. Groups may contain other groups to create composite groups.</li>
      * </ul>
      * <p>Groups may be optional ({@code multiplicity = "0..1"}), required ({@code multiplicity = "1"}), or repeating groups ({@code multiplicity = "0..*"} or {@code multiplicity = "1..*"}).
      * For a group of mutually exclusive arguments, making the group required means that one of the arguments in the group must appear on the command line, or a {@link MissingParameterException MissingParameterException} is thrown.
@@ -3371,6 +3377,20 @@
      * <li>When the parent group is a co-occurring group, all subgroups must be present.</li>
      * <li>When the parent group is required, at least one subgroup must be present.</li>
      * </ul>
+     * <p>
+     * Below is an example of an {@code ArgGroup} defining a set of dependent options that must occur together.
+     * All options are required <em>within the group</em>, while the group itself is optional:</p>
+     * <pre>
+     * public class DependentOptions {
+     *     &#064;ArgGroup(exclusive = false, multiplicity = "0..1")
+     *     Dependent group;
+     *
+     *     static class Dependent {
+     *         &#064;Option(names = "-a", required = true) int a;
+     *         &#064;Option(names = "-b", required = true) int b;
+     *         &#064;Option(names = "-c", required = true) int c;
+     *     }
+     * }</pre>
      * @see ArgGroupSpec
      * @since 4.0 */
     @Retention(RetentionPolicy.RUNTIME)
@@ -3394,9 +3414,9 @@
          * For a group of co-occurring arguments, making the group required means that all arguments in the group must appear on the command line.
          * Ignored if {@link #validate()} is {@code false}. */
         String multiplicity() default "0..1";
-        /** Determines whether picocli should validate the rules of this group ({@code true} by default):
-         * for a mutually exclusive group validation means verifying that no more than one arguments in the group is specified on the command line;
-         * for a co-ocurring group validation means verifying that all arguments in the group are specified on the command line.
+        /** Determines whether picocli should validate the rules of this group ({@code true} by default).
+         * For a mutually exclusive group validation means verifying that no more than one elements of the group is specified on the command line;
+         * for a co-ocurring group validation means verifying that all elements of the group are specified on the command line.
          * Set {@link #validate() validate = false} for groups whose purpose is only to customize the usage help message.
          * @see #multiplicity()
          * @see #heading() */
@@ -4133,8 +4153,6 @@
              * @return this CommandSpec for method chaining
              * @throws DuplicateOptionAnnotationsException if any of the names of the specified option is the same as the name of another option */
             public CommandSpec addOption(OptionSpec option) {
-                args.add(option);
-                options.add(option);
                 for (String name : option.names()) { // cannot be null or empty
                     OptionSpec existing = optionsByNameMap.put(name, option);
                     if (existing != null) { /* was: && !existing.equals(option)) {*/ // since 4.0 ArgGroups: an option cannot be in multiple groups
@@ -4142,10 +4160,8 @@
                     }
                     if (name.length() == 2 && name.startsWith("-")) { posixOptionsByKeyMap.put(name.charAt(1), option); }
                 }
-                if (option.required() && option.group() == null) { requiredArgs.add(option); }
-                option.messages(usageMessage().messages());
-                option.commandSpec = this;
-                return this;
+                options.add(option);
+                return addArg(option);
             }
             /** Adds the specified positional parameter spec to the list of configured arguments to expect.
              * The positional parameter's {@linkplain PositionalParamSpec#description()} may
@@ -4155,11 +4171,14 @@
              * @param positional the positional parameter spec to add
              * @return this CommandSpec for method chaining */
             public CommandSpec addPositional(PositionalParamSpec positional) {
-                args.add(positional);
                 positionalParameters.add(positional);
-                if (positional.required() && positional.group() == null) { requiredArgs.add(positional); }
-                positional.messages(usageMessage().messages());
-                positional.commandSpec = this;
+                return addArg(positional);
+            }
+            private CommandSpec addArg(ArgSpec arg) {
+                args.add(arg);
+                if (arg.required() && arg.group() == null) { requiredArgs.add(arg); }
+                arg.messages(usageMessage().messages());
+                arg.commandSpec = this;
                 return this;
             }
 
@@ -6540,9 +6559,15 @@
 
             Object userObject() { try { return getter.get(); } catch (Exception ex) { return ex.toString(); } }
 
-            /** Return the options and positional parameters in this group; may be empty but not {@code null}. */
-            public Set<ArgSpec> args() {
-                return args;
+            /** Returns the options and positional parameters in this group; may be empty but not {@code null}. */
+            public Set<ArgSpec> args() { return args; }
+            /** Returns the required options and positional parameters in this group; may be empty but not {@code null}. */
+            public Set<ArgSpec> requiredArgs() {
+                Set<ArgSpec> result = new LinkedHashSet<ArgSpec>(args);
+                for (Iterator<ArgSpec> iter = result.iterator(); iter.hasNext(); ) {
+                    if (!iter.next().required()) { iter.remove(); }
+                }
+                return Collections.unmodifiableSet(result);
             }
 
             /** Returns the list of positional parameters configured for this group.
@@ -6711,15 +6736,16 @@
             }
 
             /** Throws an exception if the constraints in this group are not met by the specified match. */
-            void validateConstraints(ParseResult parseResult, Collection<ArgSpec> matched) {
+            void validateConstraints(ParseResult parseResult) {
                 if (!validate()) { return; }
                 CommandLine commandLine = parseResult.commandSpec().commandLine();
 
                 // first validate args in this group
-                validationResult = validateArgs(commandLine, matched);
+                validationResult = validateArgs(commandLine, parseResult);
                 // TODO to support complex scenarios where groups have positional params at the same index
-                // TODO as command-local positional params, we need to remove the command-local matches
-                // TODO for the overlapping indexes when a MatchedGroupMultiple is matched
+                //   as command-local positional params, we need to remove the command-local matches
+                //   for the overlapping indexes when a MatchedGroupMultiple is matched
+
 //                if (validationResult == GroupValidationResult.FAILURE_PARTIAL) { // part of optional group was specified
 //                    Set<ArgSpec> intersection = new LinkedHashSet<ArgSpec>(this.args());
 //                    intersection.retainAll(matched);
@@ -6745,17 +6771,17 @@
                     commandLine.interpreter.maybeThrow(validationException); // composite parent validations cannot succeed anyway
                 }
                 // then validate sub groups
-                EnumSet<GroupValidationResult> validationResults = validateSubgroups(parseResult, matched);
+                EnumSet<GroupValidationResult> validationResults = validateSubgroups(parseResult);
                 if (GroupValidationResult.containsBlockingFailure(validationResults)) {
                     commandLine.interpreter.maybeThrow(validationException); // composite parent validations cannot succeed anyway
                 }
-                int matchCount = matchCount(parseResult.matchedGroups());
+                int matchCount = matchCount(parseResult.matchedGroups().get(this));
                 // note: matchCount == 0 if only subgroup(s) are matched for a group without args (subgroups-only)
                 boolean checkMinimum = matchCount > 0 || !args().isEmpty();
                 if (checkMinimum && matchCount < multiplicity().min) {
                     if (validationResult.success()) {
                         validationResult = matchCount == 0 ? GroupValidationResult.FAILURE_ABSENT: GroupValidationResult.FAILURE_PARTIAL;
-                        int partialMatchCount = matchCount(parseResult.partiallyMatchedGroups());
+                        int partialMatchCount = matchCount(parseResult.partiallyMatchedGroups().values());
                         validationException = new MissingParameterException(commandLine, args(),
                                 "Error: Group: " + synopsis() + " must be specified " + multiplicity().min + " times but was only fully matched " + matchCount + " times and partially matched " + partialMatchCount + " times: " + parseResult.partiallyMatchedGroupsDescription());
                     }
@@ -6771,7 +6797,8 @@
                 }
             }
 
-            private int matchCount(List<ParseResult.MatchedGroup> matchedGroups) {
+            private int matchCount(Collection<ParseResult.MatchedGroup> matchedGroups) {
+                if (matchedGroups == null) { return 0; }
                 int result = 0;
                 for (ParseResult.MatchedGroup matchedGroup : matchedGroups) {
                     if (this == matchedGroup.group()) {
@@ -6781,10 +6808,10 @@
                 return result;
             }
 
-            private EnumSet<GroupValidationResult> validateSubgroups(ParseResult parseResult, Collection<ArgSpec> matched) {
+            private EnumSet<GroupValidationResult> validateSubgroups(ParseResult parseResult) {
                 EnumSet<GroupValidationResult> validationResults = EnumSet.of(validationResult);
                 if (subgroups().isEmpty()) { return validationResults; }
-                for (ArgGroupSpec subgroup : subgroups()) { subgroup.validateConstraints(parseResult, matched);}
+                for (ArgGroupSpec subgroup : subgroups()) { subgroup.validateConstraints(parseResult);}
 
                 int elementCount = args().size() + subgroups().size();
                 int presentCount = validationResult.present() ? 1 : 0;
@@ -6799,20 +6826,36 @@
                 return validationResults;
             }
 
-            private GroupValidationResult validateArgs(CommandLine commandLine, Collection<ArgSpec> matched) {
-                if (args().isEmpty()) { return GroupValidationResult.SUCCESS_ABSENT; }
-                Set<ArgSpec> intersection = new LinkedHashSet<ArgSpec>(this.args());
-                intersection.retainAll(matched);
-                int presentCount = intersection.size();
-                Set<ArgSpec> missing = new LinkedHashSet<ArgSpec>(this.args());
-                missing.removeAll(matched);
-                boolean haveMissing = !missing.isEmpty();
-                boolean someButNotAllSpecified = haveMissing && !intersection.isEmpty();
-                String exclusiveElements = ArgSpec.describe(intersection);
-                String requiredElements = ArgSpec.describe(args());
-                String missingElements = ArgSpec.describe(missing);
+            private GroupValidationResult validateArgs(CommandLine commandLine, ParseResult parseResult) {
+                GroupValidationResult result = GroupValidationResult.SUCCESS_ABSENT;
+                if (args().isEmpty()) { return result; }
+                List<ParseResult.MatchedGroup> matchedGroups = parseResult.matchedGroups(this);
+                for (ParseResult.MatchedGroup matchedGroup : matchedGroups) {
+                    result = validateArgs(commandLine, result, matchedGroup);
+                    if (result.blockingFailure()) { return result; }
+                }
+                result = validateArgs(commandLine, result, parseResult.partiallyMatchedGroups().get(this));
+                return result;
+            }
+
+            private GroupValidationResult validateArgs(CommandLine commandLine, GroupValidationResult result, ParseResult.MatchedGroup matchedGroup) {
+                if (matchedGroup == null) { return result; }
+                for (ParseResult.MatchedGroupMultiple multiple : matchedGroup.multiples()) {
+                    Set<ArgSpec> intersection = new LinkedHashSet<ArgSpec>(this.args());
+                    intersection.retainAll(multiple.matchedValues.keySet());
+                    int presentCount = intersection.size();
+                    Set<ArgSpec> missing = new LinkedHashSet<ArgSpec>(this.requiredArgs());
+                    missing.removeAll(multiple.matchedValues.keySet());
+                    boolean haveMissing = !missing.isEmpty();
+                    boolean someButNotAllSpecified = haveMissing && !intersection.isEmpty();
+                    String exclusiveElements = ArgSpec.describe(intersection);
+                    String requiredElements = ArgSpec.describe(requiredArgs());
+                    String missingElements = ArgSpec.describe(missing);
 
-                return validate(commandLine, presentCount, haveMissing, someButNotAllSpecified, exclusiveElements, requiredElements, missingElements);
+                    result = validate(commandLine, presentCount, haveMissing, someButNotAllSpecified, exclusiveElements, requiredElements, missingElements);
+                    if (result.blockingFailure()) { return result; }
+                }
+                return result;
             }
 
             private GroupValidationResult validate(CommandLine commandLine, int presentCount, boolean haveMissing, boolean someButNotAllSpecified, String exclusiveElements, String requiredElements, String missingElements) {
@@ -7754,6 +7797,7 @@
                 }
                 return result;
             }
+            @SuppressWarnings("unchecked")
             private static boolean initFromAnnotatedTypedMembers(TypedMember member,
                                                                  CommandSpec commandSpec,
                                                                  ArgGroupSpec.Builder groupBuilder,
@@ -7817,6 +7861,7 @@
                 }
                 return result;
             }
+            @SuppressWarnings("unchecked")
             private static void validateArgSpecMember(TypedMember member) {
                 if (!member.isArgSpec()) { throw new IllegalStateException("Bug: validateArgSpecMember() should only be called with an @Option or @Parameters member"); }
                 if (member.isOption()) {
@@ -7841,6 +7886,7 @@
                     throw new InitializationException(className + " is not a group: it has no @Option or @Parameters annotations");
                 }
             }
+            @SuppressWarnings("unchecked")
             private static void validateInjectSpec(TypedMember member) {
                 if (!member.isInjectSpec()) { throw new IllegalStateException("Bug: validateInjectSpec() should only be called with @Spec members"); }
                 assertNoDuplicateAnnotations(member, Spec.class, Parameters.class, Option.class, Unmatched.class, Mixin.class, ArgGroup.class);
@@ -8007,8 +8053,8 @@
         static class ObjectScope implements IScope {
             private Object value;
             public ObjectScope(Object value) { this.value = value; }
-            public <T> T get() { return (T) value; }
-            public <T> T set(T value) { T old = (T) this.value; this.value = value; return old; }
+            @SuppressWarnings("unchecked") public <T> T get() { return (T) value; }
+            @SuppressWarnings("unchecked") public <T> T set(T value) { T old = (T) this.value; this.value = value; return old; }
             public static Object tryGet(IScope scope) {
                 try {
                     return scope.get();
@@ -8030,8 +8076,8 @@
         private final List<String> unmatched;
         private final List<List<PositionalParamSpec>> matchedPositionalParams;
         private final List<Exception> errors;
-        private final List<MatchedGroup> matchedGroups;
-        private final List<MatchedGroup> partiallyMatchedGroups;
+        private final Map<ArgGroupSpec, List<MatchedGroup>> matchedGroups;
+        private final Map<ArgGroupSpec, MatchedGroup> partiallyMatchedGroups;
         final List<Object> tentativeMatch;
 
         private final ParseResult subcommand;
@@ -8050,19 +8096,22 @@
             usageHelpRequested = builder.usageHelpRequested;
             versionHelpRequested = builder.versionHelpRequested;
             tentativeMatch = builder.nowProcessing;
-            matchedGroups = Collections.unmodifiableList(new ArrayList<MatchedGroup>(builder.matchedGroups));
-            partiallyMatchedGroups = Collections.unmodifiableList(new ArrayList<MatchedGroup>(builder.partiallyMatchedGroups));
+            matchedGroups = Collections.unmodifiableMap(new IdentityHashMap<ArgGroupSpec, List<MatchedGroup>>(builder.matchedGroups));
+            partiallyMatchedGroups = Collections.unmodifiableMap(new IdentityHashMap<ArgGroupSpec, MatchedGroup>(builder.partiallyMatchedGroups));
         }
         /** Creates and returns a new {@code ParseResult.Builder} for the specified command spec. */
         public static Builder builder(CommandSpec commandSpec) { return new Builder(commandSpec); }
         /** Returns the matched groups.
          * @since 4.0 */
-        public List<MatchedGroup> matchedGroups() { return matchedGroups; }
+        public Map<ArgGroupSpec, List<MatchedGroup>> matchedGroups() { return matchedGroups; }
+        /** Returns a non-{@code null} list with the {@code MatchedGroup} objects for the specified group.
+         * @since 4.0 */
+        public List<MatchedGroup> matchedGroups(ArgGroupSpec group) { return matchedGroups.containsKey(group) ? matchedGroups.get(group) : Collections.<MatchedGroup>emptyList(); }
         /** Returns partially matched groups if any exist.
          * @since 4.0 */
-        public List<MatchedGroup> partiallyMatchedGroups() { return partiallyMatchedGroups; }
+        public Map<ArgGroupSpec, MatchedGroup> partiallyMatchedGroups() { return partiallyMatchedGroups; }
         String partiallyMatchedGroupsDescription() {
-            String result = partiallyMatchedGroups.toString();
+            String result = partiallyMatchedGroups.values().toString();
             result = result.substring(0, result.length() - 1).substring(1);
             return result;
         }
@@ -8188,16 +8237,16 @@
             private List<Exception> errors = new ArrayList<Exception>(1);
             private List<Object> nowProcessing;
             private Map<ArgGroupSpec, MatchedGroup> currentlyMatchingGroups = new IdentityHashMap<ArgGroupSpec, MatchedGroup>();
-            private List<MatchedGroup> matchedGroups = new ArrayList<MatchedGroup>();
-            private List<MatchedGroup> partiallyMatchedGroups = new ArrayList<MatchedGroup>();
+            private Map<ArgGroupSpec, List<MatchedGroup>> matchedGroups = new IdentityHashMap<ArgGroupSpec, List<MatchedGroup>>();
+            private Map<ArgGroupSpec, MatchedGroup> partiallyMatchedGroups = new IdentityHashMap<ArgGroupSpec, MatchedGroup>();
 
             private Builder(CommandSpec spec) { commandSpec = Assert.notNull(spec, "commandSpec"); }
             /** Creates and returns a new {@code ParseResult} instance for this builder's configuration. */
             public ParseResult build() {
                 Tracer tracer = new Tracer();
                 removeMandatoryElementsMatchedGroups(tracer);
-                partiallyMatchedGroups = new ArrayList<MatchedGroup>(currentlyMatchingGroups.values());
-                for (MatchedGroup matchedGroup : partiallyMatchedGroups) {
+                partiallyMatchedGroups.putAll(currentlyMatchingGroups);
+                for (MatchedGroup matchedGroup : partiallyMatchedGroups.values()) {
                     tracer.info("Found partially matched group: %s%n", matchedGroup);
                 }
                 return new ParseResult(this);
@@ -8295,7 +8344,7 @@
                     } else {
                         if (matchedGroup.isMaxMultiplicityReached()) {
                             tracer.info("Adding MatchedGroup %s to parse result: current multiple is complete and max multiplicity is reached. Current multiple's mandatory elements are all matched. (User object: %s.) %s is required in the group, so it starts a new MatchedGroup.%n", matchedGroup, matchedGroup.group.userObject(), elementDescription);
-                            matchedGroups.add(matchedGroup);
+                            addValueToListInMap(matchedGroups, group, matchedGroup);
                             removeFullyMatchedGroups(tracer); // parent group(s) may be fully matched now
                         } else {
                             tracer.info("MatchedGroupMultiple %s is complete: its mandatory elements are all matched. (User object: %s.) %s is required in the group, so it starts a new MatchedGroupMultiple.%n", matchedGroup.multiple(), matchedGroup.group.userObject(), elementDescription);
@@ -8340,7 +8389,7 @@
                         MatchedGroup matchedGroup = iter.next().getValue();
                         if (matchedGroup.matchedAllElements()) {
                             tracer.info("Adding fully matched group %s to parse result. User object: %s%n", matchedGroup, matchedGroup.group.userObject());
-                            matchedGroups.add(matchedGroup);
+                            addValueToListInMap(matchedGroups, matchedGroup.group(), matchedGroup);
                             iter.remove();
                             repeat = true;
                         }
@@ -8352,7 +8401,7 @@
                     MatchedGroup matchedGroup = iter.next().getValue();
                     if (matchedGroup.matchedMandatoryElements()) {
                         tracer.info("Adding group %s to parse result: all mandatory elements were matched. User object: %s%n", matchedGroup, matchedGroup.group.userObject());
-                        matchedGroups.add(matchedGroup);
+                        addValueToListInMap(matchedGroups, matchedGroup.group(), matchedGroup);
                         iter.remove();
                     }
                 }
@@ -8426,11 +8475,6 @@
                 }
                 addValueToListInMap(positionalValues, matchPosition, stronglyTypedValue);
             }
-            private <K, T> void addValueToListInMap(Map<K, List<T>> map, K key, T value) {
-                List<T> values = map.get(key);
-                if (values == null) { values = new ArrayList<T>(); map.put(key, values); }
-                values.add(value);
-            }
             boolean hasMatchedValueAtPosition(ArgSpec arg, int position) { Map<Integer, List<Object>> atPos = matchedValuesAtPosition.get(arg); return atPos != null && atPos.containsKey(position); }
             boolean matchedMandatoryElements() { return matchedFully(false); }
             boolean matchedAllElements()       { return matchedFully(true); }
@@ -8474,6 +8518,11 @@
             }
         }
     }
+    static <K, T> void addValueToListInMap(Map<K, List<T>> map, K key, T value) {
+        List<T> values = map.get(key);
+        if (values == null) { values = new ArrayList<T>(); map.put(key, values); }
+        values.add(value);
+    }
     private enum LookBehind { SEPARATE, ATTACHED, ATTACHED_WITH_SEPARATOR;
         public boolean isAttached() { return this != LookBehind.SEPARATE; }
     }
@@ -8711,7 +8760,7 @@
             }
             ParseResult pr = parseResultBuilder.build();
             for (ArgGroupSpec group : commandSpec.argGroups()) {
-                group.validateConstraints(pr, matched);
+                group.validateConstraints(pr);
             }
         }
 
```


aaa


```
Index: src/test/java/picocli/ArgGroupTest.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/test/java/picocli/ArgGroupTest.java	(date 1553005287729)
+++ src/test/java/picocli/ArgGroupTest.java	(date 1553005287729)
@@ -444,6 +444,20 @@
         assertSame(group, options.get(1).group());
     }
 
+    @Test
+    public void testReflectionRequiresNonEmpty() {
+        class Invalid {}
+        class App {
+            @ArgGroup Invalid invalid;
+        }
+        try {
+            new CommandLine(new App(), new InnerClassFactory(this));
+            fail("Expected exception");
+        } catch (InitializationException ex) {
+            assertEquals("ArgGroup has no options or positional parameters, and no subgroups", ex.getMessage());
+        }
+    }
+
     @Test
     public void testProgrammatic() {
         CommandSpec spec = CommandSpec.create();
@@ -480,20 +494,90 @@
     }
 
     @Test
-    public void testValidationNonRequiredExclusive_ActualTwo() {
-        ArgGroupSpec group = ArgGroupSpec.builder().addArg(OPTION_A).addArg(OPTION_B).build();
-        CommandLine cmd = new CommandLine(CommandSpec.create());
+    public void testCannotAddSubgroupToCommand() {
+        CommandSpec spec = CommandSpec.create();
+
+        ArgGroupSpec exclusiveSub = ArgGroupSpec.builder()
+                .addArg(OptionSpec.builder("-x").required(true).build())
+                .addArg(OptionSpec.builder("-y").required(true).build()).build();
+        ArgGroupSpec cooccur = ArgGroupSpec.builder()
+                .addArg(OptionSpec.builder("-z").required(true).build())
+                .addSubgroup(exclusiveSub).build();
 
         try {
-            group.validateConstraints(parseResult(cmd), Arrays.<ArgSpec>asList(OPTION_A, OPTION_B));
+            spec.addArgGroup(exclusiveSub);
             fail("Expected exception");
-        } catch (MutuallyExclusiveArgsException ex) {
-            assertEquals("Error: -a, -b are mutually exclusive (specify only one)", ex.getMessage());
+        } catch (InitializationException ex) {
+            assertEquals("Groups that are part of another group should not be added to a command. Add only the top-level group.", ex.getMessage());
         }
     }
+
+    @Test
+    public void testCannotAddSameGroupToCommandMultipleTimes() {
+        CommandSpec spec = CommandSpec.create();
+
+        ArgGroupSpec cooccur = ArgGroupSpec.builder()
+                .addArg(OptionSpec.builder("-z").required(true).build()).build();
+
+        spec.addArgGroup(cooccur);
+        try {
+            spec.addArgGroup(cooccur);
+            fail("Expected exception");
+        } catch (InitializationException ex) {
+            assertEquals("The specified group [-z] has already been added to the <main class> command.", ex.getMessage());
+        }
+    }
+
+    @Test
+    public void testIsSubgroupOf_FalseIfUnrelated() {
+        ArgGroupSpec other = ArgGroupSpec.builder()
+                .addArg(OptionSpec.builder("-z").required(true).build()).build();
+
+        ArgGroupSpec exclusiveSub = ArgGroupSpec.builder()
+                .addArg(OptionSpec.builder("-x").required(true).build())
+                .addArg(OptionSpec.builder("-y").required(true).build()).build();
+        ArgGroupSpec cooccur = ArgGroupSpec.builder()
+                .addArg(OptionSpec.builder("-z").required(true).build())
+                .addSubgroup(exclusiveSub).build();
+
+        assertFalse(other.isSubgroupOf(exclusiveSub));
+        assertFalse(other.isSubgroupOf(cooccur));
+
+        assertFalse(exclusiveSub.isSubgroupOf(other));
+        assertFalse(cooccur.isSubgroupOf(other));
+    }
+
+    @Test
+    public void testIsSubgroupOf_FalseIfSame() {
+        ArgGroupSpec other = ArgGroupSpec.builder()
+                .addArg(OptionSpec.builder("-z").required(true).build()).build();
+
+        assertFalse(other.isSubgroupOf(other));
+    }
 
     @Test
-    public void testReflectionValidationNonRequiredExclusive_ActualTwo() {
+    public void testIsSubgroupOf_TrueIfChild() {
+        ArgGroupSpec subsub = ArgGroupSpec.builder()
+                .addArg(OptionSpec.builder("-a").required(true).build()).build();
+        ArgGroupSpec sub = ArgGroupSpec.builder()
+                .addArg(OptionSpec.builder("-x").required(true).build())
+                .addArg(OptionSpec.builder("-y").required(true).build())
+                .addSubgroup(subsub).build();
+        ArgGroupSpec top = ArgGroupSpec.builder()
+                .addArg(OptionSpec.builder("-z").required(true).build())
+                .addSubgroup(sub).build();
+
+        assertTrue(sub.isSubgroupOf(top));
+        assertTrue(subsub.isSubgroupOf(sub));
+        assertTrue(subsub.isSubgroupOf(top));
+
+        assertFalse(top.isSubgroupOf(sub));
+        assertFalse(top.isSubgroupOf(subsub));
+        assertFalse(sub.isSubgroupOf(subsub));
+    }
+
+    @Test
+    public void testReflectionValidationExclusiveMultiplicity0_1_ActualTwo() {
         class All {
             @Option(names = "-a", required = true) boolean a;
             @Option(names = "-b", required = true) boolean b;
@@ -511,15 +595,7 @@
     }
 
     @Test
-    public void testValidationNonRequiredExclusive_ActualZero() {
-        ArgGroupSpec group = ArgGroupSpec.builder().addArg(OPTION_A).addArg(OPTION_B).build();
-        CommandLine cmd = new CommandLine(CommandSpec.create());
-
-        group.validateConstraints(parseResult(cmd), Collections.<ArgSpec>emptyList());
-    }
-
-    @Test
-    public void testReflectionValidationNonRequiredExclusive_ActualZero() {
+    public void testReflectionValidationExclusiveMultiplicity0_1_ActualZero() {
         class All {
             @Option(names = "-a", required = true) boolean a;
             @Option(names = "-b", required = true) boolean b;
@@ -533,20 +609,7 @@
     }
 
     @Test
-    public void testValidationRequiredExclusive_ActualZero() {
-        ArgGroupSpec group = ArgGroupSpec.builder().multiplicity("1").addArg(OPTION_A).addArg(OPTION_B).build();
-        CommandLine cmd = new CommandLine(CommandSpec.create());
-
-        try {
-            group.validateConstraints(parseResult(cmd), Collections.<ArgSpec>emptyList());
-            fail("Expected exception");
-        } catch (MissingParameterException ex) {
-            assertEquals("Error: Missing required argument (specify one of these): -a, -b", ex.getMessage());
-        }
-    }
-
-    @Test
-    public void testReflectionValidationRequiredExclusive_ActualZero() {
+    public void testReflectionValidationExclusiveMultiplicity1_ActualZero() {
         class All {
             @Option(names = "-a", required = true) boolean a;
             @Option(names = "-b", required = true) boolean b;
@@ -564,16 +627,7 @@
     }
 
     @Test
-    public void testValidationNonRequiredNonExclusive_All() {
-        ArgGroupSpec group = ArgGroupSpec.builder().exclusive(false).addArg(OPTION_A).addArg(OPTION_B).addArg(OPTION_C).build();
-        CommandLine cmd = new CommandLine(CommandSpec.create());
-
-        // no error
-        group.validateConstraints(parseResult(cmd), Arrays.<ArgSpec>asList(OPTION_A, OPTION_B, OPTION_C));
-    }
-
-    @Test
-    public void testReflectionValidationNonRequiredNonExclusive_All() {
+    public void testReflectionValidationDependentAllRequiredMultiplicity0_1_All() {
         class All {
             @Option(names = "-a", required = true) boolean a;
             @Option(names = "-b", required = true) boolean b;
@@ -586,25 +640,36 @@
         new CommandLine(new App(), new InnerClassFactory(this)).parseArgs("-a", "-b", "-c");
     }
 
-    private static ParseResult parseResult(CommandLine cmd) {
-        return ParseResult.builder(cmd.getCommandSpec()).build();
-    }
-
     @Test
-    public void testValidationNonRequiredNonExclusive_Partial() {
-        ArgGroupSpec group = ArgGroupSpec.builder().exclusive(false).addArg(OPTION_A).addArg(OPTION_B).addArg(OPTION_C).build();
-        CommandLine cmd = new CommandLine(CommandSpec.create());
+    public void testReflectionValidationDependentSomeOptionalMultiplicity0_1_All() {
+        class All {
+            @Option(names = "-a", required = true) boolean a;
+            @Option(names = "-b", required = false) boolean b;
+            @Option(names = "-c", required = true) boolean c;
+        }
+        class App {
+            @ArgGroup(exclusive = false)
+            All all;
+        }
+        new CommandLine(new App(), new InnerClassFactory(this)).parseArgs("-a", "-b", "-c");
+    }
 
-        try {
-            group.validateConstraints(parseResult(cmd), Arrays.<ArgSpec>asList(OPTION_A, OPTION_B));
-            fail("Expected exception");
-        } catch (MissingParameterException ex) {
-            assertEquals("Error: Missing required argument(s): -c", ex.getMessage());
+    @Test
+    public void testReflectionValidationDependentSomeOptionalMultiplicity0_1_OptionalOmitted() {
+        class All {
+            @Option(names = "-a", required = true) boolean a;
+            @Option(names = "-b", required = false) boolean b;
+            @Option(names = "-c", required = true) boolean c;
         }
+        class App {
+            @ArgGroup(exclusive = false)
+            All all;
+        }
+        new CommandLine(new App(), new InnerClassFactory(this)).parseArgs("-a", "-c");
     }
 
     @Test
-    public void testReflectionValidationNonRequiredNonExclusive_Partial() {
+    public void testReflectionValidationDependentMultiplicity0_1_Partial() {
         class All {
             @Option(names = "-a", required = true) boolean a;
             @Option(names = "-b", required = true) boolean b;
@@ -623,16 +688,7 @@
     }
 
     @Test
-    public void testValidationNonRequiredNonExclusive_Zero() {
-        ArgGroupSpec group = ArgGroupSpec.builder().exclusive(false).addArg(OPTION_A).addArg(OPTION_B).addArg(OPTION_C).build();
-        CommandLine cmd = new CommandLine(CommandSpec.create());
-
-        // no error
-        group.validateConstraints(parseResult(cmd), Collections.<ArgSpec>emptyList());
-    }
-
-    @Test
-    public void testReflectionValidationNonRequiredNonExclusive_Zero() {
+    public void testReflectionValidationDependentMultiplicity0_1_Zero() {
         class All {
             @Option(names = "-a", required = true) boolean a;
             @Option(names = "-b", required = true) boolean b;
@@ -646,7 +702,7 @@
     }
 
     @Test
-    public void testReflectionValidationRequiredNonExclusive_All() {
+    public void testReflectionValidationDependentMultiplicity1_All() {
         class All {
             @Option(names = "-a", required = true) boolean a;
             @Option(names = "-b", required = true) boolean b;
@@ -660,20 +716,7 @@
     }
 
     @Test
-    public void testValidationRequiredNonExclusive_Partial() {
-        ArgGroupSpec group = ArgGroupSpec.builder().multiplicity("1").exclusive(false).addArg(OPTION_A).addArg(OPTION_B).addArg(OPTION_C).build();
-        CommandLine cmd = new CommandLine(CommandSpec.create());
-
-        try {
-            group.validateConstraints(parseResult(cmd), Arrays.<ArgSpec>asList(OPTION_B));
-            fail("Expected exception");
-        } catch (MissingParameterException ex) {
-            assertEquals("Error: Missing required argument(s): -a, -c", ex.getMessage());
-        }
-    }
-
-    @Test
-    public void testReflectionValidationRequiredNonExclusive_Partial() {
+    public void testReflectionValidationDependentMultiplicity1_Partial() {
         class All {
             @Option(names = "-a", required = true) boolean a;
             @Option(names = "-b", required = true) boolean b;
@@ -692,21 +735,7 @@
     }
 
     @Test
-    public void testValidationRequiredNonExclusive_Zero() {
-        ArgGroupSpec group = ArgGroupSpec.builder().multiplicity("1").exclusive(false)
-                .addArg(OPTION_A).addArg(OPTION_B).addArg(OPTION_C).build();
-        CommandLine cmd = new CommandLine(CommandSpec.create());
-
-        try {
-            group.validateConstraints(parseResult(cmd), Collections.<ArgSpec>emptyList());
-            fail("Expected exception");
-        } catch (MissingParameterException ex) {
-            assertEquals("Error: Missing required argument(s): -a, -b, -c", ex.getMessage());
-        }
-    }
-
-    @Test
-    public void testReflectionValidationRequiredNonExclusive_Zero() {
+    public void testReflectionValidationDependentMultiplicity1_Zero() {
         class All {
             @Option(names = "-a", required = true) boolean a;
             @Option(names = "-b", required = true) boolean b;
@@ -745,7 +774,7 @@
         Composite composite = new Composite();
     }
     @Test
-    public void testReflectionValidationCompositeRequiredGroup() {
+    public void testReflectionValidationCompositeMultiplicity1() {
         validateInput(new CompositeApp(), MissingParameterException.class,      "Error: Missing required argument(s): -b",                                "-a");
         validateInput(new CompositeApp(), MissingParameterException.class,      "Error: Missing required argument(s): -a",                                "-b");
         validateInput(new CompositeApp(), MutuallyExclusiveArgsException.class, "Error: -x, -y are mutually exclusive (specify only one)",                "-x", "-y");
@@ -768,7 +797,7 @@
         Composite composite = new Composite();
     }
     @Test
-    public void testReflectionValidationCompositeNonRequiredGroup() {
+    public void testReflectionValidationCompositeMultiplicity0_1() {
         validateInput(new OptionalCompositeApp(), MissingParameterException.class,      "Error: Missing required argument(s): -b",                                "-a");
         validateInput(new OptionalCompositeApp(), MissingParameterException.class,      "Error: Missing required argument(s): -a",                                "-b");
         validateInput(new OptionalCompositeApp(), MutuallyExclusiveArgsException.class, "Error: -x, -y are mutually exclusive (specify only one)",                "-x", "-y");
@@ -906,7 +935,7 @@
         ArgGroupSpec.Builder b3 = ArgGroupSpec.builder()
                 .addArg(OptionSpec.builder("-g").required(true).build())
                 .addArg(OptionSpec.builder("-h").required(true).build())
-                .addArg(OptionSpec.builder("-i").required(true).build())
+                .addArg(OptionSpec.builder("-i").required(true).type(List.class).build())
                 .multiplicity("1")
                 .exclusive(false);
 
@@ -915,23 +944,23 @@
                 .addSubgroup(b2.build())
                 .addSubgroup(b3.build());
 
-        assertEquals("[[-a | -b | -c] | (-e | -f) | (-g -h -i)]", composite.build().synopsis());
+        assertEquals("[[-a | -b | -c] | (-e | -f) | (-g -h -i=PARAM [-i=PARAM]...)]", composite.build().synopsis());
 
         composite.multiplicity("1");
-        assertEquals("([-a | -b | -c] | (-e | -f) | (-g -h -i))", composite.build().synopsis());
+        assertEquals("([-a | -b | -c] | (-e | -f) | (-g -h -i=PARAM [-i=PARAM]...))", composite.build().synopsis());
 
         composite.multiplicity("1..*");
-        assertEquals("([-a | -b | -c] | (-e | -f) | (-g -h -i))...", composite.build().synopsis());
+        assertEquals("([-a | -b | -c] | (-e | -f) | (-g -h -i=PARAM [-i=PARAM]...))...", composite.build().synopsis());
 
         composite.multiplicity("1");
         composite.exclusive(false);
-        assertEquals("([-a | -b | -c] (-e | -f) (-g -h -i))", composite.build().synopsis());
+        assertEquals("([-a | -b | -c] (-e | -f) (-g -h -i=PARAM [-i=PARAM]...))", composite.build().synopsis());
 
         composite.multiplicity("0..1");
-        assertEquals("[[-a | -b | -c] (-e | -f) (-g -h -i)]", composite.build().synopsis());
+        assertEquals("[[-a | -b | -c] (-e | -f) (-g -h -i=PARAM [-i=PARAM]...)]", composite.build().synopsis());
 
         composite.multiplicity("0..*");
-        assertEquals("[[-a | -b | -c] (-e | -f) (-g -h -i)]...", composite.build().synopsis());
+        assertEquals("[[-a | -b | -c] (-e | -f) (-g -h -i=PARAM [-i=PARAM]...)]...", composite.build().synopsis());
     }
 
     @Test
@@ -970,12 +999,11 @@
     public void testSynopsisMixGroupsPositionals() {
         ArgGroupSpec.Builder b1 = ArgGroupSpec.builder()
                 .addArg(OptionSpec.builder("-a").required(true).build())
-                .addArg(OptionSpec.builder("-b").required(true).build())
+                .addArg(OptionSpec.builder("-b").required(false).build())
                 .addArg(OptionSpec.builder("-c").required(true).build());
 
         ArgGroupSpec.Builder b2 = ArgGroupSpec.builder()
-                .addArg(OptionSpec.builder("-e").required(true).build())
-                .addArg(OptionSpec.builder("-e").required(true).build())
+                .addArg(OptionSpec.builder("-e").required(false).build())
                 .addArg(OptionSpec.builder("-f").required(true).build())
                 .multiplicity("1");
 
@@ -986,16 +1014,16 @@
                 .addArg(PositionalParamSpec.builder().index("0").paramLabel("ARG2").required(true).build())
                 .addArg(PositionalParamSpec.builder().index("0").paramLabel("ARG3").required(true).build());
 
-        assertEquals("[ARG1 | ARG2 | ARG3 | [-a | -b | -c] | (-e | -f)]", composite.build().synopsis());
+        assertEquals("[ARG1 | ARG2 | ARG3 | [-a | [-b] | -c] | ([-e] | -f)]", composite.build().synopsis());
 
         composite.multiplicity("1");
-        assertEquals("(ARG1 | ARG2 | ARG3 | [-a | -b | -c] | (-e | -f))", composite.build().synopsis());
+        assertEquals("(ARG1 | ARG2 | ARG3 | [-a | [-b] | -c] | ([-e] | -f))", composite.build().synopsis());
 
         composite.exclusive(false);
-        assertEquals("(ARG1 ARG2 ARG3 [-a | -b | -c] (-e | -f))", composite.build().synopsis());
+        assertEquals("(ARG1 ARG2 ARG3 [-a | [-b] | -c] ([-e] | -f))", composite.build().synopsis());
 
         composite.multiplicity("0..1");
-        assertEquals("[ARG1 ARG2 ARG3 [-a | -b | -c] (-e | -f)]", composite.build().synopsis());
+        assertEquals("[ARG1 ARG2 ARG3 [-a | [-b] | -c] ([-e] | -f)]", composite.build().synopsis());
     }
 
     @Test
@@ -1504,7 +1532,7 @@
         assertEquals(1, app.monos.get(0).a);
         assertEquals(2, app.monos.get(1).a);
 
-        List<MatchedGroup> matchedGroups = parseResult.matchedGroups();
+        List<MatchedGroup> matchedGroups = parseResult.matchedGroups().get(cmd.getCommandSpec().argGroups().get(0));
         assertEquals(1, matchedGroups.size());
         MatchedGroup matchedGroup = matchedGroups.get(0);
         assertEquals(2, matchedGroup.multiples().size());
@@ -1569,7 +1597,7 @@
         assertEquals("pos", parseResult.matchedPositionalValue(0, ""));
         assertFalse(parseResult.hasMatchedOption("-f"));
 
-        List<MatchedGroup> matchedGroups = parseResult.matchedGroups();
+        List<MatchedGroup> matchedGroups = parseResult.matchedGroups().get(cmd.getCommandSpec().argGroups().get(0));
         assertEquals(1, matchedGroups.size());
         MatchedGroup matchedGroup = matchedGroups.get(0);
         assertEquals(3, matchedGroup.multiples().size());
@@ -1633,7 +1661,7 @@
         assertEquals("pos", parseResult.matchedPositionalValue(0, ""));
         assertFalse(parseResult.hasMatchedOption("-f"));
 
-        List<MatchedGroup> matchedGroups = parseResult.matchedGroups();
+        List<MatchedGroup> matchedGroups = parseResult.matchedGroups().get(cmd.getCommandSpec().argGroups().get(0));
         assertEquals(1, matchedGroups.size());
         MatchedGroup matchedGroup = matchedGroups.get(0);
         assertEquals(3, matchedGroup.multiples().size());
@@ -1688,7 +1716,7 @@
             assertEquals(file.get(i), app.compositeArguments.get(i).file);
         }
 
-        List<MatchedGroup> matchedGroups = parseResult.matchedGroups();
+        List<MatchedGroup> matchedGroups = parseResult.matchedGroups().get(cmd.getCommandSpec().argGroups().get(0));
         assertEquals(1, matchedGroups.size());
         MatchedGroup matchedGroup = matchedGroups.get(0);
         assertEquals(3, matchedGroup.multiples().size());
```