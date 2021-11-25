### Firstly, you should know what is the **Material**.

Material is the basis of CEu. It defines to a substance and its properties. It usually takes the form of an **element** or a **chemical**, but it can also take the form of something weird like the **Ender Eye**.

### Secondly, it defines which properties?

The **material** specifies whether it has a **fluid** state, **plasma** state, **dust** state, etc. When it has a specific state, the CEu will register the corresponding item or fluid automatically.

### Thirdly, What else does it define?

You can actually define its colors, flag, iconSet, cableProperties, Element, formula, components and so on. Don't worry, they are not complicated, will be introduced in detail below.

***

### Create a new material.  
You can help create a Material by the **MaterialBuilder**.

_`MaterialBuilder(String materialName)`_

```javascript
import mods.gregtech.material.MaterialBuilder;
import mods.gregtech.material.Material;

var myMaterial = MaterialBuilder("my_material").build();
```

### Material Properties.  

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

**toolStats**: _`toolStats(float speed, float damage, int durability, int enchantability)`_ 
Set the stat for tools which are made from this Material.
* speed – Speed.
* damage – Attack damage.
* durability – Durability of tools.
* enchantability – Enchantability of tools.

**blastTemp**: _`blastTemp(int temp)`_ 
Blast Furnace Temperature of this Material. If below 1000K, Primitive Blast Furnace recipes will be also added. If above 1750K, a Hot Ingot and its Vacuum Freezer recipe will be also added.

If a Material with this Property has a Fluid, its temperature will be set to this if it is the default Fluid temperature.
* temp– Temperature.

**ore**: _`ore(@Optional int oreMultiplier, @Optional int byproductMultiplier, @Optional boolean emissive)`_ 
Add ore blocks of this Material.
* oreMultiplier – Crushed Ore output amount multiplier during Maceration. Default: 1 (no multiplier).
* byproductMultiplier – Byproducts output amount multiplier during Maceration. Default: 1 (no multiplier).
* emissive – Should ore block use the emissive texture. Default: false.

Emissive ore as follow:
![](https://user-images.githubusercontent.com/18493855/143446969-80de6354-ad12-4170-81f5-071d6c0bb7cd.png)

**washedIn**: _`washedIn(String materialName, @Optional int washedAmount)`_ 

**washedIn**: _`washedIn(Material material, @Optional int washedAmount)`_ 
Set washing product of this Material (must has the ore property).
* material – material.
* washedAmount – amount.

**separatedInto**: _`separatedInto(String... materialNames)`_ 

**separatedInto**: _`separatedInto(Material... materials)`_ 
Set separated products of this Material (must has the ore property).
* materials – separated materials.

**addOreByproducts**: _`addOreByproducts(String... materialNames)`_ 

**addOreByproducts**: _`addOreByproducts(Material... materials)`_ 
Set ore byproducts of this Material (must has the ore property).
* materials – separated materials.

**oreSmeltInto**: _`oreSmeltInto(String materialName)`_ 

**oreSmeltInto**: _`oreSmeltInto(Material material)`_ 
Set smelt product of this Material (must has the ore property).
* material – material.

**polarizesInto**: _`polarizesInto(String materialName)`_ 

**polarizesInto**: _`polarizesInto(Material material)`_ 
Set polarizes product of this Material (must has the ore property).
* material – material.

**arcSmeltInto**: _`arcSmeltInto(String materialName)`_ 

**arcSmeltInto**: _`arcSmeltInto(Material material)`_ 
Set arcSmelt product of this Material (must has the ore property).
* material – material.

**macerateInto**: _`macerateInto(String materialName)`_ 

**macerateInto**: _`macerateInto(Material material)`_ 
Set macerate product of this Material (must has the ore property).
* material – material.

**ingotSmeltInto**: _`ingotSmeltInto(String materialName)`_ 

**ingotSmeltInto**: _`ingotSmeltInto(Material material)`_ 
Set ingotSmelt product of this Material (must has the ore property).
* material – material.

**fluidTemp**: _`fluidTemp(int temp)`_ 
Set the temperature of the fluid of this Material (must has the fluid property).
* temp – temperature.

**cableProperties**: _`cableProperties(long voltage, int amperage, int loss, @Optional boolean isSuperCon)`_ 
Add a cables and wires of this Material.
* voltage – voltage.
* amperage – amperage.
* loss – loss.
* isSuperCon – isSuperCon.

**fluidPipeProperties**: _`fluidPipeProperties(int maxTemp, int throughput, boolean gasProof)`_ 
Add a cables and wires of this Matieral.
* maxTemp – max acceptable temperature.
* throughput – **//TODO**.
* gasProof – **//TODO**.

**itemPipeProperties**: _`itemPipeProperties(int priority, float stacksPerSec)`_ 
Add a cables and wires of this Material.
* priority – Items will try to take the path with the lowest priority.
* stacksPerSec – rate in stacks per sec.

**addDefaultEnchant**: _`addDefaultEnchant(IEnchantment enchantment)`_ 
Add Default Enchant of this Material.
* enchantment – enchantment.

```javascript
import mods.gregtech.material.MaterialBuilder;
import mods.gregtech.material.Material;
import mods.gregtech.material.MaterialRegistry;

var gold = MaterialRegistry("gold")
var copper = MaterialRegistry("copper")

var myMaterial = MaterialBuilder("my_material") // name
    .color(-1) // white
    .fluid("gas", false) // gas without block
    .dust() // has dust
    .ingot() // has ingot
    .toolStats(10, 3, 256, 21) // tool stats
    .blastTemp(1000) // EBF temperature
    .ore() // has ore blocks
    .addOreByproducts(gold, copper) // add byproducts
    .cableProperties(0, 2, 0, true) // add cables
    .build();
```

### MaterialIconSet.
The **MaterialIconSet** will determine the appearance of the material.

Available MaterialIconSet are: **"NONE", "METALLIC", "DULL", "MAGNETIC", "QUARTZ", "DIAMOND", "EMERALD", "SHINY", "ROUGH", "FINE", "SAND", "FLINT", "RUBY",  "LAPIS", "FLUID", "GAS", "LIGNITE", "OPAL", "GLASS", "WOOD", "GEM_HORIZONTAL", "GEM_VERTICAL", "PAPER", "NETHERSTAR", "BRIGHT"**.

For example, the following figure shows the appearance of two ores with different Materialiconsets.
![](https://user-images.githubusercontent.com/18493855/143435701-058dcfea-ea35-4976-a7ba-7901fa791e36.png)

**iconSet**: _`iconSet(String iconSet)`_ 
Set the MaterialIconSet of this Material. Defaults vary depending on if the Material has a: 

* `GemProperty`, it will default to **"GEM_VERTICAL"**
* `IngotProperty` or `DustProperty`, it will default to **"DULL"**
* `FluidProperty`, it will default to either **"FLUID"** or **"GAS"**, depending on the FluidType
* `PlasmaProperty`, it will default to **"FLUID"**

Default will be determined by first-found Property in this order, unless specified.

```javascript
import mods.gregtech.material.MaterialBuilder;
import mods.gregtech.material.Material;

var myMaterial = MaterialBuilder("my_material").iconSet("QUARTZ").build();
```

### Component.
The **Component** refers to compositions of the material. 
For example, the compositions of the **Sugar** are `2*Carbon`, `5*Water`, and `25*Oxygen`. That would affect its chemical formula:
![](https://user-images.githubusercontent.com/18493855/143438573-cd2e9078-744d-4861-a00c-1e9fc5ccd32a.png)

**components**: _`components(MaterialStack[] components)`_ 
Set the compositions of the material.
* components - compositions.

```javascript
import mods.gregtech.material.MaterialBuilder;
import mods.gregtech.material.Material;
import mods.gregtech.material.MaterialStack;
import mods.gregtech.material.MaterialRegistry;

var carbonMaterial = MaterialRegistry.get("carbon");
var oxygenMaterial = MaterialRegistry.get("oxygen");

val compositions as MaterialStack[] = [
        carbonMaterial * 2,
        oxygenMaterial * 3,
    ];

var myMaterial = MaterialBuilder("my_material").components(compositions).build();
```

### MaterialFlag.
The **MaterialFlag** refers to some additional features it has.
Available MaterialFlag are: 
* `"no_unification"`: Add to material to disable it's unification fully todo implement.
* `"decomposition_requires_hydrogen"`: Decomposition recipe requires hydrogen as additional input. Amount is equal to input amount.
* `"decomposition_by_electrolyzing"`: Enables electrolyzer decomposition recipe generation.
* `"decomposition_by_centrifuging"`: Enables centrifuge decomposition recipe generatio.
* `"disable_decomposition"`: Disables decomposition recipe generation for this material and all materials that has it as component.
* `"explosive"`: Add to material if it is some kind of explosive.
* `"flammable"`: Add to material if it is some kind of flammable.

_Generate a plate for this material If it's dust material, dust compressor recipe into plate will be generated If it's metal material, bending machine recipes will be generated If block is found, cutting machine recipe will be also generated_:
`"generate_plate"`, `"generate_rod"`, `"generate_frame"`, `"generate_gear"`, `"generate_long_rod"`

_This will prevent material from creating Shapeless recipes for dust to block and vice versa Also preventing extruding and alloy smelting recipes via SHAPE_EXTRUDING/MOLD_BLOCK_:
`"exclude_block_crafting_recipes"`, `"exclude_plate_compressor_recipe"`

_This will prevent material from creating Shapeless recipes for dust to block and vice versa_:
`"exclude_block_crafting_by_hand_recipes"`, `"mortar_grindable"`

_Add to material if it cannot be worked by any other means, than smashing or smelting. This is used for coated Materials._:
`"no_working"`, `"no_smashing"`, `"no_smelting"`, 

_Add this to your Material if you want to have its Ore Calcite heated in a Blast Furnace for more output. Already listed are: Iron, Pyrite, PigIron, WroughtIron._:
`"blast_furnace_calcite_double"`, `"blast_furnace_calcite_triple"`, `"generate_foil"`, `"generate_bolt_screw"`, `"generate_ring"`, `"generate_spring"`, `"generate_spring_small"`, `"generate_small_gear"`, `"generate_fine_wire"`, `"generate_rotor"`, `"generate_dense"`, `"generate_round"`

_If this material can be crystallized._:
`"crystallizable"`, `"generate_lens"`, `"high_sifter_output"`

**flags**: _`flags(String... names)`_ 
Add MaterialFlags to this Material.
* names - names of specific MaterialFlags.

```javascript
import mods.gregtech.material.MaterialBuilder;
import mods.gregtech.material.Material;

var myMaterial = MaterialBuilder("my_material").flags("generate_rod", "generate_foil").build();
```

### Element.
The **Element** useto specify a material as an elemental and affects its chemical fomular. CEu basically has the periodic table, so you probably won't need it. 

Existing elements: **That's too much!!!!!!** ~TODO~

**element**: _`element(String elementName)`_ 
Set the element of this Material.
* names - names of specific MaterialFlags.

```javascript
import mods.gregtech.material.MaterialBuilder;
import mods.gregtech.material.Material;
import mods.gregtech.material.Elements;

var CEu = Elements.add(999, 999, -1, null, "GTCEu", "CEu", false); // create a new element.
//Elements.add(long protons, long neutrons, long halfLifeSeconds, String decayTo, String name, String symbol, boolean isIsotope)

var myMaterial = MaterialBuilder("my_material").element("CEu").build(); // register my element.
```

***

### Modify existing Materials.  
You can get Materials by the **MaterialRegistry**.

**Getters:**

_`MaterialRegistry.get(String materialName)`_ get `Material` by name.

_`MaterialRegistry.getAllMaterials()`_ get `Material` List.

_`getChemicalFormula()`_ get default formula.

_`materialRGB`_ get default materialRGB.

_`radioactive`_ get default radioactive.

_`protons`_ get default protons.

_`neutrons`_ get default neutrons.

_`mass`_ get default mass.

_`averageProtons`_ get default averageProtons.

_`averageNeutrons`_ get default averageNeutrons.

_`averageMass`_ get default averageMass.

_`blastTemperature`_ get default blastTemperature.

_`camelCaseName`_ get default camelCaseName.

_`unlocalizedName`_ get default unlocalizedName.

_`localizedName`_ get default localizedName.

_`name`_ get default name.

**Setters:**

_`setFormula(String formula, @Optional boolean withFormatting)`_ Set the formula of this Material.

_`addFlags(String... names)`_ Add additional flags to this Material.

_`setMaterialRGB(int materialRGB)`_ Set the color of this Material.

_`setFormula(String formula, @Optional boolean withFormatting)`_ Set the formula of this Material.

```javascript
#loader gregtech
import mods.gregtech.material.MaterialRegistry;
import mods.gregtech.material.Material;

var gold = MaterialRegistry.get("gold");
var name = gold.name; // "gold"
var color = gold.materialRGB; // 0xFFE650
gold.setFormula("AggA"); // set formula
var formula = gold.getChemicalFormula(); // "AggA"
gold.addFlag("generate_long_rod", "generate_gear"); // add gold long rod, add gold gear
```












