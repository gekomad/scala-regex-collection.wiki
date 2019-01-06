| Type name  |   example        |  
|----------|:-------------|  
| Cron       ||
|  |5 4 * * *| 

```
import com.github.gekomad.regexcollection.Cron
assert(isValid[Cron]("5 4 * * *") == true)
```