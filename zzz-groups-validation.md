```
Index: src/test/java/picocli/ArgGroupTest.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/test/java/picocli/ArgGroupTest.java	(date 1553870412103)
+++ src/test/java/picocli/ArgGroupTest.java	(date 1553870412103)
@@ -6,20 +6,12 @@
 import org.junit.contrib.java.lang.system.ProvideSystemProperty;
 import org.junit.contrib.java.lang.system.RestoreSystemProperties;
 import org.junit.rules.TestRule;
-import picocli.CommandLine.ArgGroup;
-import picocli.CommandLine.Command;
-import picocli.CommandLine.Help;
-import picocli.CommandLine.InitializationException;
-import picocli.CommandLine.MissingParameterException;
+import picocli.CommandLine.*;
 import picocli.CommandLine.Model.ArgGroupSpec;
 import picocli.CommandLine.Model.ArgSpec;
 import picocli.CommandLine.Model.CommandSpec;
 import picocli.CommandLine.Model.OptionSpec;
 import picocli.CommandLine.Model.PositionalParamSpec;
-import picocli.CommandLine.MutuallyExclusiveArgsException;
-import picocli.CommandLine.Option;
-import picocli.CommandLine.Parameters;
-import picocli.CommandLine.ParseResult;
 import picocli.CommandLine.ParseResult.MatchedGroup;
 import picocli.CommandLine.ParseResult.MatchedGroupMultiple;
 
@@ -781,7 +773,8 @@
     public void testReflectionValidationCompositeMultiplicity1() {
         validateInput(new CompositeApp(), MissingParameterException.class,      "Error: Missing required argument(s): -b",                                "-a");
         validateInput(new CompositeApp(), MissingParameterException.class,      "Error: Missing required argument(s): -a",                                "-b");
-//TODO        validateInput(new CompositeApp(), MutuallyExclusiveArgsException.class, "Error: -x, -y are mutually exclusive (specify only one)",                "-x", "-y");
+        //validateInput(new CompositeApp(), MutuallyExclusiveArgsException.class, "Error: -x, -y are mutually exclusive (specify only one)",                "-x", "-y");
+        validateInput(new CompositeApp(), MaxValuesExceededException.class, "Error: expected only one match but got ([-a -b] | (-x | -y))={-x} and ([-a -b] | (-x | -y))={-y}",                "-x", "-y");
         validateInput(new CompositeApp(), MissingParameterException.class,      "Error: Missing required argument(s): -b",                                "-x", "-a");
         validateInput(new CompositeApp(), MissingParameterException.class,      "Error: Missing required argument(s): -a",                                "-x", "-b");
         validateInput(new CompositeApp(), MutuallyExclusiveArgsException.class, "Error: [-a -b] and (-x | -y) are mutually exclusive (specify only one)", "-a", "-x", "-b");
@@ -799,7 +792,8 @@
     public void testReflectionValidationCompositeMultiplicity0_1() {
         validateInput(new OptionalCompositeApp(), MissingParameterException.class,      "Error: Missing required argument(s): -b",                                "-a");
         validateInput(new OptionalCompositeApp(), MissingParameterException.class,      "Error: Missing required argument(s): -a",                                "-b");
-// TODO       validateInput(new OptionalCompositeApp(), MutuallyExclusiveArgsException.class, "Error: -x, -y are mutually exclusive (specify only one)",                "-x", "-y");
+        //validateInput(new OptionalCompositeApp(), MutuallyExclusiveArgsException.class, "Error: -x, -y are mutually exclusive (specify only one)",                "-x", "-y");
+        validateInput(new OptionalCompositeApp(), MaxValuesExceededException.class, "Error: expected only one match but got [[-a -b] | (-x | -y)]={-x} and [[-a -b] | (-x | -y)]={-y}",                "-x", "-y");
         validateInput(new OptionalCompositeApp(), MissingParameterException.class,      "Error: Missing required argument(s): -b",                                "-x", "-a");
         validateInput(new OptionalCompositeApp(), MissingParameterException.class,      "Error: Missing required argument(s): -a",                                "-x", "-b");
         validateInput(new OptionalCompositeApp(), MutuallyExclusiveArgsException.class, "Error: [-a -b] and (-x | -y) are mutually exclusive (specify only one)", "-a", "-x", "-b");
@@ -1466,7 +1460,7 @@
             cmd.parseArgs("-x=1", "-a=1", "file0", "file1", "-y=2", "-x=3");
             fail("Expected exception");
         } catch (MutuallyExclusiveArgsException ex) {
-            assertEquals("Error: -x=<x>, -y=<y> are mutually exclusive (specify only one)", ex.getMessage());
+            assertEquals("Error: [-a=<a> <f0> <f1>] [-a=<a> <f0> <f1>] and (-x=<x> | -y=<y>) are mutually exclusive (specify only one)", ex.getMessage());
         }
         try {
             cmd.parseArgs("-x=1", "-a=1", "file0", "file1", "-x=2", "-x=3");
@@ -1488,18 +1482,23 @@
         assertSame(app.composite, topLevelGroup.userObject());
 
         ParseResult parseResult = cmd.parseArgs("-a=1", "file0", "file1", "-a=2", "file2", "file3");
-        Map<ArgGroupSpec, MatchedGroup> matchedGroups = parseResult.getMatchedGroups();
-        assertEquals(1, matchedGroups.size());
-        MatchedGroup mg = matchedGroups.get(topLevelGroup);
-        List<MatchedGroupMultiple> multiples = mg.multiples();
+        List<MatchedGroupMultiple> multiples = parseResult.getMatchedGroupMultiples();
         assertEquals(1, multiples.size());
 
-        Map<ArgGroupSpec, MatchedGroup> matchedSubgroups = multiples.get(0).matchedSubgroups();
-        assertEquals(1, matchedSubgroups.size());
-        MatchedGroup subMatch = matchedSubgroups.entrySet().iterator().next().getValue();
-        List<MatchedGroupMultiple> submultiples = subMatch.multiples();
-        assertEquals(2, submultiples.size());
-        MatchedGroupMultiple subMGM1 = submultiples.get(0);
+        Map<ArgGroupSpec, MatchedGroup> matchedTopGroups = multiples.get(0).matchedSubgroups();
+        assertEquals(1, matchedTopGroups.size());
+        MatchedGroup topGroupMatch = matchedTopGroups.entrySet().iterator().next().getValue();
+        List<MatchedGroupMultiple> topGroupMultiples = topGroupMatch.multiples();
+        assertEquals(1, topGroupMultiples.size());
+        MatchedGroupMultiple topGroupMultiple = topGroupMultiples.get(0);
+
+        Map<ArgGroupSpec, MatchedGroup> matchedSubGroups = topGroupMultiple.matchedSubgroups();
+        assertEquals(1, matchedSubGroups.size());
+        MatchedGroup subGroupMatch = matchedSubGroups.entrySet().iterator().next().getValue();
+        List<MatchedGroupMultiple> subGroupMultiples = subGroupMatch.multiples();
+        assertEquals(2, subGroupMultiples.size());
+        MatchedGroupMultiple subMGM1 = subGroupMultiples.get(0);
+
         assertFalse(subMGM1.isEmpty());
         assertTrue(subMGM1.matchedSubgroups().isEmpty());
         CommandSpec spec = cmd.getCommandSpec();
@@ -1507,7 +1506,7 @@
         assertEquals(Arrays.asList(new File("file0")), subMGM1.matchedValues(spec.positionalParameters().get(0)));
         assertEquals(Arrays.asList(new File("file1")), subMGM1.matchedValues(spec.positionalParameters().get(1)));
 
-        MatchedGroupMultiple subMGM2 = submultiples.get(1);
+        MatchedGroupMultiple subMGM2 = subGroupMultiples.get(1);
         assertFalse(subMGM2.isEmpty());
         assertTrue(subMGM2.matchedSubgroups().isEmpty());
         assertEquals(Arrays.asList(2), subMGM2.matchedValues(spec.findOption("-a")));
@@ -1515,13 +1514,12 @@
         assertEquals(Arrays.asList(new File("file3")), subMGM2.matchedValues(spec.positionalParameters().get(1)));
 
         List<MatchedGroup> found = parseResult.findMatchedGroup(topLevelGroup);
-        assertSame(mg, found.get(0));
+        assertSame(topGroupMatch, found.get(0));
 
         ArgGroupSpec sub = topLevelGroup.subgroups().get(0);
         assertEquals("Co-occurring options:%nThese options must appear together, or not at all.%n", sub.heading());
         List<MatchedGroup> foundSub = parseResult.findMatchedGroup(sub);
         assertEquals(1, foundSub.size());
-        assertSame(subMatch, foundSub.get(0));
     }
 
     @Test
@@ -1814,6 +1812,28 @@
         }
     }
 
+    @Test
+    public void testMultipleGroups() {
+        class MultiGroup {
+            // SYNOPSIS: [--mode=<mode> <file>]
+            @ArgGroup(exclusive = false, multiplicity = "*")
+            OptionPositionalComposite[] optPos;
+
+            // SYNOPSIS: [-a -d=DATASET -c=CONTAINER -t=TYPE]
+            @ArgGroup(exclusive = false)
+            List<RepeatingGroup635> composites;
+        }
+        MultiGroup app = new MultiGroup();
+        CommandLine cmd = new CommandLine(app);
+
+        String synopsis = new Help(cmd.getCommandSpec(), Help.defaultColorScheme(Help.Ansi.OFF)).synopsis(0);
+//        assertEquals("<main class> [--mode=<mode> <file>] [-a -c=<container> -d=<dataset> -t=<type>]", synopsis.trim());
+
+        ParseResult parseResult = cmd.parseArgs("--mode=mode1", "/file/1", "-a", "-d=data1", "-c=contain1", "-t=typ1", "--mode=mode2", "/file/2");
+        List<MatchedGroupMultiple> multiples = parseResult.getMatchedGroupMultiples();
+
+    }
+
     // TODO add tests with positional interactive params in group
     // TODO add tests with positional params in multiple groups
 }
```

and

```
Index: src/main/java/picocli/CommandLine.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/main/java/picocli/CommandLine.java	(date 1553870412095)
+++ src/main/java/picocli/CommandLine.java	(date 1553870412095)
@@ -6759,6 +6759,7 @@
                 static boolean containsBlockingFailure(EnumSet<GroupValidationResult> set) {
                     return set.contains(FAILURE_PRESENT) || set.contains(FAILURE_PARTIAL);
                 }
+                /** FAILURE_PRESENT or FAILURE_PARTIAL */
                 boolean blockingFailure() { return this == FAILURE_PRESENT || this == FAILURE_PARTIAL; }
                 boolean present()         { return this == SUCCESS_PRESENT /*|| this == FAILURE_PRESENT*/; }
                 boolean success()         { return this == SUCCESS_ABSENT  || this == SUCCESS_PRESENT; }
@@ -6781,10 +6782,6 @@
 
                 // first validate args in this group
                 validationResult = validateArgs(commandLine, parseResult);
-                // TODO to support complex scenarios where groups have positional params at the same index
-                //   as command-local positional params, we need to remove the command-local matches
-                //   for the overlapping indexes when a MatchedGroupMultiple is matched
-
                 if (validationResult.blockingFailure()) {
                     commandLine.interpreter.maybeThrow(validationException); // composite parent validations cannot succeed anyway
                 }
@@ -6793,7 +6790,18 @@
                 if (GroupValidationResult.containsBlockingFailure(validationResults)) {
                     commandLine.interpreter.maybeThrow(validationException); // composite parent validations cannot succeed anyway
                 }
-                for (MatchedGroup matchedGroup : parseResult.findMatchedGroup(this)) {
+                List<MatchedGroup> matchedGroups = parseResult.findMatchedGroup(this);
+                if (matchedGroups.isEmpty()) {
+                    // TODO can/should we verify minimum multiplicity here?
+                    if (multiplicity().min > 0) {
+                        if (validationResult.success()) {
+                            validationResult = GroupValidationResult.FAILURE_ABSENT;
+                            validationException = new MissingParameterException(commandLine, args(),
+                                    "Error: Group: " + synopsis() + " must be specified " + multiplicity().min + " times but was missing");
+                        }
+                    }
+                }
+                for (MatchedGroup matchedGroup : matchedGroups) {
                     int matchCount = matchedGroup.multiples().size();
                     // note: matchCount == 0 if only subgroup(s) are matched for a group without args (subgroups-only)
                     boolean checkMinimum = matchCount > 0 || !args().isEmpty();
@@ -6822,15 +6830,18 @@
             private EnumSet<GroupValidationResult> validateSubgroups(ParseResult parseResult) {
                 EnumSet<GroupValidationResult> validationResults = EnumSet.of(validationResult);
                 if (subgroups().isEmpty()) { return validationResults; }
-                for (ArgGroupSpec subgroup : subgroups()) { subgroup.validateConstraints(parseResult);}
-
+                for (ArgGroupSpec subgroup : subgroups()) {
+                    subgroup.validateConstraints(parseResult);
+                    validationResults.add(Assert.notNull(subgroup.validationResult, "subgroup validation result"));
+                    if (subgroup.validationResult.blockingFailure()) { this.validationException = subgroup.validationException; break; }
+                }
+                // now do some coarse-grained checking for exclusive subgroups
                 int elementCount = args().size() + subgroups().size();
                 int presentCount = validationResult.present() ? 1 : 0;
                 String exclusiveElements = "";
                 for (ArgGroupSpec subgroup : subgroups()) {
-                    validationResults.add(Assert.notNull(subgroup.validationResult, "subgroup validation result"));
-                    if (subgroup.validationResult.blockingFailure()) { this.validationException = subgroup.validationException; }
-                    presentCount += parseResult.findMatchedGroup(subgroup).size();
+                    if (!parseResult.findMatchedGroup(subgroup).isEmpty()) { presentCount++; }
+                    //presentCount += parseResult.findMatchedGroup(subgroup).size(); // this would give incorrect error message if A and B are exclusive and A is matched 2x and B is not matched
                     if (exclusiveElements.length() > 0) { exclusiveElements += " and "; }
                     exclusiveElements += subgroup.synopsis();
                 }
@@ -6842,9 +6853,7 @@
 
             private GroupValidationResult validateArgs(CommandLine commandLine, ParseResult parseResult) {
                 if (args().isEmpty()) { return GroupValidationResult.SUCCESS_ABSENT; }
-                GroupValidationResult result = validateArgs(commandLine, parseResult.findMatchedGroup(this));
-                if (result.blockingFailure()) { return result; }
-                return result;
+                return validateArgs(commandLine, parseResult.findMatchedGroup(this));
             }
 
             private GroupValidationResult validateArgs(CommandLine commandLine, List<MatchedGroup> matchedGroups) {
@@ -6859,8 +6868,11 @@
                 GroupValidationResult result = GroupValidationResult.SUCCESS_ABSENT;
                 Map<MatchedGroup, List<MatchedGroup>> byParent = groupByParent(matchedGroups);
                 for (Map.Entry<MatchedGroup, List<MatchedGroup>> entry : byParent.entrySet()) {
-                    result = validateMultiples(commandLine, flatListMultiples(entry.getValue()));
-                    if (result.blockingFailure()) { return result; }
+                    List<MatchedGroup> allForOneParent = entry.getValue();
+                    for (MatchedGroup oneForOneParent : allForOneParent) {
+                        result = validateMultiples(commandLine, oneForOneParent.multiples());
+                        if (result.blockingFailure()) { return result; }
+                    }
                 }
                 return result;
             }
@@ -8144,10 +8156,21 @@
         }
 
         /**
-         * Returns the top-level match or matches found.
+         * Returns the top-level container for the {@link ArgGroupSpec ArgGroupSpec} match or matches found.
+         * <p>
+         * If the user input was a valid combination of group arguments, the returned list should contain a single
+         * {@linkplain MatchedGroupMultiple multiple}. Details of the {@linkplain MatchedGroup matched groups} encountered
+         * on the command line can be obtained via its {@link MatchedGroupMultiple#matchedSubgroups() matchedSubgroups()} method.
+         * The top-level multiple returned by this method contains no {@linkplain MatchedGroupMultiple#matchedValues(ArgSpec) matched arguments}.
+         * </p><p>
+         * If the returned list contains more than one {@linkplain MatchedGroupMultiple multiple}, the user input was invalid:
+         * the maximum {@linkplain ArgGroup#multiplicity() multiplicity} of a group was exceeded, and the parser created an extra
+         * {@code multiple} to capture the values. Usually this results in a {@link ParameterException ParameterException}
+         * being thrown by the {@code parse} method, unless the parser is configured to {@linkplain ParserSpec#collectErrors() collect errors}.
+         * </p>
          * @since 4.0 */
-        public Map<ArgGroupSpec, MatchedGroup> getMatchedGroups() {
-            return matchedGroup.multiple().matchedSubgroups();
+        public List<MatchedGroupMultiple> getMatchedGroupMultiples() {
+            return matchedGroup.multiples();
         }
         /** Returns the option with the specified short name, or {@code null} if no option with that name was matched
          * on the command line.
@@ -8382,6 +8405,14 @@
         }
 
         /** Provides information about an {@link ArgGroup} that was matched on the command line.
+         * <p>
+         * The {@code ParseResult} may have more than one {@code MatchedGroup} for an {@code ArgGroupSpec}, when the
+         * group was matched more often than its maximum {@linkplain ArgGroup#multiplicity() multiplicity}.
+         * This is not necessarily a problem: the parser will add a multiple to the {@linkplain MatchedGroup#parentMatchedGroup() parent matched group}
+         * until the maximum multiplicity of the parent group is exceeded, in which case parser will add a multiple to the parent's parent group, etc.
+         * </p><p>
+         * Ultimately, as long as the {@link ParseResult#getMatchedGroupMultiples()} method does not return more than one multiple, the maximum number of elements is not exceeded.
+         * </p>
          * @since 4.0 */
         public static class MatchedGroup {
             private final ArgGroupSpec group;
@@ -8474,7 +8505,7 @@
                 return this;
             }
 
-            public List<MatchedGroup> findMatchedGroup(ArgGroupSpec group, List<MatchedGroup> result) {
+            List<MatchedGroup> findMatchedGroup(ArgGroupSpec group, List<MatchedGroup> result) {
                 if (this.group == group) { result.add(this); return result; }
                 for (MatchedGroupMultiple multiple : multiples()) {
                     for (MatchedGroup mg : multiple.matchedSubgroups.values()) {
@@ -8485,13 +8516,24 @@
             }
 
             @Override public String toString() {
-                String result = (group != null ? group.synopsis() : "") + "={";
-                String prefix = "";
+                return toString(new StringBuilder()).toString();
+            }
+
+            private StringBuilder toString(StringBuilder result) {
+                String prefix = result.length() == 0 ? "={" : "";
+                String suffix = result.length() == 0 ? "}" : "";
+                if (group != null && result.length() == 0) {
+                    result.append(group.synopsis());
+                }
+                result.append(prefix);
+                String infix = "";
                 for (MatchedGroupMultiple occurrence : multiples) {
-                    result += prefix + occurrence.toString();
-                    prefix = " ";
+                    result.append(infix);
+                    occurrence.toString(result);
+                    infix = " ";
                 }
-                return result + "}";
+                return result.append(suffix);
+
             }
         }
 
@@ -8500,7 +8542,7 @@
          * For example, this group: {@code (-a -b) (-a -b)} requires two multiples of its arguments to fully match.
          * @since 4.0
          */
-        static class MatchedGroupMultiple {
+        public static class MatchedGroupMultiple {
             int position;
             final MatchedGroup container;
 
@@ -8515,6 +8557,8 @@
             public boolean isEmpty() { return originalStringValues.isEmpty() && matchedSubgroups.isEmpty(); }
             /** Returns the {@code ArgGroupSpec} of the container {@code MatchedGroup} of this multiple. */
             public ArgGroupSpec group() { return container.group; }
+            /** Returns the container {@code MatchedGroup} of this multiple. */
+            public MatchedGroup container() { return container; }
             /** Returns matches for the subgroups, if any. */
             public Map<ArgGroupSpec, MatchedGroup> matchedSubgroups() { return Collections.unmodifiableMap(matchedSubgroups); }
             int matchCount(ArgSpec argSpec)                    { return matchedValues.get(argSpec) == null ? 0 : matchedValues.get(argSpec).size(); }
@@ -8563,21 +8607,27 @@
                 return false;
             }
             @Override public String toString() {
-                String prefix = group() == null ? "" : group().multiplicity().min == 0 ? "[" : "(";
-                String suffix = group() == null ? "" : group().multiplicity().min == 0 ? "]" : ")";
-                String result = prefix;
+                return toString(new StringBuilder()).toString();
+            }
+
+            private StringBuilder toString(StringBuilder result) {
+                int originalLength = result.length();
                 for (ArgSpec arg : originalStringValues.keySet()) {
                     List<String> values = originalStringValues.get(arg);
                     for (String value : values) {
-                        if (result != prefix) { result += " "; }
-                        result += ArgSpec.describe(arg, "=", value);
+                        if (result.length() != originalLength) { result.append(" "); }
+                        result.append(ArgSpec.describe(arg, "=", value));
                     }
                 }
                 for (MatchedGroup sub : matchedSubgroups.values()) {
-                    if (result != prefix) { result += " "; }
-                    result += sub.toString();
+                    if (result.length() != originalLength) { result.append(" "); }
+                    if (originalLength == 0) {
+                        result.append(sub.toString()); // include synopsis
+                    } else {
+                        sub.toString(result); // without synopsis
+                    }
                 }
-                return result + suffix;
+                return result;
             }
         }
     }
@@ -8586,6 +8636,11 @@
         if (values == null) { values = new ArrayList<T>(); map.put(key, values); }
         values.add(value);
     }
+    static <T> List<T> flatList(Collection<? extends Collection<T>> collection) {
+        List<T> result = new ArrayList<T>();
+        for (Collection<T> sub : collection) { result.addAll(sub); }
+        return result;
+    }
     private enum LookBehind { SEPARATE, ATTACHED, ATTACHED_WITH_SEPARATOR;
         public boolean isAttached() { return this != LookBehind.SEPARATE; }
     }
@@ -8825,6 +8880,43 @@
             for (ArgGroupSpec group : commandSpec.argGroups()) {
                 group.validateConstraints(pr);
             }
+            List<ParseResult.MatchedGroupMultiple> matchedGroupMultiples = pr.getMatchedGroupMultiples();
+            if (matchedGroupMultiples.size() > 1) {
+                failGroupMultiplicityExceeded(matchedGroupMultiples);
+            }
+        }
+
+        private void failGroupMultiplicityExceeded(List<ParseResult.MatchedGroupMultiple> matchedGroupMultiples) {
+            Map<ArgGroupSpec, List<List<ParseResult.MatchedGroupMultiple>>> multiplesPerGroup = new IdentityHashMap<ArgGroupSpec, List<List<ParseResult.MatchedGroupMultiple>>>();
+            String msg = "";
+            for (ParseResult.MatchedGroupMultiple multiple : matchedGroupMultiples) {
+                if (msg.length() > 0) { msg += " and "; }
+                msg += multiple.toString();
+                Map<ArgGroupSpec, MatchedGroup> subgroups = multiple.matchedSubgroups();
+                for (ArgGroupSpec group : subgroups.keySet()) {
+                    addValueToListInMap(multiplesPerGroup, group, subgroups.get(group).multiples());
+                }
+            }
+            if (!simplifyErrorMessageForSingleGroup(multiplesPerGroup)) {
+                maybeThrow(new MaxValuesExceededException(CommandLine.this, "Error: expected only one match but got " + msg));
+            }
+        }
+
+        private boolean simplifyErrorMessageForSingleGroup(Map<ArgGroupSpec, List<List<ParseResult.MatchedGroupMultiple>>> multiplesPerGroup) {
+            if (multiplesPerGroup.size() == 1) { // all multiples were matches for a single group
+                ArgGroupSpec group = multiplesPerGroup.keySet().iterator().next();
+                List<ParseResult.MatchedGroupMultiple> flat = flatList(multiplesPerGroup.get(group));
+                for (ParseResult.MatchedGroupMultiple multiple : flat) {
+                    if (!multiple.matchedSubgroups().isEmpty()) { return false; }
+                }
+                group.validationException = null;
+                group.validateMultiples(CommandLine.this, flat);
+                if (group.validationException != null) {
+                    maybeThrow(group.validationException);
+                    return true;
+                }
+            }
+            return false;
         }
 
         private void applyDefaultValues(List<ArgSpec> required) throws Exception {
```