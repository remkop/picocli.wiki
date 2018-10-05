```
└─main
    ├─java
    │  └─picocli
    │      ├─annotation
    │      │  └─processor
    │      │          CommandSpecProcessor.java
    │      │
    │      └─codegen
    │          └─aot
    └─resources
        └─META-INF
            └─services
                    javax.annotation.processing.Processor
```


----
picocli.annotation.processor.CommandSpecProcessor

----
```
package picocli.annotation.processor;

import picocli.CommandLine;
import picocli.CommandLine.Command;
import picocli.CommandLine.Model.CommandSpec;

import javax.annotation.processing.AbstractProcessor;
import javax.annotation.processing.ProcessingEnvironment;
import javax.annotation.processing.RoundEnvironment;
import javax.annotation.processing.SupportedAnnotationTypes;
import javax.lang.model.element.Element;
import javax.lang.model.element.ElementKind;
import javax.lang.model.element.ExecutableElement;
import javax.lang.model.element.TypeElement;
import javax.lang.model.element.VariableElement;
import javax.lang.model.type.DeclaredType;
import javax.lang.model.type.TypeKind;
import javax.lang.model.type.TypeMirror;
import javax.tools.Diagnostic;
import java.lang.reflect.Method;
import java.util.HashMap;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import java.util.Stack;

@SupportedAnnotationTypes("picocli.*")
public class CommandSpecProcessor extends AbstractProcessor {
    private ProcessingEnvironment processingEnv;

    @Override
    public synchronized void init(ProcessingEnvironment processingEnv) {
        this.processingEnv = processingEnv;
    }

    @Override
    public boolean process(Set<? extends TypeElement> annotations, RoundEnvironment roundEnv) {
        Set<? extends Element> explicitCommands = roundEnv.getElementsAnnotatedWith(Command.class);
        Map<Element, CommandSpec> commands = new HashMap<Element, CommandSpec>();
        for (Element element : explicitCommands) {
            CommandSpec spec = CommandSpec.wrapWithoutInspection(element);
            commands.put(element, spec);
//            if (element.)
            System.out.printf("@Command: cls=%s, type=%s, enclosed=%s, enclosing=%s, kind=%s%n", element.getClass().getName(), element.asType(), element.getEnclosedElements(), element.getEnclosingElement(), element.getKind());
            if (element.getKind() == ElementKind.CLASS) {
                TypeElement superClass = superClassFor((TypeElement) element);
                System.out.printf("  super: cls=%s, type=%s, enclosed=%s, enclosing=%s, kind=%s%n", superClass.getClass().getName(), superClass.asType(), superClass.getEnclosedElements(), superClass.getEnclosingElement(), superClass.getKind());
            } else if (element.getKind() == ElementKind.METHOD) {
                ExecutableElement method = (ExecutableElement) element;
                System.out.printf("  method: varargs=%s, returnType=%s, receiverType=%s, params=%s, typeParams=%s%n", method.isVarArgs(), method.getReturnType(), method.getReceiverType(), method.getParameters(), method.getTypeParameters());
                for (VariableElement variable : method.getParameters()) {
                    System.out.printf("    variable: name=%s, annotationMirrors=%s, @Option=%s, @Parameters=%s%n", variable.getSimpleName(), variable.getAnnotationMirrors(), variable.getAnnotation(
                            CommandLine.Option.class), variable.getAnnotation(CommandLine.Parameters.class));
                }
            }
        }

        System.out.println("Found annotations: " + annotations);
        //processingEnv.getMessager().printMessage(Diagnostic.Kind.MANDATORY_WARNING, "Found annotations: " + annotations);
        for (TypeElement annotation : annotations) {
            Set<? extends Element> annotatedElements = roundEnv.getElementsAnnotatedWith(annotation);
            //processingEnv.getMessager().printMessage(Diagnostic.Kind.WARNING, annotatedElements + " is annotated with " + annotation);
            System.out.println(annotatedElements + " is annotated with " + annotation);
            // …
        }

        return false;
    }



    /**
     * Obtains the super type element for a given type element.
     *
     * @param element The type element
     * @return The super type element or null if none exists
     */
    static TypeElement superClassFor(TypeElement element) {
        TypeMirror superclass = element.getSuperclass();
        if (superclass.getKind() == TypeKind.NONE) {
            return null;
        }
        DeclaredType kind = (DeclaredType) superclass;
        return (TypeElement) kind.asElement();
    }
    /**
     * Utility class providing some defensive coding convenience methods.
     */
    private static final class Assert {
        /**
         * Throws a NullPointerException if the specified object is null.
         * @param object the object to verify
         * @param description error message
         * @param <T> type of the object to check
         * @return the verified object
         */
        static <T> T notNull(T object, String description) {
            if (object == null) {
                throw new NullPointerException(description);
            }
            return object;
        }
        static boolean equals(Object obj1, Object obj2) { return obj1 == null ? obj2 == null : obj1.equals(obj2); }
        static int hashCode(Object obj) {return obj == null ? 0 : obj.hashCode(); }
        static int hashCode(boolean bool) {return bool ? 1 : 0; }
        private Assert() {} // private constructor: never instantiate
    }

}
```