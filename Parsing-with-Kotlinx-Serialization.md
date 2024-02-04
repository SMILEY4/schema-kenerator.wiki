```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-serialization:<VERSION>"
}
```



# Basic Usage

## Parsing

```Kotlin
val parser = KotlinxSerializationTypeParser()
val result = parser.parse<MyClass>()
```

The result is a `TypeRef` and is either an `InlineTypeRef` with the complete type information contained directly or a `ContextTypeRef` pointing to an entry in the `parser.context`.

The "real" information about the parsed type can be retrieved in different ways.

```kotlin
val typeData = result.resolve(parser.context)

if(result is InlineTypeRef) {
    val typeData = result.type
}

if(result is ContextTypeRef) {
    val typeData = parser.context.getData(result.id)
}
```

## Context

When not using `inline`-parsing, the context contains the parsed data of all involved types.  The context is cleared before parsing a new type. To reuse a context for multiple types, the automatic clearing can be disabled (see configuration) and in addition, an own context instance can be provided if required.

```kotlin
val context = TypeParserContext()
val parser = KotlinxSerializationTypeParser(context = context, config = /*clearContext=false*/)
// parse multiple types
parser.parse<Int>();
parser.parse<String>();
// context now contains the combined data for both types - int and string
```

 

# Configuration

```kotlin
val parser = KotlinxSerializationTypeParser(config = {
    
    // whether to automatically clear the context before parsing a type
    clearContext = true
    
    // whether to inline types into one single data-object or keep them separated in the context for later reference
    // Note: "inline = false" may cause some lost information for some types (especially when using generics) 
    inline = true
    
    // a custom parser for all types. Return null to use the default parsing behaviour
    customParser = object : CustomKotlinxSerializationTypeParser {
        override fun parse(typeId: TypeId, type: SerialDescriptor): BaseTypeData? {
            return if (type.serialName == LocalDateTime::class.qualifiedName) {
                PrimitiveTypeData(
                    id = typeId,
                    simpleName = LocalDateTime::class.simpleName!!,
                    qualifiedName = LocalDateTime::class.qualifiedName!!,
                    typeParameters = emptyMap()
                )
            } else {
                null
            }
        }
    }
    
    // register a custom parser only for a specific type.
    registerParser(LocalDateTime::class) { id, type ->
        PrimitiveTypeData(
            id = id,
            simpleName = LocalDateTime::class.simpleName!!,
            qualifiedName = LocalDateTime::class.qualifiedName!!,
            typeParameters = emptyMap()
        )
    }
    
})
```

