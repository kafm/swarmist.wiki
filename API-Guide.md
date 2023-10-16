API can be used to construct metaheuristics in Python. The search method receives 3 functions as parameters: the search space, the search strategy, and the termination criteria.

```python
sw.search(
    sw.minimize({search space}),
    sw.using({termination criteria}), 
    {search stratetegy}
)
```

## Search space

Two methods can be used to define the objective function:

* **sw.maximize({search space})**: for a maximization problem.
* **sw.minimize({search space})**: for a minimization problem.

To define the search space, a function representing the problem should be provided as well as the solution [bounds](#bounds) and dimensionality should be provided:

```python
def problem(solution):
    ...

sw.minimize(problem, Bounds(min=[upper bounds], max=[lower bounds]), 20)
```

You can define your own problem definition according to your needs. Nevertheless, some classical problems out of the box:

```python
problem, bounds = sw.benchmark.sphere()
sw.minimize(problem, bounds, 20)
```

The following problems are provided:

| Problem       |
|---------------|
| sphere()      |
| ackley()      |
| griewank()    |
| rastrigin()   |
| schwefel()    |
| rosenbrock()  |
| michalewicz() |
| dejong3()     |
| dejong5()     |
| easom()       |


## Search strategy

A search strategy can be created with the following:

```python
st = sw.strategy()
```

### Parameters

A parameter can be defined using the following:

```python
st.param("param1", value=2.05)
```

Parameters can be dynamic/adaptative, i.e., changes during the search process. In such a situation, the parameter value should be defined as a function that receives the [search context](#search-context) as a parameter: 

```python
st.param("param1", value=lambda ctx: (ctx.curr_gen/ctx.max_gen) * 2.05)
```

#### Parameter tuning

Automatic parameters can be defined if you want to perform parameter tuning:

```python
st.param("param1", value=sw.AutoFloat(min=0, max=4.1))
```

The **min** and **max** parameters define the boundaries where the parameter tuning should occur. It is worth pointing out that automatic parameters should be used in conjunction with the **tune** method:

```python
sw.search(
    sw.minimize(problem, bounds, dimensions=30),
    sw.until(max_gen=1000),
    sw.tune(st, max_gen=20),
)
```

An example usage can be found [here](https://github.com/kafm/swarmist/blob/main/examples/de_sdl_tune.py).


### Population initialization

The population can be initialized randomly using the following:

```python
st.init(sw.init.random(), size=40)
```

The **size** defines the number of individuals in the population. Automatic parameters can be used here. Other methods can be used to initialize the population:

* **uniform()**: Initializes the population using the uniform distribution.

* **normal(loc=0.0, scale=1.0)**: Initializes the population using the normal distribution.

* **lognormal(loc=0.0, scale=1.0)**: Initializes the population using the lognormal distribution.

* **skewnormal(shape=0.0, loc=0.0, scale=1.0)**: Initializes the population using the skewed normal distribution.

* **weibull(shape=1.0)**: Initializes the population using the weibull distribution.

* **cauchy(loc = 0.0, scale=1.0)**: Initializes the population using the cauchy distribution.

* **levy(loc=0.0, scale=1.0)**: Initializes the population using the levy distribution.

* **beta(alpha=2.0, beta=2.0)**: Initializes the population using the beta distribution.

* **exponential(scale=1.0)**: Initializes the population using the exponential distribution.

* **rayleigh(scale=1.0)**: Initializes the population using the rayleigh distribution.

Additionally, a custom population initialization method can be used. Any function that receives the [search context](#search-context) as a parameter and returns an array of the floats representing the solution can be used as a population initialization method:

```python
Callable[[SearchContext], List[float]]
```

### Topology

Individuals of the population can be organized in neighborhoods:

```python
st.topology(sw.topology.gbest())
````

Swarmist provides 2 topology implementations:

* **gbest()**: globally oriented topology where all individuals in the population have information about the entire population.
* **lbest(k=2)**: locally oriented topology where the adjacent population members are arranged in neighborhoods.

Additionally, a custom topology method can be used. Any function that receives the list of individuals as a parameter and returns a list of neighborhoods can be used as a topology method:

```python
Callable[[List[Agent]], List[List[int]]]
```

A neighborhood is represented by an array composed of the index of the individual in the population.


### Update pipeline

After population initialization, individuals of the population engage in an iterative process where, at every iteration, one or more updates take place for selected individuals sequentially. We refer to this process as the update pipeline. 

```python
st.pipeline(
    sw.select(...)
      .update(...)
      .recombinant(...), #update 1
    sw.select(...)
      .update(...)
      .recombinant(...), #update 2
    ...
)
```

Every pipeline update is composed of a 3-step process: selection, update method, and recombination.

#### Selection

The selection method receives a function as a parameter. This function should receive as input the neighborhood information and should produce as the output the list of individuals that should engage in the update operation:

```python
def selection_method(neighborhood_info):
  ...
  return individuals

sw.select(selection_method)
```

The neighborhood information object received as a parameter as the following helper methods:
* **all()**: returns all individuals of the neighborhood.
* **size()**: returns the size of the neighborhood.
* **best()**: returns the individual of the neighborhood with the best fitness value.
* **worst()**: returns the individual of the neighborhood with the worst fitness value.
* **k_best(k)**: returns **k** individuals of the neighborhood with the best fitness value.
* **k_worst(k)**: returns **k** individuals of the neighborhood with the worst fitness value.
* **filter(predicate)**: Iterates over the individuals of the neighborhood, returning the individuals where the **predicate** returns truthy for. The predicate is invoked with an individual as an argument.
* **pick_random(k, replace=False)**: picks **k**  individuals from the population randomly.
* **pick_roulette(k, replace=False)**: picks **k** individuals from the population with a probability proportional to their fitness.
* **min(key="fit")**: returns the individual with the minimum value of a property, e.g., fitness (**fit**). Custom logic can be applied by using a function that receives an individual returning a float. 
* **max(key="fit")**: returns the individual with the maximum value of a property, e.g., fitness (**fit**). Custom logic can be applied by using a function that receives an individual returning a float. 

Although custom selection methods can be specified, the following selection methods are provided out of the box:

* **all()**: Select all individuals in the neighborhood.
* **random(k)**: selects **k** individuals of neighborhood randomly.
* **roulette(k)**: selects **k** individuals of the neighborhood with a probability proportional to their fitness.
* **with_probability(p, k)**: selects  **k** individuals of neighborhood with a fixed probability **p**.
* **filter(predicate)**: iterates over the individuals of the neighborhood, returning the individuals where the **predicate** returns truthy for. The predicate is invoked with an individual as an argument.

Selections can also be pruned:

```python
sw.select(
    sw.limit(
        sw.order(sw.all(), key="fit", reverse=True), #sorts by fitness value in ascending order
        10 #limits the size of the results to 10
    ) 
)
```


#### Update method

The selected individuals should engage in an update operation where candidate solutions are generated:

```python
sw.select(sw.all()).update(**kwargs)
```

Here, every key from the dictionary **kwargs** represents a helper variable to aid the solution calculation except for **pos**, which is required and represents the new candidate solution to evaluate. On the other hand, every value from the dictionary represents a function that receives the [UpdateContext](#updatecontext) as a parameter and returns a value that can be further used in **pos** calculation, usually one of the following: [Reference](#reference), [References](#references), or **List[float]**).

Here is an example of usage:

```python
sw.select(sw.all()).update(
    gbest=sw.swarm.best(),
    pbest=sw.agent.best(),
    velocity=lambda ctx: ctx.param("chi") * (
      ctx.agent.delta
      + ctx.param("c1") * ctx.random.rand() * (ctx.get("pbest") - ctx.agent.pos)
      + ctx.param("c2") * ctx.random.rand() * (ctx.get("gbest") - ctx.agent.pos)
    ),
    pos=lambda ctx: ctx.agent.pos + ctx.get("velocity"),
)
```

Helper methods are provided to aid helper variable and **pos** calculations:
* **sw.swarm.best(k=None)**: returns **k** individuals of the neighborhood with the best fitness value.
* **sw.swarm.worst(k=None)**: returns **k** individuals of the neighborhood with the worst fitness value.
* **sw.swarm.all()**: returns all individuals of the neighborhood.
* **sw.swarm.random_pos()**: returns a random solution within the bounds of the optimization problem.
* **sw.swarm.rand_to_best(f=.5)**: returns an array representing the combination of the solution of the best and a randomly selected individual.
* **sw.swarm.current_to_best(f=.5)**: returns an array representing the combination of the solution of the best and the current individual.
* **sw.swarm.pick_random(k=None, replace=False, unique=False)**: picks **k**  individuals from the population randomly. If **unique=True**, Swarmist will ensure the uniqueness of the selection across the update method.
* **sw.swarm.pick_roulette(size=None, replace=False, unique=False**): picks **k** individuals from the population with a probability proportional to their fitness.
* **sw.agent.best()**: returns the agent's best found solution.
* **sw.agent.pos()**: returns the agent current position/solution.
* **sw.agent.fit()**: returns the agent fitness.
* **sw.agent.index()**: returns the index of the agent relative to the population
* **sw.agent.ndims()**: returns the dimensionality of the problem.
* **sw.agent.delta()**: returns the size of the last step taken by the agent, i.e., the difference between the current and previous solutions.
* **sw.agent.trials()**: returns the number of trials the individual has performed without improving its fitness.
* **sw.agent.improved()**: returns **True**  if the current solution represents an improvement in fitness compared to the last one.

These functions returns another function that should be invoked with the [UpdateContext](#updatecontext) as parameter.

#### Recombination

The candidate solution can be recombined with the current solution:

```python
sw.select(...).update(
    ...
    pos=...,
).recombinant(sw.recombination.binomial(cr_probability=.5))
```

The following recombination methods are provided:

* **sw.recombination.replace_all()**: completly replaces the current solution with the candidate one.
* **sw.recombination.binomial(cr_probability=0.6)**: based on a predefined probability, dimensions will be selected randomly and updated with the candidate solution.
* **sw.recombination.exponential(cr_probability=0.6)**: starting with a randomly chosen index of the set of dimensions, adjacent indices are selected and updated with the new solution until we fail a probability roll.
* **sw.recombination.k_with_probability(k, probability=0.25)**: *similar to the binomial method. However,
a maximum of **k** dimensions are updated.
* **sw.recombination.k_random(k=1)**: a fixed number of dimensions are updated randomly.

Additionally, custom recombination methods can be provided. Any function that receives as parameters [UpdateContext](#updatecontext) and the candidate solution (**List[float]) returning the final solution (**List[float]**) can be used.

#### Candidate solution acceptance criteria

Acceptance criteria can be defined after the candidate solution definition (**pos**). For instance, we may want to accept the candidate solution only if it represents an improvement in terms of fitness value:

```python
sw.select(...).update(
    ...
    pos=...,
).recombinant(
    ...
).where(lambda a: a.improved == True)
```

Any function that receives the [agent](#agent) as a parameter can be used. The candidate solution will only be accepted as the agent's current solution (position) when the function returns **True**.

## Termination criteria

The stop conditions for the search process can be especified using the following method:

```python
sw.until(
    fit=0.0, 
    max_evals=10000, 
    max_gen=1000 
)
```

The **fit** parameter defines the minimum or maximum fitness value that should be achieved before termination, **max_evals** and **max_gen** define the allowed maximum number of evaluations and generations, respectively. The search process will stop if one of the limits defined by these parameters is achieved. In addition, at least one of these parameters must be specified. 

## Core classes

### Bounds

The bounds of the search space at a given index of the candidate solution:

* **min**: the lower bound
* **max**: the upper bound

### Agent

The individual object:
* **index**: the best solution found by the individual.
* **ndims**: the dimensionality of the solution.
* **delta**: the size of the last step taken by the agent, i.e., the difference between the current and previous solutions.
* **pos**:  the current position/solution of the individual.
* **best**: the individual's best found solution.
* **fit**: the individual current fitness.
* **trials**:  the number of trials the individual has performed without improving its fitness.
* **improved**: **True** if the current solution represents an improvement in fitness compared to the last one.
  
### Reference

Reference represents an object with the individual and additional helper methods:

* **agent**: the individual currently being evaluated.
* **is_better(other)**: compare the individual with another one and returns **True** if the individual has better fitness value.
* **get(key='best')**: gets a solution in the individual properties or generates a new position using the agent properties if key is a function that receives the agent as the parameter.
* **add(other, key='best')**: using another individual or array, performs addition using a given property passed as key.
* **subtract(other, key='best')**: using another individual or array, performs subtraction using a given property passed as key.
* **multiply(other, key='best')**: using another individual or array, performs multiplication using a given property passed as key.
* **divide(other, key='best')**: using another individual or array, performs division using a given property passed as key.
* **power(other, key='best')**: raises to the power using a given property passed as key.
* **modulus(other, key='best')**: performs the modulus operator.

### References

References represent an object with information about a group of individuals:

* **refs**: the list of individuals.
* **of(agents)**: create a References object using a list of individuals.
* **all()**: gets the list of individuals that compose the group.
* **indices()**: returns the indices of the individuals referenced.
* **pop()**: removes the last individual of the group.
* **reduce(acc, init_val)**: computes a single result for the collection elements using the **init_val** parameter as the result aggregator.
* **sum(key='best')**: computes the sum of the values of the key property in the list of individuals of the group.
* **avg(weights=None, key='best')**: computes the average of the values of the key property in the list of individuals of the group.
* **min(key='fit')**: computes the minimum value of the key property in the list of individuals of the group.
* **max(key='fit')**: computes the maximum value of the key property in the list of individuals in the group.
* **size()**: returns the number of individuals in the group.


### UpdateContext

UpdateContext represents the context of the update operation. It has the following properties and methods:

* **agent**: the context agent that should be updated.
* **random**: the random number generator context.
* **param(name)**: gets the value of a given parameter by name.
* **get(name)**: gets the value of a given helper variable by name.

The random number generator context generates random values with the same dimensionality and within the boundary of the objective function. It has the following properties:

* **uniform()**: generates a random vector using the uniform distribution.
* **normal(loc=0.0, scale=1.0)**: generates a random vector using the normal distribution.
* **lognormal(loc=0.0, scale=1.0)**: generates a random vector using the lognormal distribution.
* **skewnormal(shape=0.0, loc=0.0, scale=1.0)**: generates a random vector using the skewed normal distribution.
* **weibull(shape=1.0)**: generates a random vector using the weibull distribution.
* **cauchy(loc = 0.0, scale=1.0)**: generates a random vector using the cauchy distribution.
* **levy(loc=0.0, scale=1.0)**: generates a random vector using the levy distribution.
* **beta(alpha=2.0, beta=2.0)**: generates a random vector using the beta distribution.
* **exponential(scale=1.0)**: generates a random vector using the exponential distribution.
* **rayleigh(scale=1.0)**: generates a random vector using the rayleigh distribution.

### Search context

The search context has the following properties:

* **ndims**: the dimensionality of the problem.
* **bounds**: the [bounds](#bounds) of the problem.
* **curr_gen**: the current generation of the search process.
* **max_gen**: the maximum generation of the search process.
* **curr_fit**: the current best fitness value found.
* **min_fit**:  the best fit found so far.
* **curr_eval**: the number of evaluations made so far.
* **max_evals**: the maximum number of evaluations allowed.
* **population_size**: the population size.
