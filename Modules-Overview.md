# Modules Overvie

The schema-kenerator project is split into multiple libraries.


### Core

Contains the core data models and common steps.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-core:<VERSION>"
}
```

- `connectSubTypes`: Adds missing subtype-supertype relations between the given types. Types not already present in the input are not included.



### Reflection

Contains steps to process types and extract information from them that can then be used to generate schemas.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-reflection:<VERSION>"
}
```

- `collectSubTypes`: Finds additional subtypes from "SubType"-annotations.

- `processReflection`: Processes the given type and extracts information about it using reflection.



### Kotlinx-Serialization

Contains steps to process types and extract information from them that can then be used to generate schemas.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-serialization:<VERSION>"
}
```

- `processKotlinxSerialization`: Processes the given type and extracts information about it using kotlinx-serialization. 




### Jackson

Contains steps adding support for [jackson](https://github.com/FasterXML/jackson) annotations.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-jackson:<VERSION>"
}
```

- `collectJacksonSubTypes`: Finds additional subtypes from jackson "JsonSubTypes"-annotation.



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

- `compileReferencingRoot`: Resolves references in prepared json-schema and properly references them - including the root schema

- `withAutoTitle`: Adds an automatically determined title to schemas.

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

- `compileReferencingRoot`: Resolves references in prepared swagger-schema and properly references them - including the root schema

- `withAutoTitle`: Adds an automatically determined title to schemas.

- `handleTitleAnnotation`: Adds a title specified by the "SchemaTitle"-annotation

- `handleSwaggerTypeHintAnnotation`: Modifies type of swagger-objects with the "SwaggerTypeHint"-annotation.

- `handleDefaultAnnotation`: Adds default values from "SchemaDefault"-annotation

- `handleExampleAnnotation`: Adds example-values from "SchemaExample"-annotations.

- `handleDeprecatedAnnotation`: Sets deprecated-flag from "SchemaDeprecated" or kotlin's "Deprecated"-annotation.

- `handleDescriptionAnnotation`: Adds a description from the "SchemaDescription"-annotation.
