The schema-kenerator project is split into multiple libraries. Modules usually provide steps with additional functionality.


### Core

Contains the core data models and common steps.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-core:<VERSION>"
}
```

- `connectSubTypes`: Adds missing subtype-supertype relations between the given types. Types not already present in the input are not included.

- `renameTypes`: Changes the "qualifiedName" and "simpleName" of type data to the name specified by "SchemaName"-annotations. This name will then be used as the new name of the type when referencing it.


### Reflection

Contains steps to process types and extract information from them that can then be used to generate schemas.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-reflection:<VERSION>"
}
```

- `collectSubTypes`: Finds additional subtypes from (core) "SubType"-annotations.

    - *maxRecursionDepth* - how many nested types deep to look for "SubType"-annotations.

- `processReflection`: Processes the given type and extracts information about it using reflection.

    - *includeGetters* - whether to include getters as members. Getters are functions that take no parameter, return a value and begin with "get" or "is".

    - *includeWeakGetters* - whether to include weak getters as members. Weak getters are functions that take no parameter, return a value but do not begin with "get" or "is".

    - *includeFunctions* - whether to include functions as members

    - *includeHidden* - whether to hidden (i.e. private or protected) members

    - *includeStatic* - whether to include static members

    - *primitiveTypes* - the list of types that are considered "primitive", e.g. "Int", "String" or "Boolean"

    - *customProcessor(s)* - register custom behaviour for specific types


### Kotlinx-Serialization

Contains steps to process types and extract information from them that can then be used to generate schemas.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-serialization:<VERSION>"
}
```

- `processKotlinxSerialization`: Processes the given type and extracts information about it using kotlinx-serialization.

    - *customProcessor(s)* - register custom behaviour for specific types




### Jackson

Contains steps adding support for [jackson](https://github.com/FasterXML/jackson) annotations.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-jackson:<VERSION>"
}
```

- `collectJacksonSubTypes`: Finds additional subtypes from jackson "JsonSubTypes"-annotation.
   
    - *typeProcessing* - turn a given type into type data containing its annotation. Usually the `processReflection`-step again

    - *maxRecursionDepth* - how many nested types deep to look for "SubType"-annotations.



### JsonSchema

Generates json-schema from type data.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-jsonschema:<VERSION>"
}
```

- `generateJsonSchema`: Generates json-schemas from the given type data. All types in the schema are provisionally referenced by the full type-id. Results need to be "compiled" to get the final json-schema. 

- `compileInlining`: Resolves references in prepared json-schemas and inlines them

- `compileReferencing`: Resolves references in prepared json-schemas and properly references them

    - *use the "FULL*/qualified or "SIMPLE" name of the type when referencing types in the schema

- `compileReferencingRoot`: Resolves references in prepared json-schema and properly references them - including the root schema

    - *use the "FULL*/qualified or "SIMPLE" name of the type when referencing types in the schema

- `withAutoTitle`: Adds an automatically determined title to schemas.

    - *type* - Whether to use the "FULL"/qualified or "SIMPLE" name of the type 

- `handleTitleAnnotation`: Adds a title specified by the "SchemaTitle"-annotation

- `handleJsonTypeHintAnnotation`: Modifies type of json-objects with the "JsonTypeHint"-annotation.

- `handleDefaultAnnotation`: Adds default values from "SchemaDefault"-annotation

- `handleExampleAnnotation`: Adds example-values from "SchemaExample"-annotations.

- `handleDeprecatedAnnotation`: Sets deprecated-flag from "SchemaDeprecated" or kotlin's "Deprecated"-annotation.

- `handleDescriptionAnnotation`: Adds a description from the "SchemaDescription"-annotation.



### Swagger

Generates json-schema from type data.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-swagger:<VERSION>"
}
```

- `generateSwaggerSchema`: Generates swagger-schemas from the given type data. All types in the schema are provisionally referenced by the full type-id. Results need to be "compiled" to get the final json-schema.

- `compileInlining`: Resolves references in prepared swagger-schemas and inlines them

- `compileReferencing`: Resolves references in prepared swagger-schemas and properly references them

    - *use the "FULL*/qualified or "SIMPLE" name of the type when referencing types in the schema

- `compileReferencingRoot`: Resolves references in prepared swagger-schema and properly references them - including the root schema

    - *use the "FULL*/qualified or "SIMPLE" name of the type when referencing types in the schema

- `withAutoTitle`: Adds an automatically determined title to schemas.

    - *type* - Whether to use the "FULL"/qualified or "SIMPLE" name of the type 

- `handleTitleAnnotation`: Adds a title specified by the "SchemaTitle"-annotation

- `handleSwaggerTypeHintAnnotation`: Modifies type of swagger-objects with the "SwaggerTypeHint"-annotation.

- `handleDefaultAnnotation`: Adds default values from "SchemaDefault"-annotation

- `handleExampleAnnotation`: Adds example-values from "SchemaExample"-annotations.

- `handleDeprecatedAnnotation`: Sets deprecated-flag from "SchemaDeprecated" or kotlin's "Deprecated"-annotation.

- `handleDescriptionAnnotation`: Adds a description from the "SchemaDescription"-annotation.
