# week4
```
def ifThenElse[T](t: =>T, e:=> T): T


// knowing that: false < true

// false < x
// for x = true ==> true
// for x = false ==> false

// true < x
// for x = true ==> false
// for x = false ==> false

class Boolean{
   def <(x:Boolean):Boolean = ifThenElse(false,x)
}
```