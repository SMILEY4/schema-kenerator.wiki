Add the required dependencies:

```kotlin
dependencies {
    implementation("io.github.smiley4:schema-kenerator-core:<VERSION>")
    implementation("io.github.smiley4:schema-kenerator-serialization:<VERSION>")
    implementation("io.github.smiley4:schema-kenerator-swagger:<VERSION>")
}
```

The example class to turn into a [swagger](https://github.com/swagger-api/swagger-parser)-schema:

```kotlin
@Serializable
class MyExampleClass(
    val someText: String,
    val someNullableInt: Int?,
    val someBoolList: List<Boolean>,
)
```

The steps to automatically generate the schema from the given class.

```kotlin
val swaggerSchema: Schema<*> = typeOf<MyExampleClass>()
    // extract information from the input type(s) using the kotlinx-serializer
    .processKotlinxSerialization()
    // generate a json-schema for each input type data
    .generateSwaggerSchema()
    // append the simple name of the types as title
    .withAutoTitle(TitleType.SIMPLE)
    // merge the json schema into a single schema
    .compileInlining()
    // get the swagger Schema-object
    .swagger
```

```json
{
  "title" : "MyExampleClass",
  "required" : [ "someBoolList", "someText" ],
  "type" : "object",
  "properties" : {
    "someText" : {
      "title" : "String",
      "type" : "string",
      "exampleSetFlag" : false
    },
    "someNullableInt" : {
      "title" : "Int",
      "type" : "integer",
      "format" : "int32",
      "exampleSetFlag" : false
    },
    "someBoolList" : {
      "title" : "ArrayList<Boolean>",
      "type" : "array",
      "exampleSetFlag" : false,
      "items" : {
        "title" : "Boolean",
        "type" : "boolean",
        "exampleSetFlag" : false
      }
    }
  },
  "exampleSetFlag" : false
}
```

A full pipeline containing all possible steps could look like this (though probably makes little sense, e.g. annotations are not picked up by kotlinx-serialization):

```kotlin
val swaggerSchema: Schema<*> = typeOf<MyExampleClass>()

    // extract information from the input type(s) using reflection
    .processKotlinxSerialization {
       customProcessor<CustomType> {
          //...
       }
    }

    // Adds missing subtype-supertype relations between the given types
    .connectSubTypes()

    // generate a swagger-schema for each input type data
    .generateSwaggerSchema()

    // append the simple name of the types as title
    .withAutoTitle(TitleType.SIMPLE)

    // Adds a title specified by the "Title"-annotation
    .handleTitleAnnotation()

    // Modifies type of swagger-objects with the 
    .handleSwaggerTypeHintAnnotation()

    // Adds default values from "Default"-annotation
    .handleDefaultAnnotation()

    // Adds example-values from "Example"-annotations.
    .handleExampleAnnotation()

    // Sets deprecated-flag from "Deprecated" or kotlin's "Deprecated"-annotation.
    .handleDeprecatedAnnotation()

    // Adds a description from the "Description"-annotation.
    .handleDescriptionAnnotation()

    // merge the swagger-schemas into a single schema
    .compileInlining()

    // get the swagger Schema-object
    .swagger
```