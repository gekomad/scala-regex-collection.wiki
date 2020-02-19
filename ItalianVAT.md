| Type name  |   example        |  
|----------|:-------------|  
| ItalianVAT       |13297040362| 

```scala
import com.github.gekomad.regexcollection.Validate.validate
import com.github.gekomad.regexcollection.ItalianVAT

assert(validate[ItalianVAT]("13297040362") == Some("13297040362"))
```