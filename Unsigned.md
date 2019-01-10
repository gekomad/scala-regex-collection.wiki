| Type name  |   example        |  
|----------|:-------------|  
| Unsigned       |133| 

```
import com.github.gekomad.regexcollection.Unsigned
import com.github.gekomad.regexcollection.Validate.validate

assert(validate[Unsigned]("99.99") == None)
assert(validate[Unsigned]("0") == Some("0"))
assert(validate[Unsigned]("99") == Some("99"))
assert(validate[Unsigned]("4294967295") == Some("4294967295"))
assert(validate[Unsigned]("4294967296") == None)
assert(validate[Unsigned](".99") == None)
assert(validate[Unsigned]("-1") == None)
```


