## Graph
All Graphire components and hooks must be placed inside the `<Graph>` wrapper, which determines the context of the graph. 

```jsx
import { Graph } from 'graphire'
<Graph>  
  {/* Nodes, links, and layouts go here. */}
</Graph>
```
#### `<Graph/>`

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `dim` | `number` | `2` | Can be `2` or `3` - used by layouts to determine if simulation must run in 3D or 2D. |

<br/>


## Hooks

### `useNode`
The `useNode` hook is used to define a node. Every time that the node position is updated, either by the layout or manually by using the `api`, the hook function will be called providing the new `position` and the `node` data. The `node` data will contain all `params` you provided, and additional parameters handled by layouts (e.g. the velocities of the nodes `vx`, `vy`, `vz` if you are using `<LayoutForce/>`). 
```jsx 
const api = useNode((position, node) => {
  const [x, y, z] = position
  // Called when a node position is updated by the layout or api.
}, params)
```

#### `params`
The following optional `params` can be provided/updated:
| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `uid` | `number` | `undefined` | Unique id to refer to this node, primarily by the `useLink` hook.  |
| `x`,`y`,`z` | `number`,`number`,`number` | `0`,`0`,`0` | The position of the node. |
| `fx`,`fy`,`fz` | `number`,`number`,`number` | `undefined`,`undefined`,`undefined` | The fixed position of the node (e.g. to override the simulation to fix/drag node). |
| `vx`,`vy`,`vz` | `number`,`number`,`number` | `0`,`0`,`0` | (Only with `<LayoutForce/>`) velocities of the node. |
| `radius` | `number` | `1.0` | (Only with `<ForceCollide/>`) collision radius of the node. |

Note that you can provide any additional parameters you want, which will be accessible from `node`, links, and layouts. 

#### `api`
If you want to update the node position without having to re-render the value (e.g. while dragging a node), you can use the optional node `api`. 
```jsx 
api.set(params) // Set any node params.
// e.g. 
api.set({ x, y, z }) // To set the node position manually.
```


### `useLink`
...





