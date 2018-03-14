# Feedback on the 3.0 API 

The picocli 3.0 API is still in alpha, so it can be changed (and it is still changing).

One of the design goals is that the new API facilitates creating internal DSL (domain specific language) constructs in your favorite JVM language. Please [give feedback](https://github.com/remkop/picocli/issues) if you see something that can be improved. 

Please see the [Programmatic API](https://github.com/remkop/picocli/wiki/Programmatic-API) page for examples and explanation of the new API elements.

Specific points I'm interested in:
* The `ParseResult` class: any methods missing, could be made more convenient, naming that could be improved?
* Building a "spec" for the Command, Option and PositionalParams: for example, the getters and setters do not follow JavaBean naming conventions (not prefixed with `get` or `set`). Would this cause inconvenience in any JVM language?