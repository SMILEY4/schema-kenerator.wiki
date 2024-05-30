Type redirection allows for specific types to be processed and included in schemas instead of the actual types. This can be used to customize or annotate classes from external libraries.


```kotlin
// example class from external library that can  not be directly annotated
class SomeExternalClass(
    val value: String
)
```

```kotlin
// class that uses the class from an external library
class MyExampleClass(
    val data: SomeExternalClass
)
```

```kotlin
// class that is used for processing instead of the "real" class.
// Used to add descriptions to the type and field.
@Name("SomeExternalClass")
@Description("A description of this class")
class SomeExternalClassReplacement(
    @Description("The description of this field")
    val value: String
)
```

```kotlin
val schema = typeOf<MyExampleClass>()
    .processReflection {
        // register the type redirect from "SomeExternalClass" to "SomeExternalClassReplacement"
        redirect<SomeExternalClass, SomeExternalClassReplacement>()
    }
    .generateJsonSchema()
    .handleCoreAnnotations()
    .compileInlining()
    .json.prettyPrint()
```  

```json
{
   "type": "object",
   "required": [
      "data"
   ],
   "properties": {
      "data": {
         "type": "object",
         "required": [
            "value"
         ],
         "properties": {
            "value": {
               "type": "string",
               "description": "The description of this field"
            }
         },
         "description": "A description of this class"
      }
   }
}
```