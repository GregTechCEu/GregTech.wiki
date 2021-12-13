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
Add a DustProperty to this Material. **Is automatically applied by Ingot and Gem Properties.**
* harvestLevel – The Harvest Level of this block for Mining. If this Material also has a ToolProperty, this value will also be used to determine the tool's Mining Level.
* burnTime – The Burn Time (in ticks) of this Material as a Furnace Fuel.

**ingot**: _`ingot(@Optional int harvestLevel, @Optional int burnTime)`_ 
Add an IngotProperty to this Material. **This is INCOMPATIBLE with GemProperty.**
* harvestLevel – The Harvest Level of this block for Mining. If this Material also has a ToolProperty, this value will also be used to determine the tool's Mining level. If this Material already had a Harvest Level defined, it will be overridden.
* burnTime – The Burn Time (in ticks) of this Material as a Furnace Fuel. If this Material already had a Burn Time defined, it will be overridden.

**gem**: _`gem(@Optional int harvestLevel, @Optional int burnTime)`_ 
Add a GemProperty to this Material. **This is INCOMPATIBLE with IngotProperty.**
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
Add fluid pipes of this Material.
* maxTemp – max acceptable temperature.
* throughput – **//TODO**.
* gasProof – **//TODO**.

**itemPipeProperties**: _`itemPipeProperties(int priority, float stacksPerSec)`_ 
Add item pipes of this Material.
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

_Add to material if it cannot be worked by any other means, than smashing or smelting. This is used for coated Materials_:
`"no_working"`, `"no_smashing"`, `"no_smelting"`

_Add this to your Material if you want to have its Ore Calcite heated in a Blast Furnace for more output. Already listed are: Iron, Pyrite, PigIron, WroughtIron_:
`"blast_furnace_calcite_double"`, `"blast_furnace_calcite_triple"`, `"generate_foil"`, `"generate_bolt_screw"`, `"generate_ring"`, `"generate_spring"`, `"generate_spring_small"`, `"generate_small_gear"`, `"generate_fine_wire"`, `"generate_rotor"`, `"generate_dense"`, `"generate_round"`

_If this material can be crystallized_:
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
The **Element** use to specify a material as an elemental and affects its chemical fomular. CEu basically has the periodic table, so you probably won't need it. 

**Elements.add**: _`Elements.add(long protons, long neutrons, long halfLifeSeconds, String decayTo, String name, String symbol, boolean isIsotope)`_ 
Add a new element.
* `protons` – Amount of Protons
* `neutrons` – Amount of Neutrons (I could have made mistakes with the Neutron amount calculation, please tell me if I did something wrong)
* `halfLifeSeconds` – Amount of Half Life this Material has in Seconds. -1 for stable Materials
* `decayTo` – String representing the Elements it decays to. Separated by an '&' Character
* `name` – Name of the Element
* `symbol` – Symbol of the Element

**Elements.get**: _`Elements.get(String name)`_ 
Get the element by name.

Existing elements: 

* **H**: 1, 0, -1, null, "Hydrogen", "H", false
* **D**: 1, 1, -1, "H", "Deuterium", "D", true
* **T**: 1, 2, -1, "D", "Tritium", "T", true
* **He**: 2, 2, -1, null, "Helium", "He", false
* **He3**: 2, 1, -1, "H&D", "Helium-3", "He-3", true
* **Li**: 3, 4, -1, null, "Lithium", "Li", false
* **Be**: 4, 5, -1, null, "Beryllium", "Be", false
* **B**: 5, 5, -1, null, "Boron", "B", false
* **C**: 6, 6, -1, null, "Carbon", "C", false
* **N**: 7, 7, -1, null, "Nitrogen", "N", false
* **O**: 8, 8, -1, null, "Oxygen", "O", false
* **F**: 9, 9, -1, null, "Fluorine", "F", false
* **Ne**: 10, 10, -1, null, "Neon", "Ne", false
* **Na**: 11, 11, -1, null, "Sodium", "Na", false
* **Mg**: 12, 12, -1, null, "Magnesium", "Mg", false
* **Al**: 13, 13, -1, null, "Aluminium", "Al", false
* **Si**: 14, 14, -1, null, "Silicon", "Si", false
* **P**: 15, 15, -1, null, "Phosphorus", "P", false
* **S**: 16, 16, -1, null, "Sulfur", "S", false
* **Cl**: 17, 18, -1, null, "Chlorine", "Cl", false
* **Ar**: 18, 22, -1, null, "Argon", "Ar", false
* **K**: 19, 20, -1, null, "Potassium", "K", false
* **Ca**: 20, 20, -1, null, "Calcium", "Ca", false
* **Sc**: 21, 24, -1, null, "Scandium", "Sc", false
* **Ti**: 22, 26, -1, null, "Titanium", "Ti", false
* **V**: 23, 28, -1, null, "Vanadium", "V", false
* **Cr**: 24, 28, -1, null, "Chrome", "Cr", false
* **Mn**: 25, 30, -1, null, "Manganese", "Mn", false
* **Fe**: 26, 30, -1, null, "Iron", "Fe", false
* **Co**: 27, 32, -1, null, "Cobalt", "Co", false
* **Ni**: 28, 30, -1, null, "Nickel", "Ni", false
* **Cu**: 29, 34, -1, null, "Copper", "Cu", false
* **Zn**: 30, 35, -1, null, "Zinc", "Zn", false
* **Ga**: 31, 39, -1, null, "Gallium", "Ga", false
* **Ge**: 32, 40, -1, null, "Germanium", "Ge", false
* **As**: 33, 42, -1, null, "Arsenic", "As", false
* **Se**: 34, 45, -1, null, "Selenium", "Se", false
* **Br**: 35, 45, -1, null, "Bromine", "Br", false
* **Kr**: 36, 48, -1, null, "Krypton", "Kr", false
* **Rb**: 37, 48, -1, null, "Rubidium", "Rb", false
* **Sr**: 38, 49, -1, null, "Strontium", "Sr", false
* **Y**: 39, 50, -1, null, "Yttrium", "Y", false
* **Zr**: 40, 51, -1, null, "Zirconium", "Zr", false
* **Nb**: 41, 53, -1, null, "Niobium", "Nb", false
* **Mo**: 42, 53, -1, null, "Molybdenum", "Mo", false
* **Tc**: 43, 55, -1, null, "Technetium", "Tc", false
* **Ru**: 44, 57, -1, null, "Ruthenium", "Ru", false
* **Rh**: 45, 58, -1, null, "Rhodium", "Rh", false
* **Pd**: 46, 60, -1, null, "Palladium", "Pd", false
* **Ag**: 47, 60, -1, null, "Silver", "Ag", false
* **Cd**: 48, 64, -1, null, "Cadmium", "Cd", false
* **In**: 49, 65, -1, null, "Indium", "In", false
* **Sn**: 50, 68, -1, null, "Tin", "Sn", false
* **Sb**: 51, 70, -1, null, "Antimony", "Sb", false
* **Te**: 52, 75, -1, null, "Tellurium", "Te", false
* **I**: 53, 74, -1, null, "Iodine", "I", false
* **Xe**: 54, 77, -1, null, "Xenon", "Xe", false
* **Cs**: 55, 77, -1, null, "Caesium", "Cs", false
* **Ba**: 56, 81, -1, null, "Barium", "Ba", false
* **La**: 57, 81, -1, null, "Lanthanum", "La", false
* **Ce**: 58, 82, -1, null, "Cerium", "Ce", false
* **Pr**: 59, 81, -1, null, "Praseodymium", "Pr", false
* **Nd**: 60, 84, -1, null, "Neodymium", "Nd", false
* **Pm**: 61, 83, -1, null, "Promethium", "Pm", false
* **Sm**: 62, 88, -1, null, "Samarium", "Sm", false
* **Eu**: 63, 88, -1, null, "Europium", "Eu", false
* **Gd**: 64, 93, -1, null, "Gadolinium", "Gd", false
* **Tb**: 65, 93, -1, null, "Terbium", "Tb", false
* **Dy**: 66, 96, -1, null, "Dysprosium", "Dy", false
* **Ho**: 67, 97, -1, null, "Holmium", "Ho", false
* **Er**: 68, 99, -1, null, "Erbium", "Er", false
* **Tm**: 69, 99, -1, null, "Thulium", "Tm", false
* **Yb**: 70, 103, -1, null, "Ytterbium", "Yb", false
* **Lu**: 71, 103, -1, null, "Lutetium", "Lu", false
* **Hf**: 72, 106, -1, null, "Hafnium", "Hf", false
* **Ta**: 73, 107, -1, null, "Tantalum", "Ta", false
* **W**: 74, 109, -1, null, "Tungsten", "W", false
* **Re**: 75, 111, -1, null, "Rhenium", "Re", false
* **Os**: 76, 114, -1, null, "Osmium", "Os", false
* **Ir**: 77, 115, -1, null, "Iridium", "Ir", false
* **Pt**: 78, 117, -1, null, "Platinum", "Pt", false
* **Au**: 79, 117, -1, null, "Gold", "Au", false
* **Hg**: 80, 120, -1, null, "Mercury", "Hg", false
* **Tl**: 81, 123, -1, null, "Thallium", "Tl", false
* **Pb**: 82, 125, -1, null, "Lead", "Pb", false
* **Bi**: 83, 125, -1, null, "Bismuth", "Bi", false
* **Po**: 84, 124, -1, null, "Polonium", "Po", false
* **At**: 85, 124, -1, null, "Astatine", "At", false
* **Rn**: 86, 134, -1, null, "Radon", "Rn", false
* **Fr**: 87, 134, -1, null, "Francium", "Fr", false
* **Ra**: 88, 136, -1, null, "Radium", "Ra", false
* **Ac**: 89, 136, -1, null, "Actinium", "Ac", false
* **Th**: 90, 140, -1, null, "Thorium", "Th", false
* **Pa**: 91, 138, -1, null, "Protactinium", "Pa", false
* **U**: 92, 146, -1, null, "Uranium", "U", false
* **U238**: 92, 146, -1, null, "Uranium-238", "U-238", false
* **U235**: 92, 143, -1, null, "Uranium-235", "U-235", true
* **Np**: 93, 144, -1, null, "Neptunium", "Np", false
* **Pu**: 94, 152, -1, null, "Plutonium", "Pu", false
* **Pu239**: 94, 145, -1, null, "Plutonium-239", "Pu-239", false
* **Pu241**: 94, 149, -1, null, "Plutonium-241", "Pu-241", true
* **Am**: 95, 150, -1, null, "Americium", "Am", false
* **Cm**: 96, 153, -1, null, "Curium", "Cm", false
* **Bk**: 97, 152, -1, null, "Berkelium", "Bk", false
* **Cf**: 98, 153, -1, null, "Californium", "Cf", false
* **Es**: 99, 153, -1, null, "Einsteinium", "Es", false
* **Fm**: 100, 157, -1, null, "Fermium", "Fm", false
* **Md**: 101, 157, -1, null, "Mendelevium", "Md", false
* **No**: 102, 157, -1, null, "Nobelium", "No", false
* **Lr**: 103, 159, -1, null, "Lawrencium", "Lr", false
* **Rf**: 104, 161, -1, null, "Rutherfordium", "Rf", false
* **Db**: 105, 163, -1, null, "Dubnium", "Db", false
* **Sg**: 106, 165, -1, null, "Seaborgium", "Sg", false
* **Bh**: 107, 163, -1, null, "Bohrium", "Bh", false
* **Hs**: 108, 169, -1, null, "Hassium", "Hs", false
* **Mt**: 109, 167, -1, null, "Meitnerium", "Mt", false
* **Ds**: 110, 171, -1, null, "Darmstadtium", "Ds", false
* **Rg**: 111, 169, -1, null, "Roentgenium", "Rg", false
* **Cn**: 112, 173, -1, null, "Copernicium", "Cn", false
* **Nh**: 113, 171, -1, null, "Nihonium", "Nh", false
* **Fl**: 114, 175, -1, null, "Flerovium", "Fl", false
* **Mc**: 115, 173, -1, null, "Moscovium", "Mc", false
* **Lv**: 116, 177, -1, null, "Livermorium", "Lv", false
* **Ts**: 117, 177, -1, null, "Tennessine", "Ts", false
* **Og**: 118, 176, -1, null, "Oganesson", "Og", false
* **Tr**: 119, 178, -1, null, "Tritanium", "Tr", false
* **Dr**: 120, 180, -1, null, "Duranium", "Dr", false
* **Ke**: 125, 198, -1, null, "Trinium", "Ke", false
* **Nq**: 174, 352, 140, null, "Naquadah", "Nq", true
* **Nq1**: 174, 354, 140, null, "NaquadahEnriched", "Nq+", true
* **Nq2**: 174, 348, 140, null, "Naquadria", "*Nq*", true
* **Nt**: 0, 1000, -1, null, "Neutronium", "Nt", false
* **Ad**: 750, 1000, -1, null, "Adamantium", "Ad", false
* **Vb**: 850, 900, -1, null, "Vibranium", "Vb", false
* **Tn**: 550, 670, -1, null, "Taranium", "Tn", false

**element**: _`element(String elementName)`_ 
Set the element of this Material.
* elementName - names of the element.

```
import mods.gregtech.material.MaterialBuilder;
import mods.gregtech.material.Material;
import mods.gregtech.material.Elements;

var Au = Elements.get(Au); // get an existing element.
var name = Au.name; // "Gold"
var symbol = Au.symbol; // "Au"
var protons = Au.protons // 79
var neutrons = Au.neutrons// 117
var mass = Au.mass // 196

var CEu = Elements.add(999, 999, -1, null, "GTCEu", "CEu", false); // create a new element.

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












