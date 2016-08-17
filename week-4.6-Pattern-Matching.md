Apply Method
```
object Number {
   def apply(n:Int) = new Number(n)
}

# this allow us to do something like Number(2) 
# which will be equivalent with Number.appmy(2)
```

Pattern Matching
```
# this is equivalent to isinstance of for each type

trait Expr
case class Number(n:Int) extends Expr
case class Sum(n:Int,m:Int) extends Expr


def eval(e:Expr):Int = e match {
   case Number(n)=>n
   case Sum(e,n)=> eval(e)+eval(n)
}
```

Patterns:
* _ ==> we don't care for the argument
* 


Pattern Matching
```
# show 1

object expr{
def show(e:Expr):String = e match {
   case Number(n)=>n.toString
   case Sum(e,n)=> show(e)+"+"+show(n)
}
```

```
trait Expr
case class Number(n:Int) extends Expr
case class Sum(n:Int,m:Int) extends Expr
case class Var(n:String) extends Expr
case class Prod(n:Int,m:Int) extends Expr

object expr{
def show(e:Expr):String = e match {
   case Number(n)=>n.toString
   case Sum(x,y)=> {
         if(x.isInstanceOf(Prod)){
            "("+show(x)+")+"+show(y)
         }else if (y.isInstanceOf(Prod)){
            show(x)+"+("+show(y)+")"
         }else{
            show(x)+"+"+show(y)
         }
   }

   case Prod(e,n)=> show(e)+"*"+show(n)
   
   case Var(x)=> x
}

```