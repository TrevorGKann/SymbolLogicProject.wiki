### Logical operators that have been implemented thus far:
------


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