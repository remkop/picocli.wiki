```
package picocli;

import org.junit.Test;
import picocli.CommandLine.ArgGroup;
import picocli.CommandLine.Model.CommandSpec;
import picocli.CommandLine.Model.CommandUserObject;
import picocli.CommandLine.Model.IAnnotatedElement;
import picocli.CommandLine.Model.PositionalParamSpec;
import picocli.CommandLine.Option;
import picocli.CommandLine.Parameters;

import java.lang.reflect.Method;
import java.util.List;
import java.util.NoSuchElementException;

import static org.junit.Assert.*;

public class CommandUserObjectTest {

    @Test
    public void testDuplicateNegatableOption() {
        class NegOptDupli {
            @Option(names = "--verbose") boolean verbose;
            @Option(names = "--no-verbose", negatable = true) boolean noVerbose;
        }
        try {
            new CommandLine(new NegOptDupli());
            fail("Expected Exception");
        } catch (CommandLine.DuplicateOptionAnnotationsException ex) {
            String cls = NegOptDupli.class.getName();
            assertEquals("Option name '--verbose' is used by both field boolean " + cls + ".noVerbose and field boolean " + cls + ".verbose", ex.getMessage());
        }
    }

    @Test
    public void testUnresolvedPositionalParamIndex() {
        class PositionalUnresolvedIndex {
            @Parameters(index = "${index:-0}") String first;
            @Parameters(index = "${index:-1}") String second;
        }
        CommandLine cmd = new CommandLine(new PositionalUnresolvedIndex());
        PositionalParamSpec first = cmd.getCommandSpec().positionalParameters().get(0);
        assertEquals(CommandLine.Range.valueOf("0"), first.index());
        PositionalParamSpec second = cmd.getCommandSpec().positionalParameters().get(1);
        assertEquals(CommandLine.Range.valueOf("1"), second.index());
    }

    @Test
    public void testCommandSpecRemoveSuccess() {
        class Positional {
            @Parameters(index = "0") String first;
            @Parameters(index = "1") String second;
        }
        CommandLine cmd = new CommandLine(new Positional());
        CommandSpec spec = cmd.getCommandSpec();
        PositionalParamSpec first = spec.positionalParameters().get(0);
        assertEquals(CommandLine.Range.valueOf("0"), first.index());
        PositionalParamSpec second = spec.positionalParameters().get(1);
        assertEquals(CommandLine.Range.valueOf("1"), second.index());

        spec.remove(second);
        assertEquals(1, spec.positionalParameters().size());
        assertSame(first, spec.positionalParameters().get(0));
    }

    @Test
    public void testCommandSpecRemoveFailIfInGroup() {
        class Args {
            @Option(names = "-x") int x;
        }
        class App {
            @ArgGroup(exclusive = false, validate = false, multiplicity = "1",
                    headingKey = "headingKeyXXX", heading = "headingXXX", order = 123)
            Args args;
        }

        CommandLine cmd = new CommandLine(new App(), new InnerClassFactory(this));
        CommandSpec spec = cmd.getCommandSpec();

        try {
            spec.remove(spec.findOption("-x"));
            fail("Expected exception");
        } catch (UnsupportedOperationException ex) {
            assertEquals("Cannot remove ArgSpec that is part of an ArgGroup", ex.getMessage());
        }
    }

    @Test
    public void testCommandSpecRemoveFailIfNotExist() {
        class Positional {
            @Parameters(index = "0") String first;
            @Parameters(index = "1") String second;
        }
        CommandLine cmd = new CommandLine(new Positional());
        CommandSpec spec = cmd.getCommandSpec();
        PositionalParamSpec first = spec.positionalParameters().get(0);
        assertEquals(CommandLine.Range.valueOf("0"), first.index());
        PositionalParamSpec second = spec.positionalParameters().get(1);
        assertEquals(CommandLine.Range.valueOf("1"), second.index());

        CommandLine.Model.ArgSpec other = CommandLine.Model.OptionSpec.builder("--name").build();

        try {
            spec.remove(other);
            fail("Expected exception");
        } catch (NoSuchElementException ex) {
            assertEquals("option --name", ex.getMessage());
        }
    }

    @Test
    public void testCommandSpec_SpecElements() {
        class Positional {
            @CommandLine.Spec CommandSpec spec1;
            @CommandLine.Spec CommandSpec spec2;
            @Parameters(index = "0") String first;
            @Parameters(index = "1") String second;
        }
        CommandLine cmd = new CommandLine(new Positional());
        CommandSpec spec = cmd.getCommandSpec();
        List<IAnnotatedElement> specElements = spec.specElements();
        assertEquals(2, specElements.size());
        assertEquals("spec1", specElements.get(0).getName());
        assertEquals("spec2", specElements.get(1).getName());
    }

    @Test
    public void testCommandSpec_SubcommandsRepeatable() {
        class Positional {
            @Parameters(index = "0") String first;
        }
        CommandLine cmd = new CommandLine(new Positional());
        CommandSpec spec = cmd.getCommandSpec();
        assertFalse("orig", spec.subcommandsRepeatable());
        spec.subcommandsRepeatable(true);
        assertTrue("after", spec.subcommandsRepeatable());
    }

    @Test
    public void testUsageMessageSpec_GetTerminalWidth() {
        fail();
    }

    // CommandUserObject tests
    @Test
    public void testCommandSpecWrapWithoutInspection() {
        String userObject = "hello";
        CommandSpec spec = CommandSpec.wrapWithoutInspection(userObject, CommandLine.defaultFactory());
        assertSame(userObject, spec.userObject());
    }

    @Test
    public void testCreate() {
        String userObject = "hello";
        CommandUserObject cuo = CommandUserObject.create(userObject, CommandLine.defaultFactory());
        assertEquals(String.class, cuo.getType());
        assertSame(userObject, cuo.getInstance());
        assertSame(userObject, cuo.get());
        assertFalse("not a method", cuo.isMethod());
        assertFalse("not a proxy", cuo.isProxyClass());
    }

    static class CmdMethodApp {
        @CommandLine.Command public void hello() {}
    }
    @Test
    public void testIsMethod() {
        List<Method> commandMethods = CommandLine.getCommandMethods(CmdMethodApp.class, null);
        CommandUserObject cuo = CommandUserObject.create(commandMethods.get(0), CommandLine.defaultFactory());
        assertNull(cuo.getType()); // TODO javadoc
        assertSame(commandMethods.get(0), cuo.getInstance());
        assertSame(commandMethods.get(0), cuo.get());
        assertTrue("is a method", cuo.isMethod());
        assertFalse("not a proxy", cuo.isProxyClass());
    }

    static interface ProxyApp {
        @Option(names = "--int") int getInt();
    }
    @Test
    public void testIsProxyFromClass() {
        CommandUserObject cuo = CommandUserObject.create(ProxyApp.class, CommandLine.defaultFactory());
        assertSame(ProxyApp.class, cuo.getType());
        assertFalse("is a method", cuo.isMethod());
        assertTrue("not a proxy", cuo.isProxyClass());

        Object instance = cuo.getInstance();
        assertTrue(instance instanceof ProxyApp);

        ProxyApp got = cuo.get();
        assertSame(instance, got);
    }

    @Test
    public void testCopy() {
        String userObject = "hello";
        CommandUserObject cuo = CommandUserObject.create(userObject, CommandLine.defaultFactory());
        CommandUserObject copy = cuo.prototypicalCopy(); // FIXME remove this method?
        assertEquals(String.class, copy.getType());
        assertEquals("", copy.getInstance());
        assertEquals("", copy.get());
        assertFalse("not a method", copy.isMethod());
        assertFalse("not a proxy", copy.isProxyClass());
    }

}

```