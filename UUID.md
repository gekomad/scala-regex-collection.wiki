| Type name   |   example        |  
|----------|:-------------|  
| UUID       |14b7d3de-0fba-4646-8b73-eea58e0ff|

```scala
import com.github.gekomad.regexcollection.Validate.validat
import com.github.gekomad.regexcollection.UUID

assert(validate[UUID]("f450f8C0-dc59-4e06-8797-b94ce235d5e5") == Some("f450f8C0-dc59-4e06-8797-b94ce235d5e5"))
assert(validate[UUID]("f450f8C0-dc59-4e06-8797-b94ce235d5e5") == Some("f450f8C0-dc59-4e06-8797-b94ce235d5e5"))
```