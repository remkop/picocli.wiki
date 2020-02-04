```
package picocli.codegen.docgen.manpage;

import picocli.CommandLine;
import picocli.CommandLine.Command;
import picocli.CommandLine.Help.Ansi.IStyle;
import picocli.CommandLine.Help.Ansi.Style;
import picocli.CommandLine.Help.Ansi.Text;
import picocli.CommandLine.Help.ColorScheme;
import picocli.CommandLine.Help.IOptionRenderer;
import picocli.CommandLine.Help.IParamLabelRenderer;
import picocli.CommandLine.Help.IParameterRenderer;
import picocli.CommandLine.Model.CommandSpec;
import picocli.CommandLine.Model.OptionSpec;
import picocli.CommandLine.Model.PositionalParamSpec;
import picocli.CommandLine.Option;
import picocli.CommandLine.Parameters;
import picocli.codegen.util.Util;

import java.io.File;
import java.io.FileWriter;
import java.io.IOException;
import java.io.PrintWriter;
import java.util.List;
import java.util.Map;
import java.util.concurrent.Callable;

import static java.lang.String.format;

public class ManPageGenerator {
    static final IStyle BOLD = new IStyle() {
        public String on()  { return "*"; }
        public String off() { return "*"; }
    };
    static final IStyle ITALIC = new IStyle() {
        public String on()  { return "_"; }
        public String off() { return "_"; }
    };
    static final ColorScheme COLOR_SCHEME = new ColorScheme.Builder(CommandLine.Help.Ansi.ON).
            commands(BOLD).options(BOLD).optionParams(ITALIC).parameters(ITALIC).build();

    @Command(name = "gen-manpage",
            description = {"Generates an AsciiDoc file in the manpage format. " +
                    "The generated AsciiDoc file can be passed to asciidoc with the `--backend manpage` option " +
                    "to convert it to a groff man page.",
                    "See https://asciidoctor.org/docs/user-manual/#man-pages"},
            mixinStandardHelpOptions = true,
            version = "picocli-codegen ${COMMAND-NAME} " + CommandLine.VERSION)
    private static class App implements Callable<Integer> {

        @Parameters(arity = "1..*", description = "One or more classes to generate man pages for.")
        Class<?>[] classes = new Class<?>[0];

        @Option(names = {"-c", "--factory"}, description = "Optionally specify the fully qualified class name of the custom factory to use to instantiate the command class. " +
                "When omitted, the default picocli factory is used.")
        String factoryClass;

        @Option(names = {"-d", "--outdir"}, defaultValue = ".",
                description = "Output directory to write the result to. " +
                        "If not specified, the output is written to the standard output stream.")
        File directory;

        public Integer call() throws Exception {
            List<CommandSpec> specs = Util.getCommandSpecs(factoryClass, classes);
            generateManPage(directory, specs.toArray(new CommandSpec[0]));
            return 0;
        }

    }

    public static void main(String[] args) {
        System.exit(new CommandLine(new App()).execute(args));
    }

    public static void generateManPage(File directory, CommandSpec... specs) throws IOException {
        for (CommandSpec spec : specs) {
            generateSingleManPage(directory, spec);

            // recursively create man pages for subcommands
            for (CommandLine sub : spec.subcommands().values()) {
                generateManPage(directory, sub.getCommandSpec());
            }
        }
    }

    private static void generateSingleManPage(File directory, CommandSpec spec) throws IOException {
        FileWriter writer = null;
        PrintWriter pw = null;
        try {
            if (directory != null && !directory.exists() && !directory.mkdirs()) {
                System.err.println("Unable to mkdirs for " + directory.getAbsolutePath());
            }
            writer = new FileWriter(new File(directory, makeFileName(spec)));
            pw = new PrintWriter(writer);
            generateSingleManPage(pw, spec);
        } finally {
            Util.closeSilently(pw);
            Util.closeSilently(writer);
        }
    }

    private static String makeFileName(CommandSpec spec) {
        String result = spec.qualifiedName("-") + ".adoc";
        return result.replaceAll("\\s", "_");
    }

    public static void generateSingleManPage(PrintWriter pw, CommandSpec spec) {
        spec.commandLine().setColorScheme(COLOR_SCHEME);

        pw.printf("// tag::generated-manpage[]%n");
        genHeader(pw, spec);
        genOptions(pw, spec);
        genPositionals(pw, spec);
        genCommands(pw, spec);
        genExitStatus(pw, spec);
        genFooter(pw, spec);
        pw.printf("// end::generated-manpage[]%n");
    }

    static void genHeader(PrintWriter pw, CommandSpec spec) {
        pw.printf("// tag::generated-man-header[]%n");
        pw.printf(":doctype: manpage%n");
        //pw.printf(":authors: %s%n", spec.userObject()); // author
        pw.printf(":revnumber: %s%n", versionString(spec)); // version
        pw.printf(":manmanual: %s%n", manualTitle(spec));
        pw.printf(":mansource: %s%n", versionString(spec)); // spec.qualifiedName("-").toUpperCase()
        pw.printf(":man-linkstyle: pass:[blue R < >]%n");
        pw.printf("= %s(1)%n", spec.qualifiedName("-")); // command name (lower case)
        pw.printf("// end::generated-man-header[]%n");
        pw.println();

        pw.printf("// tag::generated-man-name-section[]%n");
        pw.printf("== Name%n%n");
        pw.printf("%s - %s%n", spec.qualifiedName("-"), headerDescriptionString(spec)); // name and description
        pw.printf("// end::generated-man-name-section[]%n");
        pw.println();

        pw.printf("// tag::generated-man-synopsis[]%n");
        pw.printf("== Synopsis%n%n");
        pw.printf("%s", synopsisString(spec));
        pw.printf("// end::generated-man-synopsis[]%n");
        pw.println();

        pw.printf("// tag::generated-man-description[]%n");
        pw.printf("== Description%n%n");
        pw.printf("%s%n", join("%n", (Object[]) spec.usageMessage().description())); // description
        pw.printf("// end::generated-man-description[]%n");
        pw.println();
    }

    private static String versionString(CommandSpec spec) {
        return spec.version().length == 0 ? "" : spec.version()[0].replaceAll(":", " ");
    }

    private static String manualTitle(CommandSpec spec) {
        CommandSpec parent = spec;
        while (parent.parent() != null) {
            parent = parent.parent();
        }
        String name = parent.name();
        return Character.toUpperCase(name.charAt(0)) + name.substring(1) + " Manual";
    }

    private static String headerDescriptionString(CommandSpec spec) {
        String[] headerDescription = spec.usageMessage().header();
        if (headerDescription == null || headerDescription.length == 0 || headerDescription[0] == null || headerDescription[0].length() == 0) {
            headerDescription = spec.usageMessage().description();
        }
        return join("%n", (Object[]) headerDescription);
    }

    private static String synopsisString(CommandSpec spec) {
        String synopsis = spec.commandLine().getHelp().synopsis(0);
        return replaceAll(synopsis, Style.reset.off(), "");
    }

    static void genOptions(PrintWriter pw, CommandSpec spec) {
        if (spec.options().isEmpty()) {
            return;
        }
        pw.printf("// tag::generated-man-options[]%n");
        pw.printf("== Options%n");

        IOptionRenderer optionRenderer = spec.commandLine().getHelp().createDefaultOptionRenderer();
        IParamLabelRenderer paramLabelRenderer = spec.commandLine().getHelp().createDefaultParamLabelRenderer();
        for (OptionSpec option : spec.options()) {
            pw.println();
            Text[][] rows = optionRenderer.render(option, paramLabelRenderer, COLOR_SCHEME);
            pw.printf("%s::%n", replaceAll(join(", ", rows[0][1], rows[0][3]), Style.reset.off(), ""));
            pw.printf("  %s%n", replaceAll(rows[0][4].toString(), Style.reset.off(), ""));
            for (int i = 1; i < rows.length; i++) {
                pw.printf("+%n%s%n", replaceAll(rows[i][4].toString(), Style.reset.off(), ""));
            }
        }
        pw.printf("// end::generated-man-options[]%n");
        pw.println();
    }

    static void genPositionals(PrintWriter pw, CommandSpec spec) {
        if (spec.positionalParameters().isEmpty()) {
            return;
        }
        pw.printf("// tag::generated-man-arguments[]%n");
        pw.printf("== Arguments%n");

        IParameterRenderer parameterRenderer = spec.commandLine().getHelp().createDefaultParameterRenderer();
        IParamLabelRenderer paramLabelRenderer = spec.commandLine().getHelp().createDefaultParamLabelRenderer();
        for (PositionalParamSpec positional : spec.positionalParameters()) {
            pw.println();
            Text[][] rows = parameterRenderer.render(positional, paramLabelRenderer, COLOR_SCHEME);
            pw.printf("%s::%n", replaceAll(join(", ", rows[0][1], rows[0][3]), Style.reset.off(), ""));
            pw.printf("  %s%n", replaceAll(rows[0][4].toString(), Style.reset.off(), ""));
            for (int i = 1; i < rows.length; i++) {
                pw.printf("+%n%s%n", replaceAll(rows[i][4].toString(), Style.reset.off(), ""));
            }
        }
        pw.printf("// end::generated-man-arguments[]%n");
        pw.println();
    }

    static void genCommands(PrintWriter pw, CommandSpec spec) {
        if (spec.subcommands().isEmpty()) {
            return;
        }
        pw.printf("// tag::generated-man-commands[]%n");
        pw.printf("== Commands%n");

        for (CommandLine.Help subHelp : spec.commandLine().getHelp().subcommands().values()) {
            pw.println();

            Text namesText = subHelp.commandNamesText(", ");
            String names = replaceAll(namesText.toString(), Style.reset.off(), "");
            pw.printf("%s::%n", names);

            CommandLine.Model.UsageMessageSpec usage = subHelp.commandSpec().usageMessage();
            String header = !empty(usage.header())
                    ? usage.header()[0]
                    : (!empty(usage.description()) ? usage.description()[0] : "");
            Text[] lines = COLOR_SCHEME.ansi().text(format(header)).splitLines();

            pw.printf("  %s%n", replaceAll(lines[0].toString(), Style.reset.off(), ""));
            for (int i = 1; i < lines.length; i++) {
                pw.printf("+%n%s%n", replaceAll(lines[i].toString(), Style.reset.off(), ""));
            }
        }
        pw.printf("// end::generated-man-commands[]%n");
        pw.println();
    }

    static void genExitStatus(PrintWriter pw, CommandSpec spec) {
        if (spec.usageMessage().exitCodeList().isEmpty()) {
            return;
        }
        pw.printf("// tag::generated-man-exit-status[]%n");
        pw.printf("== Exit status%n");

        for (Map.Entry<String, String> entry : spec.usageMessage().exitCodeList().entrySet()) {
            pw.println();
            pw.printf("*%s*::%n", COLOR_SCHEME.ansi().text(entry.getKey().trim()));
            pw.printf("  %s%n", COLOR_SCHEME.ansi().text(entry.getValue()));
        }
        pw.printf("// end::generated-man-exit-status[]%n");
        pw.println();
    }

    static void genFooter(PrintWriter pw, CommandSpec spec) {
        if (spec.usageMessage().footerHeading().length() == 0 || spec.usageMessage().footer().length == 0) {
            return;
        }
        String heading = spec.usageMessage().footerHeading();
        heading = heading.length() == 0 ? "Footer" : heading.replaceAll("%n", " ");
        pw.printf("// tag::generated-man-footer[]%n");
        pw.printf("== %s%n", COLOR_SCHEME.ansi().text(heading));

        for (String line : spec.usageMessage().footer()) {

            pw.println();
            pw.println("[%hardbreaks]"); // preserve line breaks
            pw.printf("%s%n", COLOR_SCHEME.ansi().text(format(line)));
        }
        pw.printf("// end::generated-man-footer[]%n");
        pw.println();
    }

    private static String join(String sep, Object... lines) {
        StringBuilder sb = new StringBuilder();
        for (Object line : lines) {
            if (sb.length() > 0) { sb.append(sep); }
            sb.append(line);
        }
        return sb.toString();
    }

    private static String replaceAll(String str, String find, String replacement) {
        String result = str.replace(find, replacement);
        while (!result.equals(str)) {
            str = result;
            result = str.replace(find, replacement);
        }
        return result;
    }
    private static boolean empty(Object[] array) { return array == null || array.length == 0; }
}
```

```
Index: picocli-codegen/src/test/java/picocli/codegen/docgen/manpage/ManPageGeneratorTest.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- picocli-codegen/src/test/java/picocli/codegen/docgen/manpage/ManPageGeneratorTest.java	(date 1580816303089)
+++ picocli-codegen/src/test/java/picocli/codegen/docgen/manpage/ManPageGeneratorTest.java	(date 1580816303089)
@@ -2,13 +2,18 @@
 
 import org.junit.Test;
 import picocli.CommandLine;
+import picocli.CommandLine.Command;
 
 import java.io.File;
 import java.io.IOException;
 import java.io.InputStream;
 import java.io.PrintWriter;
 import java.io.StringWriter;
+import java.nio.charset.Charset;
+import java.util.LinkedHashMap;
 import java.util.List;
+import java.util.Map;
+import java.util.concurrent.Callable;
 
 import static org.junit.Assert.*;
 
@@ -20,7 +25,7 @@
 
     @Test
     public void generateManPage() throws IOException {
-        @CommandLine.Command(name = "myapp", mixinStandardHelpOptions = true,
+        @Command(name = "myapp", mixinStandardHelpOptions = true,
                 version = {
                         "Versioned Command 1.0",
                         "Picocli " + picocli.CommandLine.VERSION,
@@ -51,7 +56,79 @@
         ManPageGenerator.generateSingleManPage(pw, new CommandLine(new MyApp()).getCommandSpec());
         pw.flush();
 
-        assertEquals(read("/myapp.manpage.adoc"), sw.toString());
+        assertEquals(read("/myapp.manpage.adoc").replace("\n", System.getProperty("line.separator")), sw.toString());
+    }
+
+    enum Format { CSV, TSV }
+    @Test
+    public void testImport() {
+        @Command(name = "import",
+                description = "Imports data from a file into the infra inventory db.",
+                footerHeading = "%nExample:%n",
+                footer = {
+                        "# This imports all rows from the EQDC_DC2.0_IP_Allocation_v1.20.csv file into the `${table.hosts}` table.",
+                        "@|bold ${COMMAND-FULL-NAME} -v src/test/resources/EQDC_DC2.0_IP_Allocation_v1.20.csv -Chostname=hostname " +
+                                "-Chw_type=server_type -Cenv=class -Cdeviceid=${column.deviceid} -Cenv=env -Cteam=team -COS=os " +
+                                "-Cremarks=description -Crack=rack -Clocation=datacenter -Cmgmt_ip=management_ip -Cfront_ip=front_ip " +
+                                "-Cilo_ip=ilo_ip -Capp=application|@",
+                        "",
+                        "# This imports all rows from the network.csv file into the `network` table.",
+                        "@|bold ${COMMAND-FULL-NAME} -v --table=network src/test/resources/network.csv -Cdesc=purpose -CDC=datacenter -Csubnet=subnet -Cgateway=gateway -Cvlanid=network|@"
+
+                })
+        class ImportCommand {
+
+            @CommandLine.Option(names = {"-o", "--format"}, defaultValue = "CSV",
+                    description = "File format. Valid values: ${COMPLETION-CANDIDATES}. Default: ${DEFAULT-VALUE}")
+            Format format;
+
+            @CommandLine.Parameters(description = "The file to import.")
+            File file;
+
+            @CommandLine.Option(names = {"-e", "--encoding"}, defaultValue = "Shift_JIS",
+                    description = "Character encoding of the file to import. Default: ${DEFAULT-VALUE}")
+            Charset charset;
+
+            @CommandLine.Option(names = {"-C", "--column"}, paramLabel = "<file-column>=<db-column>", required = true,
+                    description = {"Key-value pair specifying the column mapping between the import file column name and the destination table column name."})
+            Map<String, String> columnMapping;
+
+            @CommandLine.Option(names = {"-W", "--column-value"}, paramLabel = "<db-column>=<value>",
+                    description = {"Key-value pair specifying the destination table column name and the value to set it to."})
+            Map<String, String> columnValues = new LinkedHashMap<String, String>();
+
+            @CommandLine.Option(names = {"--indexed"}, description = "If true, use indexed access in the file, so specify the (1-based) file column index instead of the file column name.")
+            boolean indexed;
+
+            @CommandLine.Option(names = {"--no-header"}, negatable = true, defaultValue = "true",
+                    description = "By default, or if `--header` is specified, the first line of the file is a list of the column names. " +
+                            "If `--no-header` is specified, the first line of the file is data (and indexed access is used).")
+            boolean header;
+
+            @CommandLine.Option(names = {"-n", "--dry-run"},
+                    description = "Don't actually add the row(s), just show if they exist and/or will be ignored..")
+            boolean dryRun;
+
+            @CommandLine.Option(names = {"-t", "--table"}, paramLabel = "<tableName>",
+                    description = {"Name of the table that the CRUD operations apply to. Default: ${table.hosts}."})
+            public void setTableName(String tableName) {
+            }
+
+            @CommandLine.Option(names = {"-v", "--verbose"},
+                    description = {
+                            "Specify multiple -v options to increase verbosity.",
+                            "For example, `-v -v -v` or `-vvv`"})
+            public void setVerbosity(boolean[] verbosity) {
+            }
+        }
+        StringWriter sw = new StringWriter();
+        PrintWriter pw = new PrintWriter(sw); //System.out, true
+        ManPageGenerator.generateSingleManPage(pw, new CommandLine(new ImportCommand()).getCommandSpec());
+        pw.flush();
+
+        String expected = ""; //read("/myapp.manpage.adoc").replace("\n", System.getProperty("line.separator"))
+        assertEquals(expected, sw.toString());
+
     }
 
     private String read(String resource) throws IOException {
```