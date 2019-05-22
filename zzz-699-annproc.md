Various fixes:

```
Index: picocli-codegen/src/main/java/picocli/codegen/aot/graalvm/ReflectionConfigGenerator.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- picocli-codegen/src/main/java/picocli/codegen/aot/graalvm/ReflectionConfigGenerator.java	(date 1558522203624)
+++ picocli-codegen/src/main/java/picocli/codegen/aot/graalvm/ReflectionConfigGenerator.java	(date 1558522203624)
@@ -20,11 +20,10 @@
 import javax.lang.model.element.ExecutableElement;
 import javax.lang.model.element.TypeElement;
 import javax.lang.model.element.VariableElement;
-import javax.lang.model.type.ArrayType;
-import javax.lang.model.type.DeclaredType;
-import javax.lang.model.type.PrimitiveType;
+import javax.lang.model.type.*;
 import javax.lang.model.util.SimpleElementVisitor6;
 import javax.lang.model.util.SimpleTypeVisitor6;
+import java.io.File;
 import java.lang.reflect.Field;
 import java.lang.reflect.Method;
 import java.lang.reflect.Modifier;
@@ -152,7 +151,9 @@
                 Method.class.getName(),
                 Object.class.getName(),
                 String.class.getName(),
-                String[].class.getName(),
+                String[].class.getName(), String[].class.getCanonicalName(),
+                File.class.getName(),
+                File[].class.getName(), File[].class.getCanonicalName(),
                 List.class.getName(),
                 Set.class.getName(),
                 Map.class.getName(),
@@ -227,11 +228,11 @@
                 public Void visitVariable(VariableElement e, Void aVoid) {
                     if (!e.asType().getKind().isPrimitive() &&
                             !(e.getKind() == ElementKind.INTERFACE && e.asType().toString().startsWith("java"))) {
-                        getOrCreateClassByName(e.asType().toString());
+                        getOrCreateClassByName(elementTypeName(e.asType()));
                     }
                     if (e.getKind() == ElementKind.FIELD) {
                         TypeElement type = (TypeElement) e.getEnclosingElement();
-                        ReflectedClass cls = getOrCreateClassByName(type.getQualifiedName().toString());
+                        ReflectedClass cls = getOrCreateClassByName(elementTypeName(type.asType()));
                         cls.addField(e.getSimpleName().toString(), e.getModifiers().contains(javax.lang.model.element.Modifier.FINAL));
                     }
                     return null;
@@ -239,13 +240,13 @@
                 @Override public Void visitType(TypeElement e, Void aVoid) {
                     if (!e.asType().getKind().isPrimitive() &&
                             !(e.getKind() == ElementKind.INTERFACE && e.getQualifiedName().toString().startsWith("java"))) {
-                        getOrCreateClassByName(e.getQualifiedName().toString());
+                        getOrCreateClassByName(elementTypeName(e.asType()));
                     }
                     return null;
                 }
                 @Override public Void visitExecutable(ExecutableElement method, Void aVoid) {
                     TypeElement type = (TypeElement) method.getEnclosingElement();
-                    ReflectedClass cls = getOrCreateClassByName(type.getQualifiedName().toString());
+                    ReflectedClass cls = getOrCreateClassByName(elementTypeName(type.asType()));
                     List<? extends VariableElement> parameters = method.getParameters();
                     List<String> paramTypeNames = new ArrayList<String>();
                     for (VariableElement param : parameters) {
@@ -262,9 +263,7 @@
                             }
                             @Override
                             public Void visitDeclared(DeclaredType t, List<String> collect) {
-                                TypeElement typeElement = (TypeElement) t.asElement();
-                                String s = typeElement.getQualifiedName().toString();
-                                collect.add(s); // t.toString() would give "java.util.List<java.io.File>"
+                                collect.add(elementTypeName(t)); // t.toString() would give "java.util.List<java.io.File>"
                                 return null;
                             }
                         }, paramTypeNames);
@@ -275,6 +274,31 @@
             }, null);
         }
 
+        // convert canonical type names (picocli.AutoComplete.App) to class name (picocli.AutoComplete$App)
+        // convert generic (java.util.List<java.io.File>) to raw (java.util.List)
+        private String elementTypeName(TypeMirror typeMirror) {
+            String result = typeMirror.accept(new SimpleTypeVisitor6<String, Void>() {
+                @Override
+                public String visitDeclared(DeclaredType declaredType, Void aVoid) {
+                    TypeElement typeElement = (TypeElement) declaredType.asElement();
+                    if (typeElement.getNestingKind().isNested()) {
+                        return elementTypeName(typeElement.getEnclosingElement().asType()) + "$" + typeElement.getSimpleName();
+                    }
+                    String raw = typeElement.getQualifiedName().toString();
+                    return raw;
+                }
+
+                @Override
+                public String visitArray(ArrayType arrayType, Void aVoid) {
+                    return elementTypeName(arrayType.getComponentType()) + "[]";
+                }
+            }, null);
+            if (result == null) {
+                return typeMirror.toString();
+            }
+            return result;
+        }
+
         private void visitAnnotatedFields(Class<?> cls) {
             if (cls == null) {
                 return;
```

Detect annotations for compile units that have already been compiled:

```
Index: picocli-codegen/src/main/java/picocli/codegen/annotation/processing/AbstractCommandSpecProcessor.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- picocli-codegen/src/main/java/picocli/codegen/annotation/processing/AbstractCommandSpecProcessor.java	(date 1558518640480)
+++ picocli-codegen/src/main/java/picocli/codegen/annotation/processing/AbstractCommandSpecProcessor.java	(date 1558518640480)
@@ -1,5 +1,6 @@
 package picocli.codegen.annotation.processing;
 
+import picocli.CommandLine;
 import picocli.CommandLine.ArgGroup;
 import picocli.CommandLine.Command;
 import picocli.CommandLine.IFactory;
@@ -326,6 +327,22 @@
             if (isValidSubcommandHasNameAttribute(subcommandElement)) {
                 CommandSpec commandSpec = buildCommand(subcommandElement, context, roundEnv);
                 result.add(commandSpec);
+
+                List<? extends Element> enclosedElements = subcommandElement.getEnclosedElements();
+                for (Element enclosed : enclosedElements) {
+                    if (enclosed.getAnnotation(ArgGroup.class) != null) {
+                        buildArgGroup(enclosed, context);
+                    }
+                    if (enclosed.getAnnotation(Mixin.class) != null) {
+                        buildMixin(enclosed, roundEnv, context);
+                    }
+                    if (enclosed.getAnnotation(Option.class) != null) {
+                        buildOption(enclosed, context);
+                    }
+                    if (enclosed.getAnnotation(Parameters.class) != null) {
+                        buildParameter(enclosed, context);
+                    }
+                }
             }
         }
     }
@@ -346,25 +363,29 @@
         logger.fine("Building mixins...");
         Set<? extends Element> explicitMixins = roundEnv.getElementsAnnotatedWith(Mixin.class);
         for (Element element : explicitMixins) {
-            if (element.asType().getKind() != TypeKind.DECLARED) {
-                error(element, "@Mixin must have a declared type, not %s", element.asType());
-                continue;
-            }
-            TypeElement type = (TypeElement) ((DeclaredType) element.asType()).asElement();
-            CommandSpec mixin = buildCommand(type, context, roundEnv);
+            buildMixin(element, roundEnv, context);
+        }
+    }
+
+    private void buildMixin(Element element, RoundEnvironment roundEnv, Context context) {
+        if (element.asType().getKind() != TypeKind.DECLARED) {
+            error(element, "@Mixin must have a declared type, not %s", element.asType());
+            return;
+        }
+        TypeElement type = (TypeElement) ((DeclaredType) element.asType()).asElement();
+        CommandSpec mixin = buildCommand(type, context, roundEnv);
 
-            logger.fine("Built mixin: " + mixin + " from " + element);
-            if (EnumSet.of(ElementKind.FIELD, ElementKind.PARAMETER).contains(element.getKind())) {
-                VariableElement variableElement = (VariableElement) element;
-                String name = element.getAnnotation(Mixin.class).name();
-                if (name.length() == 0) {
-                    name = variableElement.getSimpleName().toString();
-                }
-                Element targetType = element.getEnclosingElement();
-                CommandSpec mixee = buildCommand(targetType, context, roundEnv);
-                context.mixinInfoList.add(new MixinInfo(mixee, name, mixin));
-                logger.fine("Mixin name=" + name + ", target command=" + mixee.userObject());
-            }
+        logger.fine("Built mixin: " + mixin + " from " + element);
+        if (EnumSet.of(ElementKind.FIELD, ElementKind.PARAMETER).contains(element.getKind())) {
+            VariableElement variableElement = (VariableElement) element;
+            String name = element.getAnnotation(Mixin.class).name();
+            if (name.length() == 0) {
+                name = variableElement.getSimpleName().toString();
+            }
+            Element targetType = element.getEnclosingElement();
+            CommandSpec mixee = buildCommand(targetType, context, roundEnv);
+            context.mixinInfoList.add(new MixinInfo(mixee, name, mixin));
+            logger.fine("Mixin name=" + name + ", target command=" + mixee.userObject());
         }
     }
 
@@ -372,24 +393,28 @@
         logger.fine("Building argGroups...");
         Set<? extends Element> explicitArgGroups = roundEnv.getElementsAnnotatedWith(ArgGroup.class);
         for (Element element : explicitArgGroups) {
-            if (element.asType().getKind() != TypeKind.DECLARED && element.asType().getKind() != TypeKind.ARRAY) {
-                error(element, "@ArgGroup must have a declared or array type, not %s", element.asType());
-                continue;
-            }
-            ArgGroupSpec.Builder builder = element.accept(new SimpleElementVisitor6<ArgGroupSpec.Builder, Void>(null) {
-                @Override public ArgGroupSpec.Builder visitVariable(VariableElement e, Void aVoid) {
-                    return ArgGroupSpec.builder(new TypedMember(e, -1));
-                }
-                @Override public ArgGroupSpec.Builder visitExecutable(ExecutableElement e, Void aVoid) {
-                    return ArgGroupSpec.builder(new TypedMember(e));
-                }
-            }, null);
-            if (builder == null) {
-                error(element, "Only methods or variables can be annotated with @ArgGroup, not %s", element);
-            } else {
-                builder.updateArgGroupAttributes(element.getAnnotation(ArgGroup.class));
-                context.argGroups.put(element, builder);
-            }
+            buildArgGroup(element, context);
+        }
+    }
+
+    private void buildArgGroup(Element element, Context context) {
+        if (element.asType().getKind() != TypeKind.DECLARED && element.asType().getKind() != TypeKind.ARRAY) {
+            error(element, "@ArgGroup must have a declared or array type, not %s", element.asType());
+            return;
+        }
+        ArgGroupSpec.Builder builder = element.accept(new SimpleElementVisitor6<ArgGroupSpec.Builder, Void>(null) {
+            @Override public ArgGroupSpec.Builder visitVariable(VariableElement e, Void aVoid) {
+                return ArgGroupSpec.builder(new TypedMember(e, -1));
+            }
+            @Override public ArgGroupSpec.Builder visitExecutable(ExecutableElement e, Void aVoid) {
+                return ArgGroupSpec.builder(new TypedMember(e));
+            }
+        }, null);
+        if (builder == null) {
+            error(element, "Only methods or variables can be annotated with @ArgGroup, not %s", element);
+        } else {
+            builder.updateArgGroupAttributes(element.getAnnotation(ArgGroup.class));
+            context.argGroups.put(element, builder);
         }
     }
 
@@ -397,14 +422,20 @@
         logger.fine("Building options...");
         Set<? extends Element> explicitOptions = roundEnv.getElementsAnnotatedWith(Option.class);
         for (Element element : explicitOptions) {
-            if (context.options.containsKey(element)) { continue; }
-            TypedMember typedMember = extractTypedMember(element, "@Option");
-            if (typedMember != null) {
-                OptionSpec.Builder builder = OptionSpec.builder(typedMember, context.factory);
-                builder.completionCandidates(CompletionCandidatesMetaData.extract(element));
-                builder.converters(TypeConverterMetaData.extract(element));
-                context.options.put(element, builder);
-            }
+            buildOption(element, context);
+        }
+    }
+
+    private void buildOption(Element element, Context context) {
+        if (context.options.containsKey(element)) {
+            return;
+        }
+        TypedMember typedMember = extractTypedMember(element, "@Option");
+        if (typedMember != null) {
+            OptionSpec.Builder builder = OptionSpec.builder(typedMember, context.factory);
+            builder.completionCandidates(CompletionCandidatesMetaData.extract(element));
+            builder.converters(TypeConverterMetaData.extract(element));
+            context.options.put(element, builder);
         }
     }
 
@@ -412,14 +443,20 @@
         logger.fine("Building parameters...");
         Set<? extends Element> explicitParameters = roundEnv.getElementsAnnotatedWith(Parameters.class);
         for (Element element : explicitParameters) {
-            if (context.parameters.containsKey(element)) { continue; }
-            TypedMember typedMember = extractTypedMember(element, "@Parameters");
-            if (typedMember != null) {
-                PositionalParamSpec.Builder builder = PositionalParamSpec.builder(typedMember, context.factory);
-                builder.completionCandidates(CompletionCandidatesMetaData.extract(element));
-                builder.converters(TypeConverterMetaData.extract(element));
-                context.parameters.put(element, builder);
-            }
+            buildParameter(element, context);
+        }
+    }
+
+    private void buildParameter(Element element, Context context) {
+        if (context.parameters.containsKey(element)) {
+            return;
+        }
+        TypedMember typedMember = extractTypedMember(element, "@Parameters");
+        if (typedMember != null) {
+            PositionalParamSpec.Builder builder = PositionalParamSpec.builder(typedMember, context.factory);
+            builder.completionCandidates(CompletionCandidatesMetaData.extract(element));
+            builder.converters(TypeConverterMetaData.extract(element));
+            context.parameters.put(element, builder);
         }
     }
 
```