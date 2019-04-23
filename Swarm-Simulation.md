# 1. Description

A swarm simulator is an application that lets developers and engineers to test if robots that are supposed to work together in a swarm. This software can be useful because not every robot has to be flashed and booted. Furthermore there is no physical danger to the environment and surroundings. Also situations that are hard to test in the real world, can be simulated with relative ease.

***
# 2. Interface description
TBD. Probably a (mock)bus eventually. 

***

# 3. Research

## What is a swarm simulator?

A swarm simulator is an application that lets developers and engineers to test if robots that are supposed to work together in a swarm. This software can be useful because not every robot has to be flashed and booted. Furthermore there is no physical danger to the environment and surroundings. Also situations that are hard to test in the real world, can be simulated with relative ease.

[Research document](https://docs.google.com/document/d/1dbKicPkC0tiipK1q27jlsxN1xumJGV-yr-FGYnInUYc/edit?usp=sharing)

***

# 4. Development log

Currently only real research has been done to what a swarm simulator is, in the direction the PO thought of. This vision about the module has changed. While Brian van der Bijl was PO the decision is made to start with a simple pygame that displays a topdown view of a flat terrain. The robots can move inside the terrain. The movement should be done according to the interface the moving platform uses. Everything that is rendered can be a simple pictogram.