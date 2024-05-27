## 0.3.0

- merge annotations from kotlin property and java field to fix annotations not being able to be detected
- add support for Jackson annotations
   - `@JsonPropertyDescription`
   - `@JsonIgnore`
   - `@JsonIgnoreType`
   - `@JsonIgnoreProperties`
   - `@JsonProperty`
- add support for swagger annotations
   - `@Schema`
   - `@ArraySchema`
- add new step to merge getters with their properties

## 0.2.0

 - added SchemaName annotation to "rename" types (qualified and simple name)
 - added options to choose whether to use the name or the toString-function for enum constants
 - fix type parameters missing for maps and collections
 - fix schema reference paths
 - improved dsl of custom processors


## 0.1.1

- fixed bug with typeId parser
- fixed build config

## 0.1.0

- initial version
