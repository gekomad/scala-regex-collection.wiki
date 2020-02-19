| Type name  |   example        |  
|----------|:-------------|  
| USZipCode       |43802| 

```scala
import com.github.gekomad.regexcollection.USZipCode                     
import com.github.gekomad.regexcollection.Validate.validate           
assert(validate[USZipCode]("""443073""") == None)                       
assert(validate[USZipCode]("""2""") == None)                            
assert(validate[USZipCode]("""-44307""") == None)                       
                                                                      
assert(validate[USZipCode]("""43802""") == Some("""43802"""))           
assert(validate[USZipCode]("""44307""") == Some("""44307"""))                              

```


