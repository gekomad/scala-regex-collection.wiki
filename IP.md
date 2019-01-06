| Type name |   example        |  
|----------|:-------------|  
| IP       |10.164.108.1|

```
import com.github.gekomad.regexcollection.IP
assert(isValid[IP]("1011.164.108.1") == false)
assert(isValid[IP]("10.164.108.1") == true)
```