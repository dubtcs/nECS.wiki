## Scene
The core of nECS functionality. Used to create and destroy entities, and attach and detach components from entities.

### Member functions
`Entity CreateEntity()` : Returns an unused Entity with no data attached.

`void DestroyEntity(const Entity& entity)` : Removes the entity from the register and deletes all data corresponding to it.

`template<typename T> T& Attach(const Enttiy& entity)` : Attaches a component to the entity and returns the newly created data.

## Entity
A uint32_t that links component data together.

## SceneView
A container of entities that all have a the requested components attached to them.
