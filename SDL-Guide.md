# SDL Guide

An SDL statement is composed of a sequence of tokens. The validity of a token usage depends on the syntax of the particular command. Tokens are normally separated by whitespace (space, tab, newline). SDL statements have the following structure:

```
SEARCH ({search space})
USING ({search strategy}) 
UNTIL ({termination criteria})
```

Here, the search space represents the objective function to optimize. The search strategy is the metaheuristic algorithm definition, and the termination criteria define the stop condition for the search process.

## Search space

The objective function can be defined using the following  syntax:

```

{VAR {variable name} [SIZE({integer})] BOUNDED BY ({lower bound},{upper bound}) }+
{MINIMIZE | MAXIMIZE} {equation}

```

First, variables are declared. When a variable represents a vector, the size should be specified. Each variable's lower and upper bounds must be specified using real numbers.
The equation represents the problem statement to optimize. The MINIMIZE or MAXIMIZE token should be used depending on the optimization objective.

Bellow an example for minimizing the sphere function:

```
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

Search strategy can be defined using the following  syntax:

```
[PARAM {name} = { expression | auto parameter expression }]+
{POPULATION SIZE(integer)} INIT {initialization} [WITH TOPOLOGY {GBEST | {LBEST [SIZE(integer)}]}]
{
   [WITH {selector}]
   SELECT {ALL | SIZE({integer})}} [WHERE {comparison}] [ORDER BY {TRIALS | FIT}] 
   [USING {[BINOMIAL | EXPONENTIAL] RECOMBINATION WITH PROBABILITY {probability} | RANDOM RECOMBINATION SIZE(integer)}}] 
   {UPDATE (
     [{helper} = {equation}]+
     {POS = {equation}} 
    ) [WHEN {comparison}]}
}+
[TUNE UNTIL(GENERATION={integer})]
```
Parameter declaration occurs first and is optional since some metaheuristics do not require parameters. Parameters can be set statically using numbers, integers, or expressions. To perform parameter tuning, replace the static parameter expression with the automatic one given by:

```
AUTO {INT | FLOAT} BOUNDED BY ({expression},{expression})
```

Integer or floating point numbers are supported. In order to define the boundaries of the search space where the parameter tuning should occur, the maximum and minimum values are required. When automatic parameters are defined, the statement **TUNE UNTIL(...)** must be specified, and the maximum number of generation (trials) should be provided, i.e., how many evaluations of the metaheuristic algorithm is allowed during the parameter setting search process.

The population is created with the number of individuals provided in the **size** expression. Then, every individual is initialized using the initialization method provided. The following methods are currently supported:

| Method                                                                      | Defaults              | Description                                      |
|-----------------------------------------------------------------------------|-----------------------|--------------------------------------------------|
| RANDOM()                                                                    |                       | random samples from a uniform distribution       |
| RANDOM_UNIFORM()                                                            |                       | random samples from a uniform distribution       |
| RANDOM_NORMAL(LOC=***number***,SCALE=***number***)                          | LOC=0,SCALE=1         | random samples from a normal distribution        |
| RANDOM_LOGNORMAL(LOC=***number***,SCALE=***number***)                       | LOC=0,SCALE=1         | random samples from a lognormal distribution     |
| RANDOM_SKEWNORMAL(SHAPE=***number***, LOC=***number***, SCALE=***number***) | SHAPE=0,LOC=0,SCALE=1 | random samples from a skewed normal distribution |
| RANDOM_CAUCHY(LOC=***number***, SCALE=***number***)                         | LOC=0,SCALE=1         | random samples from a cauchy distribution        |
| RANDOM_LEVY(LOC=***number***, SCALE=***number***)                           | LOC=0,SCALE=1         | random samples from a levy distribution          |
| RANDOM_EXPONENTIAL(SCALE=***number***)                                      | SCALE=1               | random samples from a exponential distribution   |
| RANDOM_BETA(ALPHA=***number***, BETA=***number***)                          | ALPHA=2,BETA=2        | random samples from a beta distribution          |
| RANDOM_RAYLEIGH(SCALE=***number***)                                         | SCALE=1               | random samples from a rayleigh distribution      |
| RANDOM_WEIBULL(SHAPE=***number***)                                          | SHAPE=1               | random samples from a weibull distribution       |

Here, Swarmist will ensure that the dimensions of the position vector will be the same size as the dimensions required by the optimization problem variables and ensure each dimension’s lower and upper bound.

The topology of the population is optional. When specifying a Lbest topology, the default size of the neighborhoods is 2 when not provided by the user.

Every individual of the population have a memory composed by the following properties:

| Property | Description                                                                                                              |
|----------|--------------------------------------------------------------------------------------------------------------------------|
| POS      | The current position of the individual                                                                                   |
| BEST     | The best position the individual found                                                                                   |
| DELTA    | The size of the last step taken by the agent, i.e., the difference in position between the current and previous position |
| FIT      | The current fitness of the individual                                                                                    |
| IMPROVED | If the current position represents an improvement in fitness compared to the last one                                    |
| TRIALS   | The number of trials the individual has performed without improving its fitness                                          |
| NDIMS    | The number of dimensions that compose the position vector                                                                |
| INDEX    | The index of the individual in the population                                                                            |

After population initialization, the search process takes place. The search process is an iterative process that repeats until the termination criteria are met. In every iteration, one or more updates take place. We generalize this into an update pipeline where every update comprises a 3-step process: selection, update method, and recombination. 

In the selection expression, the ***selector*** syntax is given by:

```
[ ROULETTE | RANDOM ] [ PROBABILITY {probability} ]
```

If  ***selector*** is specified, the WHERE and ORDER BY clauses should not be specified. In contrast, these clauses can be provided if not specified, and the individual properties can be used in the comparison expression.

Variables can be specified to aid the solution calculation. We refer to these variables as ***helper***. They can be used to calculate the new solution (***POS***). 

Information about the population or neighborhood can be used to aid the calculation of candidate solutions. Therefore, Swarmist provides the following methods:

| Method                                                   | Description                                                                                                                                                                                                                 |
|----------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ALL()                                                    | All individuals of the population                                                                                                                                                                                           |
| NEIGHBORHOOD()                                           | All individuals of the neighborhood                                                                                                                                                                                         |
| SWARM_BEST(***integer***)                                | k (***integer***) best individuals of the neighborhood                                                                                                                                                                      |
| SWARM_WORST(***integer***)                               | k (***integer***) worst individuals of the neighborhood                                                                                                                                                                     |
| PICK_RANDOM([UNIQUE] ***integer*** [WITH REPLACEMENT])   | k (***integer***) random individuals of the neighborhood. When UNIQUE is specified, Swarmist ensures the uniqueness of an individual selection across the update method.                                                     |
| PICK_ROULETTE([UNIQUE] ***integer*** [WITH REPLACEMENT]) | k (***integer***) random individuals of the neighborhood with probability or proportionally to their fitness. When UNIQUE is specified, Swarmist ensures the uniqueness of an individual selection across the update method. |
| RAND_TO_BEST(WITH PROBABILITY ***probability***)         | Weighted combination of the best individual and a randomly selected individual. The weight is given by the ***probability*** value.                                                                                         |
| CURRENT_TO_BEST(WITH PROBABILITY ***probability***)      | Weighted combination of the current individual and the best individual. The weight is given by the ***probability*** value.                                                                                                 |

Population information can be used in the equation used to calculate the candidate solution. In addition, complex logic can also be used. The following utility functions are provided:

| Method                                                               | Description                                                                                                                                            |
|----------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| IF_THEN(***comparison***, ***expression***, ***expression***)        | Evaluates the ***comparison*** (=, !=, <,>,>=,<=) expression, and if ***true***, the first expression is evaluated                                     |
| FILTER(***expression***, (***key***) => ***expression***)            | Constructs a new collection by including only the elements of the original collection for which a specified anonymous function evaluates to ***true*** |
| MAP(***expression***, (***key***) => ***expression***)               | Transforms each collection element using the anonymous function, producing a new collection of transformed values                                      |
| REDUCE(***expression***, (***key***, ***acc***) => ***expression***) | Computes a single result for the collection elements using the ***acc*** parameter as the result aggregator                                            |
| REPEAT(***expression***, ***expression***)                           | Returns a list of the first  ***expression*** parameter repeated the number of times specified by the second ***expression***                          |
| DISTANCE(***expression***, ***expression***)                         | Calculates the euclidean distance between two expressions, for instance, the positions of two individuals                                              |

Additionally, perturbations can be used when defining the new position of the individual:

| Method                                                                                        | Defaults                     | 
|-----------------------------------------------------------------------------------------------|------------------------------|
| RANDOM(SIZE=***number***)                                                                     | SIZE=1                       |
| RANDOM_UNIFORM(SIZE=***number***)                                                             | SIZE=1                       |
| RANDOM_NORMAL(LOC=***number***,SCALE=***number***,SIZE=***number***)                          | LOC=0,SCALE=1,SIZE=1         | 
| RANDOM_LOGNORMAL(LOC=***number***,SCALE=***number***,SIZE=***number***)                       | LOC=0,SCALE=1                | 
| RANDOM_SKEWNORMAL(SHAPE=***number***, LOC=***number***, SCALE=***number***,SIZE=***number***) | SHAPE=0,LOC=0,SCALE=1,SIZE=1 | 
| RANDOM_CAUCHY(LOC=***number***, SCALE=***number***,SIZE=***number***)                         | LOC=0,SCALE=1,SIZE=1         |
| RANDOM_LEVY(LOC=***number***, SCALE=***number***,SIZE=***number***)                           | LOC=0,SCALE=1,SIZE=1         |
| RANDOM_EXPONENTIAL(SCALE=***number***,SIZE=***number***)                                      | SCALE=1,SIZE=1               | 
| RANDOM_BETA(ALPHA=***number***, BETA=***number***,SIZE=***number***)                          | ALPHA=2,BETA=2,SIZE=1        | 
| RANDOM_RAYLEIGH(SCALE=***number***,SIZE=***number***)                                         | SCALE=1,SIZE=1               | 
| RANDOM_WEIBULL(SHAPE=***number***,SIZE=***number***)                                          | SHAPE=1,SIZE=1               | 

## Termination criteria

Termination criteria can be defined using the following syntax:

```
[{ { EVALUATIONS | GENERATION } = {integer} } | { FITNESS = {number} }]+
```

***EVALUATIONS*** and ***GENERATION*** defines the allowed maximum number of evaluations and generations respectively. ***FITNESS*** defines the minimum or maximum fitness value that should be achieved before termination. Although all expressions in the statement are optional, it is worth pointing out that at least one must be specified. If more than one condition is specified, the termination will occur whenever one of them is reached.


