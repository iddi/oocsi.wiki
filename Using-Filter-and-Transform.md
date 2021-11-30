# Filter and transform

You can let the OOCSI server do some computing work for you and __this works on ALL platforms that OOCSI supports__: by subscribing from a client to a channel with additional filter and/or transform expressions, you can control which messages will be received on the client ("filter") and/or you can compute new values based on the message contents ("transform").

Let's start with the __filter__ example. We use the Processing OOCSI client, but any other platform should be fine. We subscribe to a channel "testchannel" and this is a built-in channel in the OOCSI system that delivers a steady stream of messages automatically. 

````Java
    // subscribe to receive ALL messages
    oocsi.subscribe("testchannel", "handleMessages");
````
Now we want to filter this stream and only receive messages in which the position value is larger than 100:

````Java
    // subscribe with filter to only receive messages that match the filter expression
    oocsi.subscribe("testchannel[filter(position > 100)]", "handleMessages");
````

We can also create more complex filter expressions, such as:

````Java
    // subscribe and filter messages with position value > 100 and color value < 100
    oocsi.subscribe("testchannel[filter(position > 100 && color < 100)]", "handleMessages");
````

For the __transform__, it's not much different. You can use expressions similar to filtering, but this time for computing new values that are assigned to existing or new attributes in the **transformed** message. This is an example:

````Java
    // subscribe and transform messages with new value position_sq
    oocsi.subscribe("testchannel[transform(position_sq, position * position)]", "handleMessages");
````

The first parameter of transform is the message value that the computed result will be assigned to. This can be a new value (see above) or an existing value that is simply replaced.

You can also combine filter and transform in a single expression as well as multiple filter and transform expressions. They just need to be separated by semicolon ';':

````Java
    // subscribe and transform messages with new value position_sq
    oocsi.subscribe("testchannel[filter(position<100);transform(position_sq, position * position)]", "handleMessages");
````


## Expressions

### Supported Operators
<table>
  <tr><th>Mathematical Operators</th></tr>
  <tr><th>Operator</th><th>Description</th></tr>
  <tr><td>+</td><td>Additive operator / Unary plus</td></tr>
  <tr><td>-</td><td>Subtraction operator / Unary minus</td></tr>
  <tr><td>*</td><td>Multiplication operator, can be omitted in front of an open bracket</td></tr>
  <tr><td>/</td><td>Division operator</td></tr>
  <tr><td>%</td><td>Remainder operator (Modulo)</td></tr>
  <tr><td>^</td><td>Power operator</td></tr>
</table>

<table>
  <tr><th>Boolean Operators<sup>*</sup></th></tr>
  <tr><th>Operator</th><th>Description</th></tr>
  <tr><td>=</td><td>Equals</td></tr>
  <tr><td>==</td><td>Equals</td></tr>
  <tr><td>!=</td><td>Not equals</td></tr>
  <tr><td>&lt;&gt;</td><td>Not equals</td></tr>
  <tr><td>&lt;</td><td>Less than</td></tr>
  <tr><td>&lt;=</td><td>Less than or equal to</td></tr>
  <tr><td>&gt;</td><td>Greater than</td></tr>  <tr><td>&gt;=</td><td>Greater than or equal to</td></tr>
  <tr><td>&amp;&amp;</td><td>Boolean and</td></tr>
  <tr><td>||</td><td>Boolean or</td></tr>
</table>
*Boolean operators result always in a BigDecimal value of 1 or 0 (zero). Any non-zero value is treated as a _true_ value. Boolean _not_ is implemented by a function.

### Supported Functions
<table>
  <tr><th>Function<sup>*</sup></th><th>Description</th></tr>
  <tr><td>NOT(<i>expression</i>)</td><td>Boolean negation, 1 (means true) if the expression is not zero</td></tr>
  <tr><td>IF(<i>condition</i>,<i>value_if_true</i>,<i>value_if_false</i>)</td><td>Returns one value if the condition evaluates to true or the other if it evaluates to false</td></tr>
  <tr><td>RANDOM()</td><td>Produces a random number between 0 and 1</td></tr>
  <tr><td>MIN(<i>e1</i>,<i>e2</i>, <i>...</i>)</td><td>Returns the smallest of the given expressions</td></tr>
  <tr><td>MAX(<i>e1</i>,<i>e2</i>, <i>...</i>)</td><td>Returns the biggest of the given expressions</td></tr>
  <tr><td>ABS(<i>expression</i>)</td><td>Returns the absolute (non-negative) value of the expression</td></tr>
  <tr><td>ROUND(<i>expression</i>,precision)</td><td>Rounds a value to a certain number of digits, uses the current rounding mode</td></tr>
  <tr><td>FLOOR(<i>expression</i>)</td><td>Rounds the value down to the nearest integer</td></tr>
  <tr><td>CEILING(<i>expression</i>)</td><td>Rounds the value up to the nearest integer</td></tr>
  <tr><td>LOG(<i>expression</i>)</td><td>Returns the natural logarithm (base e) of an expression</td></tr>
  <tr><td>LOG10(<i>expression</i>)</td><td>Returns the common logarithm (base 10) of an expression</td></tr>
  <tr><td>SQRT(<i>expression</i>)</td><td>Returns the square root of an expression</td></tr>
  <tr><td>SIN(<i>expression</i>)</td><td>Returns the trigonometric sine of an angle (in degrees)</td></tr>
  <tr><td>COS(<i>expression</i>)</td><td>Returns the trigonometric cosine of an angle (in degrees)</td></tr>
  <tr><td>TAN(<i>expression</i>)</td><td>Returns the trigonometric tangens of an angle (in degrees)</td></tr>
  <tr><td>COT(<i>expression</i>)</td><td>Returns the trigonometric cotangens of an angle (in degrees)</td></tr>
  <tr><td>ASIN(<i>expression</i>)</td><td>Returns the angle of asin (in degrees)</td></tr>
  <tr><td>ACOS(<i>expression</i>)</td><td>Returns the angle of acos (in degrees)</td></tr>
  <tr><td>ATAN(<i>expression</i>)</td><td>Returns the angle of atan (in degrees)</td></tr>
  <tr><td>ACOT(<i>expression</i>)</td><td>Returns the angle of acot (in degrees)</td></tr>
  <tr><td>ATAN2(<i>y</i>,<i>x</i>)</td><td>Returns the angle of atan2 (in degrees)</td></tr>
  <tr><td>SINH(<i>expression</i>)</td><td>Returns the hyperbolic sine of a value</td></tr>
  <tr><td>COSH(<i>expression</i>)</td><td>Returns the hyperbolic cosine of a value</td></tr>
  <tr><td>TANH(<i>expression</i>)</td><td>Returns the hyperbolic tangens of a value</td></tr>
  <tr><td>COTH(<i>expression</i>)</td><td>Returns the hyperbolic cotangens of a value</td></tr>
  <tr><td>SEC(<i>expression</i>)</td><td>Returns the secant (in degrees)</td></tr>
  <tr><td>CSC(<i>expression</i>)</td><td>Returns the cosecant (in degrees)</td></tr>
  <tr><td>SECH(<i>expression</i>)</td><td>Returns the hyperbolic secant (in degrees)</td></tr>
  <tr><td>CSCH(<i>expression</i>)</td><td>Returns the hyperbolic cosecant (in degrees)</td></tr>
  <tr><td>ASINH(<i>expression</i>)</td><td>Returns the angle of hyperbolic sine (in degrees)</td></tr>
  <tr><td>ACOSH(<i>expression</i>)</td><td>Returns the angle of hyperbolic cosine (in degrees)</td></tr>
  <tr><td>ATANH(<i>expression</i>)</td><td>Returns the angle of hyperbolic tangens of a value</td></tr>
  <tr><td>RAD(<i>expression</i>)</td><td>Converts an angle measured in degrees to an approximately equivalent angle measured in radians</td></tr>
  <tr><td>DEG(<i>expression</i>)</td><td>Converts an angle measured in radians to an approximately equivalent angle measured in degrees</td></tr>
  <tr><td>FACT(<i>expression</i>)</td><td>Retuns the factorial value of an integer.  Will return 1 for 0 or a negative number</td></tr>
</table>
*Functions names are case insensitive.

### Supported Constants
<table>
  <tr><th>Constant</th><th>Description</th></tr>
  <tr><td>e</td><td>The value of <i>e</i>, exact to 70 digits</td></tr>
  <tr><td>PI</td><td>The value of <i>PI</i>, exact to 100 digits</td></tr>
  <tr><td>TRUE</td><td>The value one</td></tr>
  <tr><td>FALSE</td><td>The value zero</td></tr>
  <tr><td>NULL</td><td>The null value</td></tr>
</table>


### OOCSI-specific functions
<table>
  <tr><th>Function*</th><th>Description</th></tr>
  <tr><td>STDEV(<i>expression</i>,n)</td><td>The standard deviation value of the expression computed over the last <i>n</i> (<= 50) events.</td></tr>
  <tr><td>MEAN(<i>expression</i>,n)</td><td>The mean value of the expression computed over the last <i>n</i> (<= 50) events.</td></tr>
  <tr><td>SUM(<i>expression</i>,n)</td><td>The sum of the expression computed over the last <i>n</i> (<= 50) events.</td></tr>
  <tr><td>MIN(<i>expression</i>,n)</td><td>The minimum of the expression computed over the last <i>n</i> (<= 50) events.</td></tr>
  <tr><td>MAX(<i>expression</i>,n)</td><td>The maximum of the expression computed over the last <i>n</i> (<= 50) events.</td></tr>
</table>
*Functions names are case insensitive.

## Credits
All expressions are evaluated with the [EvalEx](https://github.com/uklimaschewski/EvalEx) library. Therefore, the expressions overview above is directly copied from the [EvalEx documentation](https://github.com/uklimaschewski/EvalEx).

