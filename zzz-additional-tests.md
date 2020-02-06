```
package picocli;

import org.junit.Before;
import org.junit.Rule;
import org.junit.Test;
import org.junit.contrib.java.lang.system.ProvideSystemProperty;
import org.junit.contrib.java.lang.system.RestoreSystemProperties;
import org.junit.contrib.java.lang.system.SystemErrRule;
import org.junit.rules.TestRule;
import picocli.CommandLine.Help.ColorScheme;
import picocli.CommandLine.Model.*;
import picocli.CommandLine.ParseResult.GroupValidationResult;

import java.util.*;

import static org.junit.Assert.*;
import static picocli.CommandLine.Command;
import static picocli.CommandLine.DuplicateOptionAnnotationsException;
import static picocli.CommandLine.Help;
import static picocli.CommandLine.HelpCommand;
import static picocli.CommandLine.ITypeConverter;
import static picocli.CommandLine.InitializationException;
import static picocli.CommandLine.MissingParameterException;
import static picocli.CommandLine.MissingTypeConverterException;
import static picocli.CommandLine.Mixin;
import static picocli.CommandLine.Option;
import static picocli.CommandLine.OverwrittenOptionException;
import static picocli.CommandLine.ParameterException;
import static picocli.CommandLine.ParameterIndexGapException;
import static picocli.CommandLine.Parameters;
import static picocli.CommandLine.ParseResult;
import static picocli.CommandLine.Unmatched;
import static picocli.CommandLine.UnmatchedArgumentException;
public class AdditionalTests {

    @Rule
    public final ProvideSystemProperty ansiOFF = new ProvideSystemProperty("picocli.ansi", "false");
    // allows tests to set any kind of properties they like, without having to individually roll them back
    @Rule
    public final TestRule restoreSystemProperties = new RestoreSystemProperties();
    @Rule
    public final SystemErrRule systemErrRule = new SystemErrRule().enableLog().muteForSuccessfulTests();

    @Before
    public void setUp() {
        System.clearProperty("picocli.trace");
    }

    @Test
    public void testUsageMessageSpec_synopsisSubcommandLabelSetter() {
        @Command(name = "blah")
        class MyApp {
            @Command void sub() {}
        }
        CommandLine cmd = new CommandLine(new MyApp());
        String expected = String.format("" +
                "Usage: blah [COMMAND]%n" +
                "Commands:%n" +
                "  sub%n");
        assertEquals(expected, cmd.getUsageMessage());

        UsageMessageSpec spec = cmd.getCommandSpec().usageMessage();
        assertEquals("[COMMAND]", spec.synopsisSubcommandLabel());

        spec.synopsisSubcommandLabel("xxx");
        assertEquals("xxx", spec.synopsisSubcommandLabel());
        String expectedAfter = String.format("" +
                "Usage: blah xxx%n" +
                "Commands:%n" +
                "  sub%n");
        assertEquals(expectedAfter, cmd.getUsageMessage());
    }

    @Test
    public void testUsageMessageSpec_showAtFileInUsageHelp() {
        @Command(name = "blah") class MyApp {}

        CommandLine cmd = new CommandLine(new MyApp());
        String expected = String.format("" +
                "Usage: blah%n");
        assertEquals(expected, cmd.getUsageMessage());

        UsageMessageSpec spec = cmd.getCommandSpec().usageMessage();
        assertFalse(spec.showAtFileInUsageHelp());

        spec.showAtFileInUsageHelp(true);
        assertTrue(spec.showAtFileInUsageHelp());
        String expectedAfter = String.format("" +
                "Usage: blah [@<filename>...]%n" +
                "      [@<filename>...]   One or more argument files containing options.%n");
        assertEquals(expectedAfter, cmd.getUsageMessage());
    }

    @Test
    public void testUsageMessageSpec_updateFromCommand() {
        @Command(name = "blah", resourceBundle = "picocli.SharedMessages") class MyApp {}

        UsageMessageSpec spec = new UsageMessageSpec();
        assertNull(spec.messages());

        Command annotation = MyApp.class.getAnnotation(Command.class);
        CommandSpec commandSpec = CommandSpec.create();
        spec.updateFromCommand(annotation, commandSpec, false);

        CommandLine.Model.Messages messages = spec.messages();
        assertNotNull(messages);
        assertSame(commandSpec, messages.commandSpec());
        assertEquals("picocli.SharedMessages", messages.resourceBundleBaseName());
    }

    @Test
    public void testArgSpec_defaultValueString() {
        PositionalParamSpec spec = PositionalParamSpec.builder().defaultValue("Hi ${user.name}").build();
        assertEquals("Hi ${user.name}", spec.defaultValueString());
    }

    @Test
    public void testArgSpecBuilder_parameterConsumerGetter() {
        PositionalParamSpec.Builder builder = PositionalParamSpec.builder();
        assertNull(builder.parameterConsumer());
    }

    @Test
    public void testArgSpecBuilder_parameterConsumerSetter() {
        CommandLine.IParameterConsumer consumer = new CommandLine.IParameterConsumer() {
            public void consumeParameters(Stack<String> args, CommandLine.Model.ArgSpec argSpec, CommandSpec commandSpec) {
            }
        };
        PositionalParamSpec.Builder builder = PositionalParamSpec.builder().parameterConsumer(consumer);
        assertSame(consumer, builder.parameterConsumer());
    }

    @Test
    public void testArgSpecBuilder_scopeGetter() {
        PositionalParamSpec.Builder builder = PositionalParamSpec.builder();
        assertNotNull(builder.scope());
    }

    @Test
    public void testArgSpecBuilder_scopeSetter() {
        CommandLine.Model.IScope scope = new CommandLine.Model.IScope() {
            public <T> T get() { return null; }
            public <T> T set(T value) { return null; }
        };
        PositionalParamSpec.Builder builder = PositionalParamSpec.builder().scope(scope);
        assertSame(scope, builder.scope());
    }

    @Test
    public void testOptionSpecBuilder_negatableGetter() {
        OptionSpec.Builder builder = OptionSpec.builder("-x");
        assertFalse(builder.negatable());
    }

    @Test
    public void testOptionSpec_negatableSetter() {
        OptionSpec.Builder builder = OptionSpec.builder("-x").negatable(true);
        assertTrue(builder.negatable());
    }

    @Test
    public void testOptionSpec_fallbackValueGetter() {
        OptionSpec.Builder builder = OptionSpec.builder("-x");
        assertEquals("", builder.fallbackValue());
    }

    @Test
    public void testOptionSpec_fallbackValueSetter() {
        OptionSpec.Builder builder = OptionSpec.builder("-x").fallbackValue("fallback");
        assertEquals("fallback", builder.fallbackValue());
    }

    @Test
    public void testPositionalParamSpec_builderCopy() {
        PositionalParamSpec original = PositionalParamSpec.builder().index("3..4").build();
        PositionalParamSpec.Builder builder = PositionalParamSpec.builder(original);
        assertEquals(CommandLine.Range.valueOf("3..4"), builder.index());
        assertEquals(original, builder.build());
    }

    @Test
    public void testArgGroupSpecBuilder_typeInfoGetter() { //9152
        ArgGroupSpec.Builder builder = ArgGroupSpec.builder();
        assertNull(builder.typeInfo());
    }

    @Test
    public void testArgGroupSpecBuilder_typeInfoSetter() {
        CommandLine.Model.ITypeInfo typeInfo = new CommandLine.Model.ITypeInfo() {
            public boolean isBoolean() { return false; }
            public boolean isMultiValue() { return false; }
            public boolean isArray() { return false; }
            public boolean isCollection() { return false; }
            public boolean isMap() { return false; }
            public boolean isEnum() { return false; }
            public List<String> getEnumConstantNames() { return null; }
            public String getClassName() { return null; }
            public String getClassSimpleName() { return null; }
            public List<CommandLine.Model.ITypeInfo> getAuxiliaryTypeInfos() { return null; }
            public List<String> getActualGenericTypeArguments() { return null; }
            public Class<?> getType() { return null; }
            public Class<?>[] getAuxiliaryTypes() { return new Class[0]; }
        };
        ArgGroupSpec.Builder builder = ArgGroupSpec.builder().typeInfo(typeInfo);
        assertSame(typeInfo, builder.typeInfo());
    }

    @Test
    public void testArgGroupSpecBuilder_getterGetter() {
        ArgGroupSpec.Builder builder = ArgGroupSpec.builder();
        assertNull(builder.getter());
    }

    @Test
    public void testArgGroupSpecBuilder_getterSetter() {
        CommandLine.Model.IGetter getter = new CommandLine.Model.IGetter() {
            public <T> T get() { return null; }
        };
        ArgGroupSpec.Builder builder = ArgGroupSpec.builder().getter(getter);
        assertSame(getter, builder.getter());
    }

    @Test
    public void testArgGroupSpecBuilder_setterGetter() {
        ArgGroupSpec.Builder builder = ArgGroupSpec.builder();
        assertNull(builder.setter());
    }

    @Test
    public void testArgGroupSpecBuilder_setterSetter() {
        CommandLine.Model.ISetter setter = new CommandLine.Model.ISetter() {
            public <T> T set(T value) { return null; }
        };
        ArgGroupSpec.Builder builder = ArgGroupSpec.builder().setter(setter);
        assertSame(setter, builder.setter());
    }

    @Test
    public void testArgGroupSpecBuilder_scopeGetter() {
        ArgGroupSpec.Builder builder = ArgGroupSpec.builder();
        assertNull(builder.scope());
    }

    @Test
    public void testArgGroupSpecBuilder_scopeSetter() {
        CommandLine.Model.IScope scope = new CommandLine.Model.IScope() {
            public <T> T get() { return null; }
            public <T> T set(T value) { return null; }
        };
        ArgGroupSpec.Builder builder = ArgGroupSpec.builder().scope(scope);
        assertSame(scope, builder.scope());
    }

    // ----------------
    @Test
    public void testParseResult_matchedOptionsSet() {
        @Command(mixinStandardHelpOptions = true) class A {}
        ParseResult pr = new CommandLine(new A()).parseArgs("--help", "--version");
        Set<OptionSpec> matched = pr.matchedOptionsSet();
        assertEquals(2, matched.size());
        assertTrue(matched.contains(pr.commandSpec().findOption("--help")));
        assertTrue(matched.contains(pr.commandSpec().findOption("--version")));
    }

    @Test
    public void testGroupValidationResult_extractBlockingFailure() {
        GroupValidationResult block = new GroupValidationResult(GroupValidationResult.Type.FAILURE_PRESENT);
        List<GroupValidationResult> list = Arrays.asList(
                GroupValidationResult.SUCCESS_PRESENT, GroupValidationResult.SUCCESS_ABSENT, block);

        assertSame(block, GroupValidationResult.extractBlockingFailure(list));
        assertNull(GroupValidationResult.extractBlockingFailure(Arrays.asList(
                GroupValidationResult.SUCCESS_PRESENT, GroupValidationResult.SUCCESS_ABSENT)));
    }

    @Test
    public void testGroupValidationResult_present() {
        assertTrue(GroupValidationResult.SUCCESS_PRESENT.present());
        assertFalse(GroupValidationResult.SUCCESS_ABSENT.present());
        assertFalse(new GroupValidationResult(GroupValidationResult.Type.FAILURE_PRESENT).present());
        assertFalse(new GroupValidationResult(GroupValidationResult.Type.FAILURE_ABSENT).present());
    }

    @Test
    public void testGroupValidationResult_toString() {
        assertEquals("SUCCESS_PRESENT", GroupValidationResult.SUCCESS_PRESENT.toString());
        assertEquals("SUCCESS_ABSENT", GroupValidationResult.SUCCESS_ABSENT.toString());
        assertEquals("FAILURE_PRESENT", new GroupValidationResult(GroupValidationResult.Type.FAILURE_PRESENT).toString());
        assertEquals("FAILURE_ABSENT", new GroupValidationResult(GroupValidationResult.Type.FAILURE_ABSENT).toString());

        CommandLine cmd = new CommandLine(CommandSpec.create());
        ParameterException ex = new ParameterException(cmd, "hello");
        assertEquals("FAILURE_ABSENT: hello", new GroupValidationResult(GroupValidationResult.Type.FAILURE_ABSENT, ex).toString());
    }

    //---

    @Test
    public void testColorScheme_customMarkupMapEmptyByDefault() {
        ColorScheme colorScheme = new ColorScheme.Builder().build();
        assertEquals(Collections.emptyMap(), colorScheme.customMarkupMap());
    }

    static final Help.Ansi.IStyle BOLD = new Help.Ansi.IStyle() {
        public String on() { return "*"; }
        public String off() { return "*"; }
    };
    static final Help.Ansi.IStyle ITALIC = new Help.Ansi.IStyle() {
        public String on() { return "_"; }
        public String off() { return "_"; }
    };
    static final Help.Ansi.IStyle UNDERLINE = new Help.Ansi.IStyle() {
        public String on() { return "#"; }
        public String off() { return "#"; }
    };
    @Test
    public void testColorScheme_customMarkupMapSet() {
        Map<String, Help.Ansi.IStyle> map = new HashMap<String, Help.Ansi.IStyle>();
        map.put("bold", BOLD);
        ColorScheme colorScheme = new ColorScheme.Builder().customMarkupMap(map).build();
        assertEquals(map, colorScheme.customMarkupMap());
        assertNotSame(map, colorScheme.customMarkupMap());

        try {
            colorScheme.customMarkupMap().put("not allowed", Help.Ansi.Style.reset);
            fail("Expected exception");
        } catch (UnsupportedOperationException ok) {
        }
    }

    @Test
    public void testColorScheme_parse() {
        Map<String, Help.Ansi.IStyle> map = new HashMap<String, Help.Ansi.IStyle>();
        map.put("bold", BOLD);
        map.put("italic", ITALIC);
        map.put("underline", UNDERLINE);
        ColorScheme colorScheme = new ColorScheme.Builder().customMarkupMap(map).build();

        Help.Ansi.IStyle[] parsed = colorScheme.parse("italic,bold");
        assertArrayEquals(new Help.Ansi.IStyle[] {ITALIC, BOLD}, parsed);
    }

    @Test
    public void testColorScheme_parseNotFound() {
        Map<String, Help.Ansi.IStyle> map = new HashMap<String, Help.Ansi.IStyle>();
        map.put("bold", BOLD);
        map.put("italic", ITALIC);
        map.put("underline", UNDERLINE);
        ColorScheme colorScheme = new ColorScheme.Builder().customMarkupMap(map).build();

        Help.Ansi.IStyle[] parsed = colorScheme.parse("x,y");
        assertArrayEquals(new Help.Ansi.IStyle[0], parsed);
    }

    @Test
    public void testColorScheme_resetStyleWithoutCustomMap() {
        ColorScheme colorScheme = new ColorScheme.Builder().build();
        assertSame(Help.Ansi.Style.reset, colorScheme.resetStyle());
    }

    @Test
    public void testColorScheme_resetStyleInCustomMap() {
        Map<String, Help.Ansi.IStyle> map = new HashMap<String, Help.Ansi.IStyle>();
        map.put("reset", UNDERLINE);
        ColorScheme colorScheme = new ColorScheme.Builder().customMarkupMap(map).build();
        assertSame(UNDERLINE, colorScheme.resetStyle());
    }

    @Test
    public void testColorScheme_resetStyleNotInCustomMap() {
        Map<String, Help.Ansi.IStyle> map = new HashMap<String, Help.Ansi.IStyle>();
        map.put("underline", UNDERLINE);
        ColorScheme colorScheme = new ColorScheme.Builder().customMarkupMap(map).build();
        assertNotSame(UNDERLINE, colorScheme.resetStyle());
        assertEquals("", colorScheme.resetStyle().on());
        assertEquals("", colorScheme.resetStyle().off());
        assertEquals("picocli.CommandLine$Help$ColorScheme$1", colorScheme.resetStyle().getClass().getName());
    }

    @Test
    public void testColorScheme_stringAnsiOff() {
        Map<String, Help.Ansi.IStyle> map = new HashMap<String, Help.Ansi.IStyle>();
        map.put("underline", UNDERLINE);
        ColorScheme colorScheme = new ColorScheme.Builder().ansi(Help.Ansi.OFF).customMarkupMap(map).build();

        assertEquals("Hello UNDERLINE ME please.", colorScheme.string("Hello @|underline UNDERLINE ME|@ please."));
    }

    @Test
    public void testColorScheme_stringAnsiOn() {
        Map<String, Help.Ansi.IStyle> map = new HashMap<String, Help.Ansi.IStyle>();
        map.put("underline", UNDERLINE);
        ColorScheme colorScheme = new ColorScheme.Builder().ansi(Help.Ansi.ON).customMarkupMap(map).build();

        assertEquals("Hello #UNDERLINE ME# please.", colorScheme.string("Hello @|underline UNDERLINE ME|@ please."));
    }

    @Test
    public void testColorSchemeBuilder_customMarkupMapInitiallyNull() {
        ColorScheme.Builder builder = new ColorScheme.Builder();
        assertNull(builder.customMarkupMap());
    }

    @Test
    public void testColorSchemeBuilder_customMarkupMapSet() {
        Map<String, Help.Ansi.IStyle> map = new HashMap<String, Help.Ansi.IStyle>();
        map.put("bold", BOLD);
        ColorScheme.Builder builder = new ColorScheme.Builder().customMarkupMap(map);
        assertEquals(map, builder.customMarkupMap());
        assertSame(map, builder.customMarkupMap());
    }

    @Test
    public void testColorSchemeBuilder_copyWhenCustomMarkupMapSet() {
        Map<String, Help.Ansi.IStyle> map = new HashMap<String, Help.Ansi.IStyle>();
        map.put("bold", BOLD);
        ColorScheme original = new ColorScheme.Builder().customMarkupMap(map).build();

        ColorScheme.Builder builder = new ColorScheme.Builder(original);
        assertEquals(original.customMarkupMap(), builder.customMarkupMap());
        assertNotSame(original.customMarkupMap(), builder.customMarkupMap());
        assertNotSame(map, builder.customMarkupMap());
    }
}
```