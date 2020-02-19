| Type name  |   example        |  
|----------|:-------------|  
| Cron       |5 4 * * *| 

```scala
import com.github.gekomad.regexcollection.Validate.validate
import com.github.gekomad.regexcollection.Cron
assert(validate[Cron]("5 4 * * *") == Some("5 4 * * *"))
```