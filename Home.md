## Elm Notes and Code Examples 
### Type Alias vs Type 

``` elm  

-- This works 
type alias Viewer = Maybe String 
v : Viewer 
v = Just "Something" 

---------------------------------------------------------
-- Won't work  as expected 
-- this is not an alias ie Maybe is not the Just/Nothing ; 
-- Maybe here is just a data constructor 
type Viewer  = Maybe String 

```

### Point Free From 
```elm 
joinTogether : String -> String -> String 
joinTogether = (++) 
``` 
