| Type name  |   example        |  
|----------|:-------------|  
| USstates1       |Connecticut| 

```scala
import com.github.gekomad.regexcollection.USstates1                             
import com.github.gekomad.regexcollection.Validate.validate                     
                                                                                
assert(validate[USstates1]("Italy") == None)                                    
assert(validate[USstates1]("FL") == None)                                       
assert(validate[USstates1]("Connecticut") == Some("Connecticut"))               
assert(validate[USstates1]("North Carolina") == Some("North Carolina"))                                                             

```
