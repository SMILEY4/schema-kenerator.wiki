
## Add additional information like title and description ?

**Using schema-kenerator-core Annotations**

Classes and properties can be annotated using annotations from the schema-kenerator-core package. These include for example `@SchemaTitle`, `@SchemaDescription`, `@SchemaExample`, `@SchemaDefault` or `@SchemaDeprecated`. The kotlin annotation `@Deprecated` is also recognized.

After generating json- or swagger-schemas (and before compiling them into the final result), information from the detected annotations can be added to the generated schema using the corresponding steps: `handleTitleAnnotation()`, `handleDescriptionAnnotation()`, `handleExampleAnnotation()`, `handleDefaultAnnotation()`, `handleDeprecatedAnnotation()`.

*Example:*

```kotlin
@SchemaTitle("My Example Class")
@SchemaDescription("Some class as an example.")
@SchemaDeprecated(true)
@Deprecated("mark class as deprecated")
class MyExampleClass(
   @SchemaDescription("Some test value.")
   @SchemaDeprecated(true)
   @Deprecated("mark property as deprecated")
   @SchemaExample("Hello World")
   @SchemaDefault("")
   val value: String
)

typeOf<MyExampleClass>()
   .processReflection()
   .generateJsonSchema()
   .handleTitleAnnotation()
   .handleDescriptionAnnotation()
   .handleExampleAnnotation()
   .handleDefaultAnnotation()
   .handleDeprecatedAnnotation()
   .compileInlining()
```

**Automatic Title**

After generating json- or swagger-schemas (and before compiling them into the final result), a title can be automatically determined for each type and added to the generated schemas using the `withAutoTitle()` step. Either the qualified name or simple name of the type will be used, determined by the specified type (`TitleType#FULL` or `TitleType#SIMPLE`).

*Examples:*

```kotlin
// reflection & json-schema
typeOf<MyExampleClass>()
   .processReflection()
   .generateJsonSchema()
   .withAutoTitle(TitleType.SIMPLE)
   .compileInlining()
```
```kotlin
// kotlinx-serialization & swagger
typeOf<MyExampleClass>()
   .processKotlinxSerialization()
   .generateSwaggerSchema()
   .withAutoTitle(TitleType.SIMPLE)
   .compileInlining()
```



## Use 'toString' or 'name' for enum constants?

When processing types using reflection, the available constants of enums can either be extracted as their enum-names or as the result of the `toString`-method. The behavior can be configured at the `processReflection`-step:

```kotlin
typeOf<MyExampleType>()
   .processReflection {
      enumConstType = EnumConstType.NAME // or EnumConstType.TO_STRING
   }
// ...
```



## Overwrite specific types with custom data?

See [Custom Type Processing](Custom-Type-Processing)



## Give schemas a different name instead of using the name of the type?

By default, the qualified or simple name of a type will be used when referencing it in schemas. This name(s) can be changed using the `@SchemaName`-annotation together with the `renameTypes()`-step.

*Example:*

```kotlin
@SchemaName("Example")
class MyExampleClass(
    val value: String
)

typeOf<MyExampleClass>()
   .processReflection()
   .renameTypes()
   .generateJsonSchema()
   .compileReferencingRoot()

// generated root schema referencing "MyExampleClass":
{
   "$ref": "#/definitions/Example"
}
Example: {
   "type": "object",
   "required": [
      "value"
   ],
   "properties": {
      "value": {
         "type": "string"
      }
   }
}
```

## Configure class property filter to include or exclude e.g. getter-functions, private or static fields?

Which properties will be included in the extracted data can be configured at the `processReflection()`-step:

```kotlin
typeOf<MyExampleClass>()
   .processReflection {

   	  // whether to include getters as members. Getters are functions that take no parameter, return a value and begin with "get" or "is".
      includeGetters = true

      // whether to include weak getters as members. Weak getters are functions that take no parameter, return a value but do not begin with "get" or "is".
      includeWeakGetters = false

      // whether to include functions as members.
      includeFunctions = false

      // whether to include static members
      includeStatic = false

      // whether to hidden (i.e. private or protected) members.
      includeHidden = false
   }
```

## Detect and handle sub-types?

*Sealed Classes and Interfaces*

...

*Using schema-kenerator-core @SubType-annotation*

...

*Using jackson @JsonSubTypes-annotation*

...
