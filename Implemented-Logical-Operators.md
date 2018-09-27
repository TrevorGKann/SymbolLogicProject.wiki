### Logical operators that have been implemented thus far:
------
all logic operators have two inputs, the left and right side of them, except the negation (not) which accepts only one parameter which is on the right. 

**Not (~)**
----

This operator negates the a single expression that comes after it

`A : ~A`<br>
`------`<br>
`0 : 1`<br>
`1 : 0`<br>


**And (&)**
----
this operator is true if the argument before and after it are both true

`A B : A&B`<br>
`---------`<br>
`0 0 : 0`<br>
`1 0 : 0`<br>
`0 1 : 0`<br>
`1 1 : 1`<br>

**Or (|)**
----
This operator is true if either the argument before it is true or the argument after it is true

`A B : A|B`<br>
`---------`<br>
`0 0 : 0`<br>
`1 0 : 1`<br>
`0 1 : 1`<br>
`1 1 : 1`<br>

**Exclusive Or (+)**
----
this operator returns true if the left or right operand is true and not both of them are true. This can be expressed as '~(A=B)'

`A B : A+B`<br>
`---------`<br>
`0 0 : 0`<br>
`1 0 : 1`<br>
`0 1 : 1`<br>
`1 1 : 0`<br>

**If Then (>)**
----
This operator checks the fact that if the left operator is true then the left operator is true. It is only false if the left operator is true and the right one is 

`A B : A>B`<br>
`---------`<br>
`0 0 : 1`<br>
`1 0 : 0`<br>
`0 1 : 1`<br>
`1 1 : 1`<br>

**Then If (<)**
----
this is the same as the if then operator but the left and right inputs are switched

`A B : A<B`<br>
`---------`<br>
`0 0 : 1`<br>
`1 0 : 1`<br>
`0 1 : 0`<br>
`1 1 : 1`<br>

**If and Only If (=)**
----
this operator acts as if there were if then and then if between the two operands. It is true when the left operand and the right operand have the same truth value.

`A B : A=B`<br>
`---------`<br>
`0 0 : 1`<br>
`1 0 : 0`<br>
`0 1 : 0`<br>
`1 1 : 1`<br>

