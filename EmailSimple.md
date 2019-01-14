| Type name   |   example|
|----------|:-------------|
| EmailSimple   | a@b.c|

```
import com.github.gekomad.regexcollection.Validate.validate
import com.github.gekomad.regexcollection.EmailSimple

assert(validate[EmailSimple]("abc,a@%.d") == Some("abc,a@%.d"))
``` 
