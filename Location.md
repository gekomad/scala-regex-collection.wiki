| Type name  |   example        |  
|----------|:-------------|  
| Location       |N90.00.00 E180.00.00| 

```
import com.github.gekomad.regexcollection.Location
import com.github.gekomad.regexcollection.Validate.validate

assert(validate[Location]("N91.00.00 E181.00.00") == None)
assert(validate[Location]("N00.00.00 W181.00.00") == None)
assert(validate[Location]("Z34.59.33 W179.59.59") == None)
assert(validate[Location]("N90.00.00 E180.00.00") == Some("N90.00.00 E180.00.00"))
assert(validate[Location]("S34.59.33 W179.59.59") == Some("S34.59.33 W179.59.59"))
assert(validate[Location]("N00.00.00 W000.00.00") == Some("N00.00.00 W000.00.00"))

```


