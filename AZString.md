| Type name  |   example        |  
|----------|:-------------|  
| AZString       |abc| 

```scala
import com.github.gekomad.regexcollection.AZString              
import com.github.gekomad.regexcollection.Validate.validate     
                                                                
assert(validate[AZString]("1") == None)                         
assert(validate[AZString]("テ") == None)                         
assert(validate[AZString]("abc") == Some("abc"))                
assert(validate[AZString]("AbC") == Some("AbC"))                                                                                           

```
