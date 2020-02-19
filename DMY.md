| Type name  |   example        |  
|----------|:-------------|  
| DMY       |1/12/1902| 

```scala
import com.github.gekomad.regexcollection.DMY
import com.github.gekomad.regexcollection.Validate.validate

assert(validate[DMY]("1/12/1902") == Some("1/12/1902"))
assert(validate[DMY]("12/31/1902") == None)
assert(validate[DMY]("31/12/1902") == Some("31/12/1902"))
assert(validate[DMY]("31/12/9999") == Some("31/12/9999"))
assert(validate[DMY]("12/31/9999") == None)
assert(validate[DMY]("12/31/19020") == None)
assert(validate[DMY]("-1/1/1900") == None)
assert(validate[DMY]("1/1/1900") == Some("1/1/1900"))
assert(validate[DMY]("1/-1/1900") == None)
assert(validate[DMY]("1/1/-1900") == None)
```