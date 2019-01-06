| Type name  |   example        |  
|----------|:-------------|  
| USphoneNumber       ||
|  |555-555-5555|  
|  |1 416 555 9292|  
|  |4035555678|  
|  |(416)555-3456| 

```
import com.github.gekomad.regexcollection.USphoneNumber
assert(isValid[USphoneNumber]("555-555-5555") == true)
```