Swarmist is a Domain Specific Language (DSL) for building metaheuristic algorithms to solve continuous optimization problems over real domains. 

## Why swarmist

Many metaheuristics draw inspiration from natural systems, usually relying on metaphors to describe their inner workings. This often makes it challenging to reproduce the algorithms and replicate their results.
Swarmist aims to provide a unified and intuitive framework for researchers and practitioners to develop, analyze, combine, and systematically compare different metaheuristics. 

## Getting started

To begin, make sure you have Python 3.10 or newer installed on your system. You can then install Swarmist using pip:

```
pip install swarmist
```

To access Swarmist, import it in your Python code like this:

```python
import swarmist as sw
```

Although not necessary, for better readability, shorten the imported name to sw. 

In Swarmist, metaheuristics can be specified using an API and a custom language we refer to as SDL (Swarmist Domain Language). The API represents the internal DSL, while the SDL represents the external one.

In optimization problems, we have a space of possible solutions, i.e., the search space. This space is defined by an objective function that we want to maximize or minimize. A metaheuristic algorithm is used to search for the best solution, i.e., the search strategy. This algorithm interactively explores/exploits the search space until it finds the best possible solution until the termination criteria are met.

To perform a search operation in Swarmist, the search space, search strategy, and termination criteria must be provided.

### Using the API

The API provides a set of functions that facilitates the building of metaheuristics in a Python environment. At an higher level, with the API, the search operation can be performed using the following:

```python
sw.search(
    sw.{minimize|maximize}({objetive function}, Bounds(min=[upper bounds], max=[lower bounds]), {dimensions}), 
    sw.until({termination criteria}), 
    sw.using({search strategy})
)
```

Below is an example of the usage of the API to build the Particle Swarm Optimization (PSO) algorithm to solve the sphere function:

```python
import swarmist as sw

st = sw.strategy()
st.param("c1", value=2.05)
st.param("c2", value=2.05)
st.param("chi", value=0.729)
st.init(sw.init.random(), size=40)
st.pipeline(
    sw.select(sw.all())
    .update(
        gbest=sw.swarm.best(),
        pbest=sw.agent.best(),
        velocity=lambda ctx: ctx.param("chi")
        * (
            ctx.agent.delta
            + ctx.param("c1") * ctx.random.rand() * (ctx.get("pbest") - ctx.agent.pos)
            + ctx.param("c2") * ctx.random.rand() * (ctx.get("gbest") - ctx.agent.pos)
        ),
        pos=lambda ctx: ctx.agent.pos + ctx.get("velocity"),
    )
    .recombinant(sw.recombination.replace_all()),
)
problem, bounds = sw.benchmark.sphere()
res = sw.search(
    sw.minimize(problem, bounds, dimensions=20), 
    sw.until(max_gen=1000), 
    sw.using(st),
)
print(res.best[-1])

```

For more in-depth information, refer to the [API Guide](https://github.com/kafm/swarmist/wiki/API-Guide).

### Using SDL

SDL is a language designed to facilitate the process of building metaheuristic algorithms.  At an higher level, with SDL, the search operation can be performed using the following:

```python
sw.sdl.execute({sdl statement})
```
With relatively small lines of code, metaheuristics can be expressed in an easy-to-understand syntax. For instance, to solve the sphere function using the PSO algorithm, the following sdl can be applied: 

```sdl
SEARCH(
    VAR X SIZE(20) BOUNDED BY (-5.12, 5.12) 
    MINIMIZE SUM(X ** 2)
)
USING (
    PARAM C1 = 2.05
    PARAM C2 = 2.05
    PARAM CHI = 0.7298
    POPULATION SIZE(40) INIT RANDOM_UNIFORM()
    SELECT ALL (
        UPDATE (
            VELOCITY= PARAM(CHI) * (DELTA 
                + PARAM(C1) * RANDOM() * (BEST-POS)
                + PARAM(C2) * RANDOM() * (SWARM_BEST()-POS))
            POS = POS + VELOCITY
        ) 
    )
)
UNTIL (
    GENERATION = 1000
) 
```

sw.sdl.execute(sdl)

For more in-depth information, refer to the [SDL Guide](https://github.com/kafm/swarmist/wiki/SDL-Guide).

### Hybrid usage

Hybrid mode can be used as well. That is, the objective function and the search strategy can be defined in either Python or sdl:

```python
sw.search(
    sw.minimize(problem, bounds, dimensions=numDimensions),
    sw.until(max_gen=1000),
    sw.using("""
        PARAM C1 = 2.05
        PARAM C2 = 2.05
        PARAM CHI = 0.7298
        POPULATION SIZE(40) INIT RANDOM_UNIFORM()
        SELECT ALL (
           UPDATE (
               VELOCITY= PARAM(CHI) * (DELTA 
                   + PARAM(C1) * RANDOM() * (BEST-POS)
                   + PARAM(C2) * RANDOM() * (SWARM_BEST()-POS))
               POS = POS + VELOCITY
           ) 
        )
    """)
)
```
