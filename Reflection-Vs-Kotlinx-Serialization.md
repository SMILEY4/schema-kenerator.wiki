|                  | Reflection                                 | Kotlinx-Serialization                            |
| ---------------- | ------------------------------------------ | ------------------------------------------------ |
| inline enabled   | ✅⚠ may cause infinite loops for some types | ✅ default                                        |
| inline disabled  | ✅ default                                  | ✅⚠ may result in lost information for some types |
| annotations      | ✅                                          | ❌                                                |
| custom parsers   | ✅                                          | ✅                                                |
| property filters | ✅                                          | ❌ todo                                           |
| configuration    | allows/requires more configuration         | less configuration                               |
| multiplatform    | ❌                                          | ✅                                                |