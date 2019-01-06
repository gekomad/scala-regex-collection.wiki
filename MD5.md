| Type   |   example        |  
|----------|:-------------|  
| MD5       |fc42757b4142b0474d35fcddb228b304|

```
import com.github.gekomad.regexcollection.UUID
assert(isValid[UUID]("fc42757b4142b0474d35fcddb228b304") == true)
assert(isValid[UUID]("sdsddom") == false)
```