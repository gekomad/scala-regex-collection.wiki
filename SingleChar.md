| Type name  |   example        |  
|----------|:-------------|  
| SingleChar       |A| 

```scala
import com.github.gekomad.regexcollection.SingleChar                           
import com.github.gekomad.regexcollection.Validate.validate                    
                                                                               
assert(validate[SingleChar]("aa") == None)                                     
assert(validate[SingleChar]("1") == None)                                      
assert(validate[SingleChar]("a") == Some("a"))                                 
assert(validate[SingleChar]("A") == Some("A"))                                                                              

```
