= Groovy 2.5 CliBuilder Renewal
//:author: Remko Popma
//:email: rpopma@apache.org
:revnumber: Groovy 2.5
:revdate: 2018-05-01
//:toc: left
//:numbered:
//:toclevels: 2
:source-highlighter: coderay
:icons: font
:imagesdir: images

The `CliBuilder` class for quickly and concisely building command line applications has been renewed in Apache Groovy 2.5.
This article highlights what is new.

== Multiple Parsing Libraries
Previous versions of CliBuilder used Apache https://commons.apache.org/proper/commons-cli/index.html[Commons CLI] as the underlying parser library. From Groovy 2.5, there is an alternative, https://github.com/remkop/picocli[picocli] version of CliBuilder.
This enables usage help with ANSI colors, strongly typed options and positional parameters, and
planned future support for subcommands, autocompletion and other picocli features.

How does this impact you as a user? In prior versions of Groovy, `CliBuilder` lived in the `groovy.util` package, so it was always available for applications
without requiring an explicit import. In Groovy 2.5, the `groovy.util.CliBuilder` class has been deprecated. The class
still exists, but it delegates all functionality to the (TBD) implementation.

The picocli version lives in `groovy.cli.picocli.CliBuilder`. From Groovy 2.6, this will be the main version of `CliBuilder`.

Significant effort went into making the picocli version backwards compatible, but for applications that really need it,
the Commons CLI version is still available in `groovy.cli.commons.CliBuilder`.

== Typed Options
Options can be boolean flags or they can take one or more option parameters.
In previous versions of `CliBuilder`, you would have to specify `args: 1` for options that need a parameter, or
`args: '+'` for options that accept multiple parameters.

This version of `CliBuilder` adds support for typed options. This is convenient when processing parse results,
but additionally, the number of arguments is inferred from the type,
so if the type is specified, `args` can be omitted.

For example:

[source,groovy]
----
def cli = new CliBuilder()
cli.a(type: String, 'a-arg')
cli.b(type: boolean, 'b-arg')
cli.c(type: Boolean, 'c-arg')
cli.d(type: int, 'd-arg')
cli.e(type: Long, 'e-arg')
cli.f(type: Float, 'f-arg')
cli.g(type: BigDecimal, 'g-arg')
cli.h(type: File, 'h-arg')
cli.i(type: RoundingMode, 'i-arg')

def argz = '''-a John -b -d 21 -e 1980 -f 3.5 -g 3.14159
    -h cv.txt -i DOWN and some more'''.split()

def options = cli.parse(argz)
assert options.a == 'John'
assert options.b
assert !options.c
assert options.d == 21
assert options.e == 1980L
assert options.f == 3.5f
assert options.g == 3.14159
assert options.h == new File('cv.txt')
assert options.i == RoundingMode.DOWN
assert options.arguments() == ['and', 'some', 'more']
----

The Commons CLI-based `CliBuilder` supports primitives, numeric types, files, enums and arrays thereof
(using http://docs.groovy-lang.org/2.5.0-SNAPSHOT/html/gapi/index.html?org/codehaus/groovy/runtime/StringGroovyMethods.html#asType[StringGroovyMethods#asType(String, Class)]).
The picocli-based `CliBuilder` supports those http://picocli.info/#_built_in_types[and more].

== Annotations
From this release, Groovy offers an annotation API for processing command line arguments.

Applications can annotate fields or methods with `@groovy.cli.Option` or `@groovy.cli.Unparsed`.
When the parser matches a command line argument with an option name or positional parameter, the value is converted
to the correct type and injected into the field or method.
The `@Option` annotation is for named options, while the `@Unparsed` annotation is for positional parameters.

=== Annotating Getter Methods of an Interface
One way to use the annotations is on the getter methods of an interface. For example:
[source,groovy]
----
interface IHello {
    @Option(shortName='h', description='display usage') Boolean help()   <1>
    @Option(shortName='u', description='user name')     String user()    <2>
    @Unparsed(description = 'positional parameters')    List remaining() <3>
}
----
<1> Specify a Boolean option set using `-h` or `--help`
<2> Specify a String option set using `-u` or `--userName`
<3> Specify where any remaining parameters will be stored

How to use this interface:
[source,groovy]
----
def cli = new CliBuilder(name: 'groovy Greeter')
def argz = '--user Groovologist'.split()
IHello greeter = cli.parseFromSpec(IHello, argz)
assert greeter.user() == 'Groovologist'

greeter = cli.parseFromSpec(GreeterI, ['--help', 'Some', 'Other', 'Args'] as String[])
assert greeter.help()
cli.usage()
assert options.remaining() == ['Some', 'Other', 'Args']
----
This prints the following usage help message:
[source]
----
Usage: groovy Greeter [-h] [-u=<user>] [<remaining>...]
      [<remaining>...]   positional parameters
  -u, --user=<user>      user name
  -h, --help             display usage
----

=== Annotating Fields or Setter Methods of a Class
Another way to use the annotations is on the fields or setter methods of a class. For example:
[source,groovy]
----
class Hello {
    @Option(shortName='h', description='display usage')
    Boolean help                // <1>

    private String user
    @Option(shortName='u', description='user name')
    void setUser(String user) { // <2>
        this.user = user
    }
    String getUser() { user }

    @Unparsed(description = 'positional parameters')
    List remaining              // <3>
}
----
<1> Indicate that the `help` Boolean property is an option
<2> Indicate that the `user` String property (with explicit setter) is an option
<3> Specify where any remaining args will be stored

The annotated class can be used as follows:
[source,groovy]
----
String[] argz = ['--user', 'Groovologist', 'foo']

def cli = new CliBuilder(usage: 'groovy Greeter [option]') // <1>
Hello greeter = cli.parseFromInstance(new Hello(), argz)   // <2>
assert greeter.user == 'Groovologist'                      // <3>
assert greeter.remaining == ['foo']                        // <4>
----
<1> Create a `CliBuilder` instance
<2> Extract options from the annotated instance, parse arguments, and populate and return the supplied instance
<3> Verify that the String option value has been assigned to the property
<4> Verity the remaining arguments property

When `parseFromInstance` is called, `CliBuilder` again first reads the annotations and then parses the command line
arguments. When an option matches an argument the associated field is set or setter method is called.
If the option is not matched, the field or setter remains unchanged, with one exception: boolean (and Boolean)
options are set to `false` when not matched. Finally, the `parseFromInstance` method returns the specified instance.

It is then up to the application to check the instance properties and do something with the values found.

== Typed Positional Parameters
If all positional parameters have the same type, the `@Unparsed` annotation can be on an array type other than `String[]`.
Again, the type conversion is done using http://docs.groovy-lang.org/2.5.0-SNAPSHOT/html/gapi/index.html?org/codehaus/groovy/runtime/StringGroovyMethods.html#asType[StringGroovyMethods#asType(String, Class)]
in the commons-cli version, while the picocli-based `CliBuilder` supports a http://picocli.info/#_built_in_types[superset] of those types.

This functionality is only available for the annotations API, not for the dynamic API. For example:

[source,groovy]
----
interface TypedPositionals {
    @Unparsed Integer[] nums()
}
----

The code below demonstrates the type conversion:
[source,groovy]
----
void testTypedUnparsedFromInterface() {
    def argz = '12 34 56'.split()
    def cli = new CliBuilder()
    def options = cli.parseFromSpec(TypedPositionals, argz)
    assert options.nums() == [12, 34, 56]
}
----


== Commons CLI Features
* mutually exclusive options

== Picocli Features
* Map support, with strong typing for keys and values
* Support for Lists with strongly typed values
* Control the usage help message with the `usageMessage` property
* ANSI colors in the usage help message

== Gotchas/Incompatibilities
* `parser`
* `formatter`
* single hyphen for longOption
*