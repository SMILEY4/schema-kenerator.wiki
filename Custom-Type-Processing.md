Type processing is the step of extracing information from kotlin types and turining it into structured data. This is usually done with either the `processReflection` or `processKotlinxSerialization`-step. These recursivly process the types and all referenced types. If any type needs special handling, the behavior can be overwritten with custom logic for specific types. 

## Example

Generating json-schema for the following class:

```kotlin
class ClassWithLocalDateTime(
    val dateTime: LocalDateTime
)
```

Using the reflection processing step without any addition config ...

```kotlin
val schema = typeOf<ClassWithLocalDateTime>()
    .processReflection()
    .generateJsonSchema()
    .compileInlining()
    .json.prettyPrint()
```

... results in the following json-schema:

```json
{
   "type": "object",
   "required": [
      "dateTime"
   ],
   "properties": {
      "dateTime": {
         "type": "object",
         "required": [],
         "properties": {}
      }
   }
}
```

For this example use-case, the schema for the LocalDateTime-class should be of type primitive integer instead of an object - perhaps because it is serialized and deserialized as a unix-timestamp. This can be solved by registering a custom processor for this class providing the desired type data.

```kotlin
val schema = typeOf<ClassWithLocalDateTime>()
    .processReflection {
        // register a custom processor for 'LocalDateTime' returning the type data for a primitive "Long"
        customProcessor<LocalDateTime> {
            PrimitiveTypeData(
                id = TypeId.build(Long::class.qualifiedName!!),
                simpleName = Long::class.simpleName!!,
                qualifiedName = Long::class.qualifiedName!!,
            )
        }
    }
    .generateJsonSchema()
    .compileInlining()
    .json.prettyPrint()
```

This now results in the desired json-schema:

```json
{
   "type": "object",
   "required": [
      "dateTime"
   ],
   "properties": {
      "dateTime": {
         "type": "integer",
         "minimum": -9223372036854775808,
         "maximum": 9223372036854775807
      }
   }
}
```

The same exists for the kotlinx-serialization processing step:

```kotlin
val schema = typeOf<ClassWithLocalDateTime>()
    .processKotlinxSerialization {
        // register a custom processor for 'LocalDateTime' returning the type data for a primitive "Long"
        customProcessor<LocalDateTime> {
            PrimitiveTypeData(
                id = TypeId.build(Long::class.qualifiedName!!),
                simpleName = Long::class.simpleName!!,
                qualifiedName = Long::class.qualifiedName!!,
            )
        }
    }
    .generateJsonSchema()
    .compileInlining()
    .json.prettyPrint()
```