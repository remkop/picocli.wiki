```java
//SubcommandTests
    @Test
    public void testSetNegatableOptionTransformer_BeforeSubcommandsAdded() {
        @Command
        class TopLevel {}
        CommandLine commandLine = new CommandLine(new TopLevel());
        assertEquals(CommandLine.RegexTransformer.class, commandLine.getNegatableOptionTransformer().getClass());
        CustomNegatableOptionTransformer newValue = new CustomNegatableOptionTransformer();
        commandLine.setNegatableOptionTransformer(newValue);
        assertEquals(newValue, commandLine.getNegatableOptionTransformer());

        int childCount = 0;
        int grandChildCount = 0;
        commandLine.addSubcommand("main", createNestedCommand());
        for (CommandLine sub : commandLine.getSubcommands().values()) {
            childCount++;
            assertEquals("subcommand added afterwards is not impacted", CommandLine.RegexTransformer.class, sub.getNegatableOptionTransformer().getClass());
            for (CommandLine subsub : sub.getSubcommands().values()) {
                grandChildCount++;
                assertEquals("subcommand added afterwards is not impacted", CommandLine.RegexTransformer.class, subsub.getNegatableOptionTransformer().getClass());
            }
        }
        assertTrue(childCount > 0);
        assertTrue(grandChildCount > 0);
    }

    @Test
    public void testSetNegatableOptionTransformer_AfterSubcommandsAdded() {
        @Command
        class TopLevel {}
        CommandLine commandLine = new CommandLine(new TopLevel());
        commandLine.addSubcommand("main", createNestedCommand());
        assertEquals(CommandLine.RegexTransformer.class, commandLine.getNegatableOptionTransformer().getClass());
        CustomNegatableOptionTransformer newValue = new CustomNegatableOptionTransformer();
        commandLine.setNegatableOptionTransformer(newValue);
        assertEquals(newValue, commandLine.getNegatableOptionTransformer());

        int childCount = 0;
        int grandChildCount = 0;
        for (CommandLine sub : commandLine.getSubcommands().values()) {
            childCount++;
            assertEquals("subcommand added before IS impacted", newValue, sub.getNegatableOptionTransformer());
            for (CommandLine subsub : sub.getSubcommands().values()) {
                grandChildCount++;
                assertEquals("subsubcommand added before IS impacted", newValue, sub.getNegatableOptionTransformer());
            }
        }
        assertTrue(childCount > 0);
        assertTrue(grandChildCount > 0);
    }
```

```java
//ParameterConsumerTest
    @SuppressWarnings("unchecked")
    @Test(expected = UnsupportedOperationException.class)
    public void testNoDefaultProviderThrowsUnsupportedOperation() throws Exception {
        Class<IParameterConsumer> c = (Class<IParameterConsumer>) Class.forName("picocli.CommandLine$NullParameterConsumer");

        IParameterConsumer provider = CommandLine.defaultFactory().create(c);
        assertNotNull(provider);
        provider.consumeParameters(new Stack<String>(), CommandLine.Model.PositionalParamSpec.builder().build(), CommandSpec.create());
    }
```

```java
//NegatableOptionTest
    @Test
    public void testDefaultTransformerToString() {
        CommandLine.INegatableOptionTransformer transformer = CommandLine.RegexTransformer.createDefault();
        String actual = transformer.toString().substring(0, transformer.toString().lastIndexOf('@'));
        assertEquals("picocli.CommandLine$RegexTransformer[replacements={" +
                "^--no-(\\w(-|\\w)*)$=--$1, " +
                "^--(\\w(-|\\w)*)$=--no-$1, " +
                "^(-|--)(\\w*:)\\+(\\w(-|\\w)*)$=$1$2-$3, " +
                "^(-|--)(\\w*:)\\-(\\w(-|\\w)*)$=$1$2+$3}, " +
                "synopsis={" +
                "^--no-(\\w(-|\\w)*)$=--[no-]$1, " +
                "^--(\\w(-|\\w)*)$=--[no-]$1, " +
                "^(-|--)(\\w*:)\\+(\\w(-|\\w)*)$=$1$2(+|-)$3, " +
                "^(-|--)(\\w*:)\\-(\\w(-|\\w)*)$=$1$2(+|-)$3}]", actual);
    }

    @Test
    public void testDefaultTransformerBuilderRemovePattern() {
        CommandLine.RegexTransformer.Builder builder = new CommandLine.RegexTransformer.Builder();
        builder.addPattern("aaa", "-aaa", "!aaa");
        builder.addPattern("bbb", "-bbb", "!bbb");
        builder.addPattern("ccc", "-ccc", "!ccc");
        assertEquals("-aaa", findForKey(builder.replacements, "aaa"));
        assertEquals("-bbb", findForKey(builder.replacements, "bbb"));
        assertEquals("-ccc", findForKey(builder.replacements, "ccc"));

        CommandLine.RegexTransformer.Builder builder1 = builder.removePattern("bbb");
        assertSame(builder1, builder);

        assertEquals(2, builder.replacements.size());
        assertEquals(2, builder.synopsis.size());

        assertEquals("-aaa", findForKey(builder.replacements, "aaa"));
        assertEquals("-ccc", findForKey(builder.replacements, "ccc"));
        assertNull(builder.replacements.get(Pattern.compile("bbb")));

        builder.removePattern("aaa");

        assertEquals(1, builder.replacements.size());
        assertEquals(1, builder.synopsis.size());

        assertEquals("-ccc", findForKey(builder.replacements, "ccc"));
        assertNull(builder.replacements.get(Pattern.compile("bbb")));
        assertNull(builder.replacements.get(Pattern.compile("aaa")));
    }

    private String findForKey(Map<Pattern, String> map, String pattern) {
        for (Pattern p : map.keySet()) {
            if (p.pattern().equals(pattern)) {
                return map.get(p);
            }
        }
        return null;
    }

```