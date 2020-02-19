| Type name  |   example        |  
|----------|:-------------|  
| AsciiString       |a1%| 

```scala
import com.github.gekomad.regexcollection.AsciiString              
import com.github.gekomad.regexcollection.Validate.validate        
                                                                   
assert(validate[AsciiString]("テ") == None)                         
assert(validate[AsciiString]("11") == Some("11"))                  
assert(validate[AsciiString]("a1%") == Some("a1%"))                
assert(validate[AsciiString]("Aa1") == Some("Aa1"))                                                                                                                                                             

```