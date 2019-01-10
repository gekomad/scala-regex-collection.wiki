| Type name  |   example        |  
|----------|:-------------|  
| IbanItaly       |IT28 W800 0000 2921 0064 5211 151| 

```
import com.github.gekomad.regexcollection.IbanItaly
import com.github.gekomad.regexcollection.Validate.validate
assert(validate[IbanItaly]("""IT28-W800-0000-2921-0064-5211-151""") == None)

assert(validate[IbanItaly]("""IT28 W800 0000 2921 0064 5211 151""") == Some("""IT28 W800 0000 2921 0064 5211 151"""))
assert(validate[IbanItaly]("""IT28W8000000292100645211151""") == Some("""IT28W8000000292100645211151"""))


```


