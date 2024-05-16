The generation of a schema from a kotlin type is done with a sequence of steps. Each step transforms or adds to the data from the preview step. Custom steps to modify the underlying data during the schema generation or to add additional functionality can simply be slottet in via simple extension functions.

The comple process can be split into two phases

**Type Data Exctraction**

Extract metadata from type and provide result as a generic and simple to work with structure. Resulting data can be modified or added to with additional steps, e.g. add missing supertype-connections or adding additional sub-types from annotations.

**Schema Generation**

Takes the result from the type data extractions and converts it into any schema. This can be done in multiple steps to allow for easier modification of the schema during generation, like for example adding title or descriptions.