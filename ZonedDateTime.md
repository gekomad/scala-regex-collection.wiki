| Type name  |   example        |  
|----------|:-------------|  
| ZonedDateTime       ||
|  |2016-12-02T11:15:30-05:00[US/Central]| 
||2016-12-02T11:15:30-05:00|

```
 assert(isValid[SHA256]("2016-12-02T11:15:30-05:00[US/Central]") == true)
```