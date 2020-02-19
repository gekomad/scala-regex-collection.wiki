| Type name  |   example        |  
|----------|:-------------|  
| USphoneNumber       ||
|  |555-555-5555|  
|  |1 416 555 9292|  
|  |4035555678|  
|  |(416)555-3456| 

```scala
import com.github.gekomad.regexcollection.Validate.validate
import com.github.gekomad.regexcollection.USphoneNumber

assert(validate[USphoneNumber]("555-555-5555") == Some("555-555-5555"))
```