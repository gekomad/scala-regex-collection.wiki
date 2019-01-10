| Type name  |   example        |  
|----------|:-------------|  
| Location2       |12:12:12.223546"N| 

```
import com.github.gekomad.regexcollection.Location2
import com.github.gekomad.regexcollection.Validate.validate
assert(validate[Location2]("""12.2225""") == None)
assert(validate[Location2]("""15.25.257S""") == None)
assert(validate[Location2]("""AA:BB:CC.DDS""") == None)

assert(validate[Location2]("""12:12:12.223546"N""") == Some("""12:12:12.223546"N"""))
assert(validate[Location2]("""12:12:12.2246N""") == Some("""12:12:12.2246N"""))
assert(validate[Location2]("""15:17:6"S""") == Some("""15:17:6"S"""))
assert(validate[Location2]("""12°30'23.256547"S""") == Some("""12°30'23.256547"S"""))

```
