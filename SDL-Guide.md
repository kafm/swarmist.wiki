# SDL Guide

An SDL statement is composed of a sequence of tokens. The validity of a token usage depends on the syntax of the particular command. Tokens are normally separated by whitespace (space, tab, newline). SDL statements have the following structure:

```sdl
SEARCH ({search space})
USING ({search strategy}) 
UNTIL ({termination criteria})
```

Here, the search space represents the objective function to optimize. The search strategy is the metaheuristic algorithm definition, and the termination criteria define the stop condition for the search process.

## Search space

The objective function can be defined using the following  syntax:

```sdl

{VAR {variable name} [SIZE({integer})] BOUNDED BY ({lower bound},{upper bound}) }+
{MINIMIZE | MAXIMIZE} {equation}

```

First, variables are declared. When a variable represents a vector, the size should be specified. Each variable's lower and upper bounds must be specified using real numbers.
The equation represents the problem statement to optimize. The MINIMIZE or MAXIMIZE token should be used depending on the optimization objective.

Bellow an example for minimizing the sphere function:

```sdl

...
 VAR X SIZE(20) BOUNDED BY (-5.12, 5.12) 
 MINIMIZE SUM(X ** 2)
...

```

When defining an equation, the following operators can be used:

| Operation            | Description       |
|--------------------------|-------------------|
| +                        | Addition          |
| -                        | Subtraction       |
| *                        | Multiplication    |
| /                        | Division          |
| //                       | Floor division    |
| **                       | Raise to power    |
| exp(***expression***)    | Exponential       |
| sqrt(***expression***)   | Square root       |
| pi()                     | Pi constant       |
| sin(***expression***)    | Sine              |
| cos(***expression***)    | Cosine            |
| tan(***expression***)    | Tangent           |
| arcsin(***expression***) | Inverse sine      |
| arccos(***expression***) | Inverse cosine    |
| arctan(***expression***) | Inverse tangent   |
| log(***expression***)    | Natural logarithm |
| sum(***expression***)    | Summation         |
| avg(***expression***)    | Average           |
| min(***expression***)    | Minimum           |
| max(***expression***)    | Maximum           |

Here, the expression can be a variable, number, or any valid mathematical expression using these operators in conjunction with variables or numbers.

## Search strategy


```sdl
[PARAM {name} = { expression | auto parameter expression }]+
{POPULATION SIZE(integer)} INIT {initialization} [WITH TOPOLOGY {GBEST | {LBEST [SIZE(integer)}]}]
{
   [WITH selector]
   SELECT {ALL | SIZE(integer)}} [WHERE comparison] [ORDER BY {TRIALS | FIT}] 
   [USING {[BINOMIAL | EXPONENTIAL] RECOMBINATION WITH PROBABILITY {probability} | RANDOM RECOMBINATION SIZE(integer)}}] 
   {UPDATE (
     [helper = equation]+
     {POS = equation} 
    ) [WHEN comparison]}
}+
[TUNE UNTIL(GENERATION=integer)]
```


## Termination criteria

