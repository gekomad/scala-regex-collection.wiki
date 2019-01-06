| Type name   |   example        |  
|----------|:-------------|  
| UUID       |14b7d3de-0fba-4646-8b73-eea58e0ff|

```
import com.github.gekomad.regexcollection.UUID
assert(isValid[UUID]("f450f8C0-dc59-4e06-8797-b94ce235d5e5") == true)
assert(isValid[UUID]("sdsddom") == false)
assert(isValid[UUID]("f450f8C0-dc59-4e06-8797-b94ce235d5e5") == true)
assert(isValid[UUID]("sdsddom") == false)
```