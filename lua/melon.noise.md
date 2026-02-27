**melon.noise**
<hr>
   
[![client](./images/client.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_noise.lua#L9)   

Handles noise generation and materials  
[melon](https://github.com/melonstuff/melonlib/wiki/melon)  
# Functions  
<details open>  
<summary><h2>melon.noise.Draw</h2></summary>
   
[![client](./images/client.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_noise.lua#L48)   
<code>melon.noise.Draw(x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number), w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number), xoff: [number](https://wiki.facepunch.com/gmod/number), yoff: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | x | [number](https://wiki.facepunch.com/gmod/number) | X Coord |   
| 2 | y | [number](https://wiki.facepunch.com/gmod/number) | Y Coord |   
| 3 | w | [number](https://wiki.facepunch.com/gmod/number) | Width |   
| 4 | h | [number](https://wiki.facepunch.com/gmod/number) | Height |   
| 5 | xoff | [number](https://wiki.facepunch.com/gmod/number) | X Offset |   
| 6 | yoff | [number](https://wiki.facepunch.com/gmod/number) | Y Offset |   

</details>  

Draws the noise material with the given offsets  
</details>  
  
<details open>  
<summary><h2>melon.noise.DrawRandomPixel</h2></summary>
   
[![client](./images/client.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_noise.lua#L60) ![internal](./images/internal.png)   
<code>melon.noise.DrawRandomPixel()</code>  

Adds a pixel to the material  
</details>  
  
<details open>  
<summary><h2>melon.noise.GetMaterial</h2></summary>
   
[![client](./images/client.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_noise.lua#L32)   
<code>melon.noise.GetMaterial() -> [IMaterial](https://wiki.facepunch.com/gmod/IMaterial)</code>  
<details><summary>Argument and Return information</summary>
  
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | noise | [IMaterial](https://wiki.facepunch.com/gmod/IMaterial) | The Noise Material |   

</details>  

Gets the noise material generated  
</details>  
  
