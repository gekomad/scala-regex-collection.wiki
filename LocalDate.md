| Type name  |   example        |  
|----------|:-------------|  
| LocalDate       |2000-12-31| 

```
import java.time.LocalDate
assert(validate[LocalDate]("2000-12-31") == Some("2000-12-31"))
```