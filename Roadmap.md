= Roadmap 
//:author: Remko Popma
//:email: rpopma@apache.org
//:revnumber: 1.1.0-SNAPSHOT
:revdate: 2017-11-25
//:toc: left
//:numbered:
//:toclevels: 3
//:toc-title: Table of Contents
:source-highlighter: coderay
:icons: font
:imagesdir: images

== Mix-ins
Reusing configurations without subclassing. 
You should be able to bundle some frequently used options (and positional parameters) as a separate class which can be referenced in each custom command. 

For example, help options are common for most, if not all, commands. Let’s create a separate mixin class for them. 

[code,java]
---- 
class HelpOptions {
  @Option(names = {“-h”, “--help”}, usageHelp = true)
  boolean isUsageHelpRequested;

  @Option(names = {“-V”, “--version”}, versionHelp = true)
  boolean isVersionHelpRequested;
}
---- 

You can give your application automatic help by mixing in the `HelpOptions` clss with your application. 
 
[code,java]
---- 
class MyApp {
  @Mixin
  HelpOptions helpOptions;

  @Option(names = {“-o”, “--option”})
  String someOption;

  ...
}
---- 

Picocli will treat this as if the fields in `HelpOptions` were fields of the `MyApp` class. For example:

[code,java]
---- 
MyApp app = CommandLine.populate(new MyApp(), “--version”);
assert app.helpOptions.isVersionHelpRequested;
---- 

This means that the parser needs to track not just the annotated fields, but also what object these fields belong to. A single command line invocation may result in fields of multiple different objects being populated. 