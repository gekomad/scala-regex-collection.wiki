| Type name  |   example        |  
|----------|:-------------|  
| IP6       |2001:db8:0:0:0:0:2:1|

```
import com.github.gekomad.regexcollection.UUID
assert(isValid[UUID]("2001:db8:0:0:0:0:2:1") == true)
assert(isValid[UUID]("2001:db8:a0b:12f0::1") == true)
assert(isValid[UUID]("10.164.108.1") == false)
```