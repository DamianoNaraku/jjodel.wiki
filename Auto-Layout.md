The auto-layouting feature can be accessed on style editor while selecting a graph (click an empty spot on it)
It might be desired to disable the Grid usage for the duration of the simulation.

![image-al](https://drive.google.com/uc?id=1Odi7-Sp3MMVyAbU0-bXTntHILfu-U7G0)
It starts off and without visible options, once enabled it will display a set of options:

1Odi7-Sp3MMVyAbU0-bXTntHILfu-U7G0
1QgLmQODrcRqRJGHZgi8sM2jhRkGy6JxQ
19t2UDvBJvQQQIM74gJ6MESY9iH38K5Sa


![image-al-on](https://drive.google.com/uc?id=1QgLmQODrcRqRJGHZgi8sM2jhRkGy6JxQ)
This feature relies on vis-network using his physic simulation parameters, [here is the documentation](https://visjs.github.io/vis-network/docs/network/physics.html)
The layouting is dynamic and the user can interact with it by moving vertex as suggesting an optimal layouting.
The "stabilize" button will force the simulation to reach a stable point after a set amount of physical simulation iterations, but the simulation is still enabled and the user can break the stable situation by interacting with the graph or his vertices.
It is possible to manually esclude or include some vertex from the simulation.
Excluded vertices will stand still and might overlap with the vertex inside the simulation.

![image-al-vertex](https://drive.google.com/uc?id=19t2UDvBJvQQQIM74gJ6MESY9iH38K5Sa)