| Type name   |   example|
|----------|:-------------|
| Email1   | abc@def.com|

```scala
import com.github.gekomad.regexcollection.Validate.validate             
import com.github.gekomad.regexcollection.Email1                        
                                                                        
assert(validate[Email1]("sdsdsd@sdf.com") == Some("sdsdsd@sdf.com"))
assert(validate[Email1]("bar@a.aa") == Some("bar@a.aa"))   
assert(validate[Email1]("$sdsdsd@sdf.com") == None)
assert(validate[Email1]("bar@a.a") == None)       
assert(validate[Email1](" sdsdsd@sdf.com") == None)                     
assert(validate[Email1]("abc,a@%.d") == None)                           
``` 
