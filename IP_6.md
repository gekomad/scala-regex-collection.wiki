| Type name  |   example        |  
|----------|:-------------|  
| IP_6       ||
| IP_6       |2001:db8:0:0:0:0:2:1|
|        |2001:db8:a0b:12f0::1|
```
import com.github.gekomad.regexcollection.IP_6
assert(validate[IP_6]("2001:db8:0:0:0:0:2:1") == true)
assert(validate[IP_6]("2001:db8:a0b:12f0::1") == true)
```