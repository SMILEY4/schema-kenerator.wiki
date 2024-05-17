Add the required dependencies:

```kotlin
dependencies {
    implementation("io.github.smiley4:schema-kenerator-core:<VERSION>")
    implementation("io.github.smiley4:schema-kenerator-reflection:<VERSION>")
    implementation("io.github.smiley4:schema-kenerator-jsonschema:<VERSION>")
}
```

The example class to turn into a json-schema:

```kotlin
class MyExampleClass(
    val someText: String,
    val someNullableInt: Int?,
    val someBoolList: List<Boolean>,
)
```

The steps to automatically generate the schema from the given class.

```kotlin
val jsonSchema = typeOf<MyExampleClass>()
    // extract information from the input type(s) using reflection
    .processReflection()
    // generate a json-schema for each input type data
    .generateJsonSchema()
    // append the simple name of the types as title
    .withAutoTitle(TitleType.SIMPLE)
    // merge the json schema into a single schema
    .compileInlining()
    // convert the resulting json-object into a formatted string
    .json.prettyPrint()
```

Output:

```json
{
   "type": "object",
   "title": "MyExampleClass",
   "required": [ "someBoolList", "someText" ],
   "properties": {
     "someBoolList": {
       "type": "array",
       "title": "List<Boolean>",
       "items": {
         "type": "boolean",
         "title": "Boolean"
       }
     },
     "someNullableInt": {
       "type": "integer",
       "title": "Int",
       "minimum": -2147483648,
       "maximum": 2147483647
     },
     "someText": {
       "type": "string",
       "title": "String"
     }
   }
}
```


A full pipeline containing all possible steps could look like this (though probably makes little sense):

```kotlin
val jsonSchema = typeOf<MyExampleClass>()

    // Finds additional subtypes from (core) "SubType"-annotations.
    .collectSubTypes(maxRecursionDepth = 10)

    // Finds additional subtypes from jackson "JsonSubTypes"-annotation.
    .collectJacksonSubTypes(maxRecursionDepth = 10)

    // extract information from the input type(s) using reflection
    .processReflection {
      includeGetters = false
      includeWeakGetters = false
      includeFunctins = false
      includeHidden = false
      includeStatic = false
      primitiveTyps = ReflectionTypeProcessingStep.DEFAULT_PRIMITIVE_TYPES
      customProcessor<CustomType> {
        //...
      }
    }

    // Adds missing subtype-supertype relations between the given types
    .connectSubTypes()

    // generate a json-schema for each input type data
    .generateJsonSchema()

    // append the simple name of the types as title
    .withAutoTitle(TitleType.SIMPLE)

    // Adds a title specified by the "SchemaTitle"-annotation
    .handleTitleAnnotation()

    // Modifies type of json-objects with the "JsonTypeHint"-annotation.
    .handleJsonTypeHintAnnotation()

    // Adds default values from "SchemaDefault"-annotation
    .handleDefaultAnnotation()

    // Adds example-values from "SchemaExample"-annotations.
    .handleExampleAnnotation()

    // Sets deprecated-flag from "SchemaDeprecated" or kotlin's "Deprecated"-annotation.
    .handleDeprecatedAnnotation()

    // Adds a description from the "SchemaDescription"-annotation.
    .handleDescriptionAnnotation()

    // merge the json schema into a single schema
    .compileInlining()

    // convert the resulting json-object into a formatted string
    .json.prettyPrint()
```