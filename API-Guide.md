At an higher level the API can be used as follows:

```
import swarmist as sw

sw.search(
    search space,
    termination criteria,
    search strategy
)
```

The search space represents the optimization problem we want to maximize/minimize, the termination criteria represents the stop condition for the search process and the search strategy represents the algorithm implementation.

As an example, bellow is shown a PSO implementation using the API to solve the sphere problem:

```
st = sw.strategy()
st.param("c1", value=2.05)
st.param("c2", value=2.05)
st.param("chi", value=0.729)
st.init(sw.init.random(), size=40)
st.topology(sw.topology.gbest())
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

As shown in this example, Swarmist provides utility methods to facilitate the development of the metaheuristics. Nevertheless, any custom implementation of a higher-order function that returns a function compatible with the API definition can be used as we will see.


## Search space

## Termination criteria 

## Search strategy

### Parameter definition

### Population initialization methods

### Topology methods

### Selection methods

### ...
