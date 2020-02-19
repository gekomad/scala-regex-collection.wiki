| Type name  |   example        |  
|----------|:-------------|  
| OffsetTime       |10:15:30+01:00| 

```scala
import com.github.gekomad.regexcollection.Validate.validate
import java.time.OffsetTime
assert(validate[OffsetTime]("10:15:30+01:00") == Some("10:15:30+01:00"))
```