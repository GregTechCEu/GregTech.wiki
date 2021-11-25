### Firstly, you should know what is the **Material**.

_Material is the basis of CEu. It defines to a substance and its properties. It usually takes the form of an **element** or a **chemical**, but it can also take the form of something weird like the **Ender Eye**.

### Secondly, it defines which properties?

The **material** specifies whether it has a **fluid** state, **plasma** state, **dust** state, etc. When it has a specific state, the CEu will register the corresponding item or fluid automatically.

### Thirdly, What else does it define?

You can actually define its colors, flag, iconSet, cableProperties, Element, formula, and so on. Don't worry, they are not complicated, will be introduced in detail below.

***

### Create a new material.  
You can help create a Material by the **MaterialBuilder**.

_`MaterialBuilder(String materialName)`_

```javascript
import mods.gregtech.material.MaterialBuilder;
import mods.gregtech.material.Material;

var myMaterial = MaterialBuilder("my_material").build();
```

### Properties.  

**Fluid**: _`fluid(@Optional String type, @Optional boolean hasBlock)`_
* type – The Material.FluidType of this Material, either "fluid" or "gas".
* hasBlock – If true, create a Fluid Block for this Material.














