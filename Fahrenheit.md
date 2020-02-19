| Type name  |   example        |  
|----------|:-------------|  
| Fahrenheit       |-2.2 °F| 

```scala
import com.github.gekomad.regexcollection.Fahrenheit             
import com.github.gekomad.regexcollection.Validate.validate      
                                                                 
assert(validate[Fahrenheit]("133") == None)                      
assert(validate[Fahrenheit]("2 °F") == Some("2 °F"))             
assert(validate[Fahrenheit]("+2 °F") == Some("+2 °F"))           
assert(validate[Fahrenheit]("-2.2 °F") == Some("-2.2 °F"))                                                                                                                                                                             

```