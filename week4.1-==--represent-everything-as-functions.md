# week4.1 ==> represent everything as functions


Excercise: <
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


Excercise: Nat

Nat = natural number class

```

//Peano numbers
abstract class Nat{

  // this == 0
  def isZero:Boolean

  // this - 1
  def predecessor: Nat

  // this + 1
  def successor: Nat = new Succ(this)

  // this + that
  def +(that: Nat): Nat

  // this - that
  def -(that: Nat): Nat

}

object Zero extends Nat{

  // Zero-1
  override def predecessor: Nat
      = throw new Error("Zero predecessor");

  // Zero + that
  override def +(that: Nat): Nat = that

  // Zero - that
  override def -(that: Nat): Nat = {
    if(that.isZero){
      that
    }else{
      throw new Error("Nat = Natural numbers " +
        "==> no negative numbers");
    }
  }

  // this == 0
  def isZero: Boolean = true
}

// n = predecessor
class Succ(n: Nat) extends Nat{

  // this == 0
  def isZero: Boolean = false


  // this + that
  def +(that: Nat): Nat = new Succ(n+that)

  // this - that
  def -(that: Nat): Nat = {
    if (that.isZero) {
      this
    }else{
      n - that.predecessor
    }
  }

  // this - 1
  def predecessor: Nat = n
}



```