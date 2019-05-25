## Annotation Processor

This release includes the first cut of an annotation processor that can build a model from the picocli annotations at compile time rather than at runtime. 

Use this if you’re interested in:
* **Compile time error checking**. Some combinations of annotations and attributes are invalid. The annotation processor will let you know immediately instead of when you run your tests, resulting in shorter feedback cycles.
* **Graal native images**. The annotation processor generates/updates Graal configuration files under `$OUTPUT_CLASSES/META-INF/native-image` during compilation. By embedding these configuration files, your jar is instantly Graal-enabled. In most cases no further configuration is needed to generate a native image.

### Enabling the Annotation Processor

### Processor Options

### Graal Example
