| Type name  |   example        |  
|----------|:-------------|  
| ItalianCap       |23887| 

```
import com.github.gekomad.regexcollection.ItalianCap                    
import com.github.gekomad.regexcollection.Validate.validate             
assert(validate[ItalianCap]("""1234""") == None)                        
assert(validate[ItalianCap]("""1996""") == None)                        
assert(validate[ItalianCap]("""-23887""") == None)                      
                                                                        
assert(validate[ItalianCap]("""23887""") == Some("""23887"""))          
assert(validate[ItalianCap]("""23001""") == Some("""23001"""))          
assert(validate[ItalianCap]("""20066""") == Some("""20066"""))          

```


