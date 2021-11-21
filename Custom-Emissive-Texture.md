Developers and resource pack authors can easily have emissive textures and set the bloom effect.

***

**Emissive Texture**

* For model-based blocks: Similar to CTM, you only need to set mcmeata file for the texture that you want to have the emissive effect. 
```json
{
    "ctm": {
        "ctm_version": 1,
        "gregtech": true,
        "extra": {
            "light": 15
        }
    }
}
```
`light` here represents the default level of light it emit (from 0~15). Besides, you can also set sky and block separately as what CTM does.
* For CEu machines: They mostly are overlay textures under the assets/textures/blocks/machines and assets/textures/overlay/machines. You no need to set the mcmeta file for them. Just add a new texture file for the emissive part named "XXX_emissive.png".

***

**Bloom**

* For CEu machines: You don't need to modify anything; all emissive textures have the bloom effect by default.
* For model-based blocks: You just need to add an extra line to the mcmeta file. (`"layer": "BLOOM"`)
```json
{
    "ctm": {
        "ctm_version": 1,
        "layer": "BLOOM",
        "gregtech": true,
        "extra": {
            "light": 15
        }
    }
}
```

***
**DEMO**
![model](https://user-images.githubusercontent.com/18493855/138578815-d2d4e357-8080-4d57-b8ac-61235eac8c2a.png)
![Emissive Texture](https://user-images.githubusercontent.com/18493855/138578838-b9e6a16d-e348-4fea-8ab4-8a940e1ecd0f.png)
![Bloom Effect](https://user-images.githubusercontent.com/18493855/138578853-9a2497f4-e1f5-45e9-ab64-26b5eb859139.png)
