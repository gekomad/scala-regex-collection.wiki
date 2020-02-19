| Type name  |   example        |  
|----------|:-------------|  
| LocalTime      |11:21:19| 

```scala
import com.github.gekomad.regexcollection.Validate.validate
import java.time.LocalTime
assert(validate[LocalTime]("11:21:19") == Some("11:21:19") )
```