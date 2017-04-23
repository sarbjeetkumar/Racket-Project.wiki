# Reverse Polish Notation 


<br>
	<img height = 500 src ="https://github.com/sarbjeetkumar/Racket-Project/blob/master/rpn.JPG"/>
<br>


Reverse Polish notation is a syntax for writing expressions involving operators and operands. When the number of operands that each operator takes is fixed, reverse Polish notation doesnot require any brackets, or precedence of operators,
to unambiguously represent an expression.


## For - Example

Consider the following expression.

```
((5 + 4) × 9) ÷ (6 − 3)

```

This expression is written in what we call in-fix notation – the (binary) operators are written in-between their (two) operands. The operators in this case are the common addition, subtraction, multiplication and division. The operands
are the numbers to which these operators are to be applied: 5, 4, 9, 6 and 3. In reverse Polish
notation (RPN), this expression is written as  🔢 


```

5 4 + 9 × 6 3 − ÷

```

The difference between the RPN form and the infix form is simply that the operator is written
after its two operands, rather than between them.


Firstly, RPN does not require bracketing. In infix notation, brackets are needed in expressions such as (3 + 4) × 5. Without them, 4 would be multiplied 5 giving 20, which in turn would be added to 3. This is following the usual convention
of giving multiplication a higher precedence than addition. That would give the result as 23, rather than the correct answer of 35. In fact, RPN does not require any hierarchy of operators at all.


using a simple algorithm. The algorithm involves a single pass of reading the expression from left to
right. The intermediate calculations can be done as they arise. Contrast this with expressions in
infix notation such as 3 + 4 × 5. In this case the expression must be fully read from left to
right before any intermediate calculation can be performed and the expression can be interpreted.

One more benefit of using RPN  is less memory and less instructions are used as compared with infix expressions.
Less memory is needed, because the computer can apply the operators when they are
read, as noted above. With infix expressions, the computer must read and store the expression before
parsing it. Less instructions are needed with RPN for the same reason.

## Working on the stack

Working can be done easily using stack data structure because stack is LIFO - last in first out or pushing and popping.
Pushing involves placing an item on the top of the stack. This is the only way to put a new item
into the stack, to place it on top. Popping involves removing the item on the top of the stack.
This is the only way to remove an item from the stack, to take the top item. In this way, a stack
is a last-in-first-out mechanism – the last item in must be the first item out. In evaluating an RPN expression, a stack is used to store numbers. These numbers can be either the original operands in the expression, or
the result of applying some of the operators in the expression to some of the operands.

```
 Basic rules if its a number push on top of the stack.

 If its a operator pop two from stack and make the 
  calculations and push the result on to the stack.


```


## The main question is which is valid RPN expression 🔢 

```
 Expression like this - - 6 (Clearly not )

 Expression like this + 4  6 (Clearly not )


```

Valid RPN expressions always have one more number than operators. Every operator
needs two operands, and so two operators need three operands, three need four, and so
on. Also, note that the stack algorithm needs to work. It only works if the following two conditions hold .



```

  There are at least two numbers on the stack whenever an operator is read.

  There is exactly one number on the stack when the end of the expression is reached.

```


** The first rule implies that every RPN expression must begin with two numbers. The second **
** rule implies that every RPN expression must end with an operator. **

    




