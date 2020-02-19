| Type name  |   example        |  
|----------|:-------------|  
| LocalDate       |2000-12-31| 

```scala
import com.github.gekomad.regexcollection.Validate.validate
import java.time.LocalDate

assert(validate[LocalDate]("2000-12-31") == Some("2000-12-31"))
```