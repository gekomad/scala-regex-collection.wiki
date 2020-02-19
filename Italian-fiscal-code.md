| Type name  |   example        |  
|----------|:-------------|  
| ItalianFiscalCode       |BDAPPP14A01A001R|

```scala
import com.github.gekomad.regexcollection.Validate.validate
import com.github.gekomad.regexcollection.ItalianFiscalCode
assert(validate[ItalianFiscalCode]("BDAPPP14A01A001R") == Some("BDAPPP14A01A001R"))
```