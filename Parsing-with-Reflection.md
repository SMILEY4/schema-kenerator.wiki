```kotlin
dependencies {
    implementation "io.github.smiley4:schema-kenerator-reflection:<VERSION>"
}
```



# Basic Usage

## Parsing

```Kotlin
val parser = ReflectionTypeParser()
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
val parser = ReflectionTypeParser(context = context, config = /*clearContext=false*/)
// parse multiple types
parser.parse<Int>();
parser.parse<String>();
// context now contains the combined data for both types - int and string
```

 

# Configuration

```kotlin
val parser = ReflectionTypeParser(config = {
    
    // whether to automatically clear the context before parsing a type
    clearContext = true
    
    // whether to inline types into one single data-object or keep them separated in the context for later reference
    // Note: "inline = true" may cause infinite loops for some types when using reflection for parsing 
    inline = false
    
    // a custom parser for all types. Return null to use the default parsing behaviour
    customParser = object : CustomReflectionTypeParser {
        override fun parse(typeId: TypeId, type: KClass<*>): BaseTypeData? {
            return if (type == LocalDateTime::class) {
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
    
    // register a property filter. Here: to exclude properties (fields,methods) that contain the sub-string "secret"
    registerPropertyFilter(object : ReflectionPropertyFilter() {
        override fun filterProperty(property: KCallable<*>): PropertyFilterResult {
            return PropertyFilterResult.DO_NOT_CARE
        }
        override fun filterProperty(property: PropertyData): PropertyFilterResult {
            return if (property.name.contains("secret")) {
                PropertyFilterResult.REMOVE
            } else {
                PropertyFilterResult.DO_NOT_CARE
            }
        }
    })
    
    // whether to include getters, i.e. methods that return a value and begin with "get" or "is"
    includeGetters = true
    
    // whether to include "weak" getters, i.e. methods that only return a value but do not begin with "get" or "is"
    includeWeakGetters = false
    
    // whether to include hidden (i.e. private) fields and methods
    includeHidden = false
    
    // the set of types that are considered "primitive types".
    primitiveTypes = mutableSetOf(Int::class, Boolean::class, String::class, Any::class /*...*/)
    
    // the set of types that are not included in the parsed supertypes of any given type
    ignoreSupertypes = mutableSetOf(Any::class, Enum::class, Cloneable::class, Serializable::class /*...*/)
    
    // provide custom logic for deciding whether a type is e.g. a primitive, an object, a map, a collection or an enum
    typeDecider = object : TypeDecider {
        override fun determineType(config: ReflectionTypeParserConfig, clazz: KClass<*>, id: TypeId): ClassType {
            return if (clazz == LocalDateTime::class) {
                ClassType.PRIMITIVE
            } else {
                TypeDeciderImpl().determineType(config, clazz, id)
            }
        }
    }
    
})
```

