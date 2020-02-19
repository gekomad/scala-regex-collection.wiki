| Type name  |   example        |  
|----------|:-------------|  
| USstates       |FL| 

```scala
import com.github.gekomad.regexcollection.USstates                                    
import com.github.gekomad.regexcollection.Validate.validate                           
                                                                                      
assert(validate[USstates]("Italy") == None)                                           
assert(validate[USstates]("OO") == None)                                              
assert(validate[USstates]("FL") == Some("FL"))                                        
assert(validate[USstates]("CA") == Some("CA"))                                        
assert(validate[USstates]("OH") == Some("OH"))                                                       

```
