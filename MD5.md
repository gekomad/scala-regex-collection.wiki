| Type   |   example        |  
|----------|:-------------|  
| MD5       |fc42757b4142b0474d35fcddb228b304|

```scala
import com.github.gekomad.regexcollection.Validate.validate
import com.github.gekomad.regexcollection.MD5
assert(validate[MD5]("fc42757b4142b0474d35fcddb228b304") == Some("fc42757b4142b0474d35fcddb228b304"))
```