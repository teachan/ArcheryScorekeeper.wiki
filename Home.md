## Python Programming Basics

### Objects

Objects are a way of organizing your program into groups of *attributes* and *behaviours*.

We can access these attributes and behaviours using a `.` in the format `<object>.<member>`. ("Member" is anything that *belongs to* an object. A member may be an attribute or behaviour.)

A member gets called (executed) by putting parentheses at the end of the member name. If the member requires arguments (i.e. parameters), then those arguments should appear as comma-separated values in between the parentheses.

E.g.
```python
>>> number_of_arrows = 6
>>> number_of_arrows.bit_length() # Access a method (behaviour)
3
>>> number_of_arrows.denominator # Access a field (attribute)
1
```

### Classes, Modules, and Constructors (Intro)

Classes are a blueprint/recipe for objects. For instance `1` is an object of class `int` (short for "integer").

Many classes are available to you through modules which can be included in your program with the `import` keyword.

Most objects need to be created by calling a special **constructor** function (whose name is identical to the class name):

E.g.

```python
>>> import fractions
# Now a module named "fractions" is available to our program.
# Let's call the "Fraction" construction, which is a member of the "fractions" module:
>>> myfraction = fractions.Fraction(2,3)
# Now let's access some members of our object (which is of the "fractions.Fraction" class):
>>> myfraction.denominator
4
>>> myfraction.limit_denominator(3)
Fraction(2,3)
```

### Functions (Custom)

You can create your own function with the `def` keyword. You can make it require any number of arguments (i.e. parameters), including zero.

```python
def combiner(myarg1, myarg2):
  return 2 * myarg1 + myarg2 / 3.0

def caller(mode, arg1, arg2):
  if mode == 'A':
    combined_value = combiner(arg1, arg2)
  else:
    combined_value = combiner(arg2, arg1)
  return combined_value
```

### Classes (Custom)

You can create your own classes with the `class` keyword. That means that you choose what the attributes and behaviours that pertain to the objects which your class spawns.

Attributes are commonly called "fields" in programming parlance. Behaviours are called "methods" or "functions." Methods need to be defined with `self` as the first argument (in Python but not in most languages).

The constructor gets defined with a special name: `__init__`

```python
class End:

  # Let's define the constructor
  def __init__(self, number_of_arrows):
    # Let's define an attribute called "name" whose value is equal to that of the argument "name"
    self.number_of_arrows = number_of_arrows
    # Let's define a more complicated attribute, an array of arrows (i.e. points for each arrow)
    self.arrows = [None] * number_of_arrows

  # Let's define a simple behaviour
  def how_many_arrows(self):
    return self.number_of_arrows

  # Let's define a more complicated behaviour
  def total_score(self):
    sum = 0
    for value in self.arrows:
      sum = sum + value
    return sum

# Now let's create an object using our new class
this_end = End(6)
print(this_end.how_many_arrows())
print(this_end.score())
```