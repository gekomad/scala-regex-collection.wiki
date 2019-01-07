| Type name  |   example        |  
|----------|:-------------|  
| ItalianPiva       |13297040362| 

```
import com.github.gekomad.regexcollection.Validate.valida
import com.github.gekomad.regexcollection.ItalianPiva
assert(validate[ItalianPiva]("13297040362") == Some("13297040362"))
```