| Type name  |   example        |  
|----------|:-------------|  
| ZipCode       |43802| 

```
import com.github.gekomad.regexcollection.ZipCode                     
import com.github.gekomad.regexcollection.Validate.validate           
assert(validate[ZipCode]("""443073""") == None)                       
assert(validate[ZipCode]("""2""") == None)                            
assert(validate[ZipCode]("""-44307""") == None)                       
                                                                      
assert(validate[ZipCode]("""43802""") == Some("""43802"""))           
assert(validate[ZipCode]("""44307""") == Some("""44307"""))                              

```


