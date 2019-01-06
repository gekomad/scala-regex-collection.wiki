| Type name  |   example        |  
|----------|:-------------|  
| OffsetTime       |10:15:30+01:00| 

```
import com.github.gekomad.regexcollection.OffsetTime
assert(validate[OffsetTime]("10:15:30+01:00") == Some("10:15:30+01:00"))
```