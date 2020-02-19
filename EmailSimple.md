| Type name   |   example|
|----------|:-------------|
| EmailSimple   | $@$.$|

```scala
import com.github.gekomad.regexcollection.Validate.validate
import com.github.gekomad.regexcollection.EmailSimple

assert(validate[EmailSimple]("abc,a@%.d") == Some("abc,a@%.d"))
assert(validate[EmailSimple]("$@$.$") == Some("$@$.$"))
assert(validate[EmailSimple]("@b.c") == None)
``` 
