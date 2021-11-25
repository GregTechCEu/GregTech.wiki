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

**color**: _`color(int color)`_
Set the Color of this Material. Defaults to 0xFFFFFF unless `colorAverage()`.

**colorAverage**: _`colorAverage(int color)`_
Color will be a weighted average of the components of the Material.

**Fluid**: _`fluid(@Optional String type, @Optional boolean hasBlock)`_
Add a FluidProperty to this Material.
* type – The Material.FluidType of this Material, either "fluid" or "gas".
* hasBlock – If true, create a Fluid Block for this Material.

**plasma**: _`plasma()`_ 
Add a PlasmaProperty to this Material.
* type – The Material.FluidType of this Material, either "fluid" or "gas".
* hasBlock – If true, create a Fluid Block for this Material.

**dust**: _`dust(@Optional int harvestLevel, @Optional int burnTime)`_ 
Add a DustProperty to this Material.
* harvestLevel – The Harvest Level of this block for Mining. If this Material also has a ToolProperty, this value will also be used to determine the tool's Mining Level.
* burnTime – The Burn Time (in ticks) of this Material as a Furnace Fuel.

**ingot**: _`ingot(@Optional int harvestLevel, @Optional int burnTime)`_ 
Add an IngotProperty to this Material.
* harvestLevel – The Harvest Level of this block for Mining. If this Material also has a ToolProperty, this value will also be used to determine the tool's Mining level. If this Material already had a Harvest Level defined, it will be overridden.
* burnTime – The Burn Time (in ticks) of this Material as a Furnace Fuel. If this Material already had a Burn Time defined, it will be overridden.

**gem**: _`gem(@Optional int harvestLevel, @Optional int burnTime)`_ 
Add a GemProperty to this Material.
* harvestLevel – The Harvest Level of this block for Mining. If this Material also has a ToolProperty, this value will also be used to determine the tool's Mining level. If this Material already had a Harvest Level defined, it will be overridden.
* burnTime – The Burn Time (in ticks) of this Material as a Furnace Fuel. If this Material already had a Burn Time defined, it will be overridden.

```javascript
import mods.gregtech.material.MaterialBuilder;
import mods.gregtech.material.Material;

var myMaterial = MaterialBuilder("my_material").color(-1)
    .fluid("gas", false)
    .plasma()
    .dust()
    .ingot()
    .gem()
    .build();
```

### IconSet.
The MaterialIconSet will determine the appearance of the material. For example, the following figure shows the appearance of two ores with different Materialiconsets.





