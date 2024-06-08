The schema-kenerator project is split into multiple libraries. Modules usually provide steps with additional functionality.


***


### Core

Contains the core data models as well as some common steps and annotations. 

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-core:<VERSION>"
}
```

More information and included steps can be found [here](https://github.com/SMILEY4/schema-kenerator/blob/release/schema-kenerator-core/README.md).


***


### Reflection

This project provides steps and annotations to extract and modify information from kotlin types using reflection.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-reflection:<VERSION>"
}
```

More information and included steps can be found [here](https://github.com/SMILEY4/schema-kenerator/blob/release/schema-kenerator-reflection/README.md).


***


### Kotlinx-Serialization

This project provides steps to extract and modify information from kotlin types using kotlinx-serialization.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-serialization:<VERSION>"
}
```

More information and included steps can be found [here](https://github.com/SMILEY4/schema-kenerator/blob/release/schema-kenerator-serialization/README.md).


***


### Jackson

This project provides common steps to support [Jackson](https://github.com/FasterXML/jackson-annotations)-annotations.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-jackson:<VERSION>"
}
```

More information and included steps can be found [here](https://github.com/SMILEY4/schema-kenerator/blob/release/schema-kenerator-jackson/README.md).


***


### Jackson JSON-Schema


This project provides steps to support [Jackson](https://github.com/FasterXML/jackson-annotations)-annotations specific to JSON-schema generation.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-jackson-jsonschema:<VERSION>"
}
```

More information and included steps can be found [here](https://github.com/SMILEY4/schema-kenerator/blob/release/schema-kenerator-jackson-jsonschema/README.md).


***


### Jackson Swagger


This project provides steps to support [Jackson](https://github.com/FasterXML/jackson-annotations)-annotations specific to [Swagger](https://github.com/swagger-api/swagger-parser)-schema generation.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-jackson-swagger:<VERSION>"
}
```

More information and included steps can be found [here](https://github.com/SMILEY4/schema-kenerator/blob/release/schema-kenerator-jackson-swagger/README.md).


***


### JsonSchema

This project provides steps and annotations to create JSON-Schema from type data and to customize the generated schema.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-jsonschema:<VERSION>"
}
```

More information and included steps can be found [here](https://github.com/SMILEY4/schema-kenerator/blob/release/schema-kenerator-jsonschema/README.md)


***


### Swagger

This project provides steps and annotations to create [Swagger](https://github.com/swagger-api/swagger-parser)-Schema from type data and to customize the generated schema.

```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-swagger:<VERSION>"
}
```

More information and included steps can be found [here](https://github.com/SMILEY4/schema-kenerator/blob/release/schema-kenerator-swagger/README.md).