- [How to add additional information like title and description to schemas?](https://github.com/SMILEY4/schema-kenerator/wiki/How-To#how-to-add-additional-information-like-title-and-description-to-schemas)
- [How to use 'toString' or 'name' for enum constants?](https://github.com/SMILEY4/schema-kenerator/wiki/How-To#how-to-use-tostring-or-name-for-enum-constants)
- [How to overwrite specific types with custom data?](https://github.com/SMILEY4/schema-kenerator/wiki/How-To#how-to-overwrite-specific-types-with-custom-data)
- [How to give schemas a different name instead of using the name of the type?](https://github.com/SMILEY4/schema-kenerator/wiki/How-To#how-to-give-schemas-a-different-name-instead-of-using-the-name-of-the-type)
- [How to configure class property filters to include or exclude e.g. getter-functions, private or static fields?](https://github.com/SMILEY4/schema-kenerator/wiki/How-To#how-to-configure-class-property-filters-to-include-or-exclude-eg-getter-functions-private-or-static-fields)
- [How to detect and handle subtypes and supertypes?](https://github.com/SMILEY4/schema-kenerator/wiki/How-To#how-to-detect-and-handle-subtypes-and-supertypes)


***


## How to add additional information like title and description to schemas?

**Using schema-kenerator-core Annotations**

Classes and properties can be annotated using annotations from the schema-kenerator-core package. These include for example `@Title`, `@Description`, `@Example`, `@Default` or `@Deprecated`. The kotlin annotation `@Deprecated` is also recognized.

After generating json- or swagger-schemas (and before compiling them into the final result), information from the detected annotations can be added to the generated schema using the corresponding steps: `handleCoreAnnotations()`, `handleSwaggerAnnotations()`, `handleJsonSchemaAnnotations()`.

*Example:*

```kotlin
@Title("My Example Class")
@Description("Some class as an example.")
@Deprecated(true)
@Deprecated("mark class as deprecated")
class MyExampleClass(
   @Description("Some test value.")
   @Deprecated(true)
   @Deprecated("mark property as deprecated")
   @Example("Hello World")
   @Default("")
   val value: String
)

typeOf<MyExampleClass>()
   .processReflection()
   .generateJsonSchema()
   .handleCoreAnnotations()
   .compileInlining()
```

**How to automatically add a title to schemas?**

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


***


## How to use 'toString' or 'name' for enum constants?

When processing types using reflection, the available constants of enums can either be extracted as their enum-names or as the result of the `toString`-method. The behavior can be configured at the `processReflection`-step:

```kotlin
typeOf<MyExampleType>()
   .processReflection {
      enumConstType = EnumConstType.NAME // or EnumConstType.TO_STRING
   }
// ...
```


***


## How to overwrite specific types with custom data?

See [Custom Type Processing](Custom-Type-Processing)


***


## How to give schemas a different name instead of using the name of the type?

By default, the qualified or simple name of a type will be used when referencing it in schemas. This name(s) can be changed using the `@Name`-annotation together with the `handleNameAnnotation()`-step.

*Example:*

```kotlin
@Name("Example")
class MyExampleClass(
    val value: String
)

typeOf<MyExampleClass>()
   .processReflection()
   .handleNameAnnotation()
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


***


## How to configure class property filters to include or exclude e.g. getter-functions, private or static fields?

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


***


## How to detect and handle subtypes and supertypes?

Supertypes are always detected automatically and included when processing a type. To find and include all subtypes of a type, several options are possible:

**Sealed Classes and Interfaces**

Subtypes of sealed classes and sealed interfaces are detected automatically - regardles if reflection or kotlinx-serialization is used.

```kotlin
sealed class BaseType
class SubTypeA : BaseType()
class SubTypeB : BaseType()

typeOf<BaseType>()
   .processReflection()
   .generateJsonSchema()
   .withAutoTitle(TitleType.SIMPLE)
   .compileInlining()
```
```json
{
   "anyOf": [
      {
         "type": "object",
         "required": [],
         "properties": {},
         "title": "SubTypeA"
      },
      {
         "type": "object",
         "required": [],
         "properties": {},
         "title": "SubTypeB"
      }
   ],
   "title": "BaseType"
}
```


**Using schema-kenerator-core @SubType-annotation**

Subtypes of a class can be explicitly specified using the @SubType-annotation. To properly include them in the final schema, two additional steps are required:

- `collectSubTypes`: (recursivly) finds all subtypes using the annotation and adds them to the types to process.

- `connectSubTypes`: when processing each type individually, the connection from the `BaseType` to its subtypes does not yet exist. It has to be added with this step. It automatically finds missing supertype-subtype relations and adds them to the data.

```kotlin
@SubType(SubTypeA::class)
@SubType(SubTypeB::class)
open class BaseType
class SubTypeA : BaseType()
class SubTypeB : BaseType()

typeOf<BaseType>()
   .collectSubTypes()
   .processReflection()
   .connectSubTypes()
   .generateJsonSchema()
   .withAutoTitle(TitleType.SIMPLE)
   .compileInlining()
```
```json
{
   "anyOf": [
      {
         "type": "object",
         "required": [],
         "properties": {},
         "title": "SubTypeA"
      },
      {
         "type": "object",
         "required": [],
         "properties": {},
         "title": "SubTypeB"
      }
   ],
   "title": "BaseType"
}
```


**Using jackson @JsonSubTypes-annotation**

Subtypes of a class can be explicitly specified using the Jackson @JsonSubTypes-annotation. To properly include them in the final schema, two additional steps are required.

- `collectJacksonSubTypes`: (recursivly) finds all subtypes using the annotation and adds them to the types to process. Types have to be processed to extract information about all annotations, so an additional type-processing step has to be passed to the collect-step.

- `connectSubTypes`: when processing each type individually, the connection from the `BaseType` to its subtypes does not yet exist. It has to be added with this step. It automatically finds missing supertype-subtype relations and adds them to the data.

```kotlin
@JsonSubTypes(
    JsonSubTypes.Type(SubTypeA::class),
    JsonSubTypes.Type(SubTypeB::class),
)
open class BaseType
class SubTypeA : BaseType()
class SubTypeB : BaseType()

typeOf<BaseType>()
   .collectJacksonSubTypes({ it.processReflection()})
   .processReflection()
   .connectSubTypes()
   .generateJsonSchema()
   .withAutoTitle(TitleType.SIMPLE)
   .compileInlining()
```
```json
{
   "anyOf": [
      {
         "type": "object",
         "required": [],
         "properties": {},
         "title": "SubTypeA"
      },
      {
         "type": "object",
         "required": [],
         "properties": {},
         "title": "SubTypeB"
      }
   ],
   "title": "BaseType"
}
```