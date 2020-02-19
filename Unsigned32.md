| Type name  |   example        |  
|----------|:-------------|  
| Unsigned32       |133| 

```scala
import com.github.gekomad.regexcollection.Unsigned32
import com.github.gekomad.regexcollection.Validate.validate

assert(validate[Unsigned32]("99.99") == None)
assert(validate[Unsigned32]("0") == Some("0"))
assert(validate[Unsigned32]("99") == Some("99"))
assert(validate[Unsigned32]("4294967295") == Some("4294967295"))
assert(validate[Unsigned32]("4294967296") == None)
assert(validate[Unsigned32](".99") == None)
assert(validate[Unsigned32]("-1") == None)
```


