| Type name  |   example        |  
|----------|:-------------|  
| USstreetNumber       |P.O. Box 432| 

```scala
import com.github.gekomad.regexcollection.USstreetNumber                         
import com.github.gekomad.regexcollection.Validate.validate                      
                                                                                 
assert(validate[USstreetNumber]("po box 432") == None)                           
assert(validate[USstreetNumber]("GG4321") == None)                               
assert(validate[USstreetNumber]("48392021") == None)                             
assert(validate[USstreetNumber]("4444") == Some("4444"))                         
assert(validate[USstreetNumber]("G 4444") == Some("G 4444"))                     
assert(validate[USstreetNumber]("333/555") == Some("333/555"))                   
assert(validate[USstreetNumber]("P.O. Box 432") == Some("P.O. Box 432"))         
assert(validate[USstreetNumber]("RR 4 Box 56") == Some("RR 4 Box 56"))                    

```
