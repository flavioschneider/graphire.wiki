## Layout Force 
This layout moves graph nodes and links using different forces by using different physics simulations. Each force inside the `<LayoutForce>` component is applied at every frame to change the node positions. 

### Anatomy 

```jsx
import { Graph, LayoutForce, ForceCenter, ForceDirection, ForceManyBody, ForceLink, ForceCollide } from 'graphire'

<Graph>
  <LayoutForce>
    <ForceCenter/>
    <ForceDirection/>
    <ForceManyBody/>
    <ForceLink/>
    <ForceCollide/>
  </LayoutForce>
  {/* Nodes and links here */}
</Graph>
```


### Props & API

#### `<LayoutForce>`

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `autoStart` | `boolean` | `true` | If `true` will start animating the graph as soon as it's ready. |
| `onReady` | `function` | - | Callback that provides the layout API for manual animation as soon as it's ready. |
| `alpha` | `number` | `1.0` | Amount of energy in the system at the start. |
| `alphaMin` | `number` | `0.001`| Amount of energy where the animation stops. |
| `alphaDecay` | `number` | `0.02` | Amount of energy decrease at each step. |
| `alphaTarget` | `number` | `0.0` | Amount of energy to keep in the system. |  
| `velocityDecay` | `number` | `0.6` | Node's velocity decrease multiplier at each step. |

You can control the simulation manually by setting `autoStart={false}` and then using the layout API:
```jsx
const api = useLayoutForce() // Hook based - must be used inside <LayoutForce>
// or 
<LayoutForce onReady={(api) => ... } /> // Callback based 
```
Which can then be used as follows:
```jsx 
api.start()          // To restart the simulation with alpha=1.0
api.start(alpha)     // To restart the simulation with custom alpha
api.stop()           // To stop the simulation
api.tick()           // To move one frame ahead in the simulation
api.tick(iterations) // To move `iterations` steps ahead in the simulation
```












