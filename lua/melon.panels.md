**melon.panels**
<hr>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_vgui.lua#L10">![link](./images/link.png)</a>   

Misc panel helpers  
<a href="https://github.com/melonstuff/melonlib/wiki/melon">melon</a>  
# Functions  
<details open>  
<summary><h2>melon.panels.DebugLine</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_vgui.lua#L67">![link](./images/link.png)</a>   
<code>melon.panels.DebugLine(x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number), p?: [Panel](https://wiki.facepunch.com/gmod/Panel), id?: [string](https://wiki.facepunch.com/gmod/string))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | x | [number](https://wiki.facepunch.com/gmod/number) | X Coord to put the line at |   
| 2 | y | [number](https://wiki.facepunch.com/gmod/number) | Y Coord to put the line at |   
| 3 | p? | [Panel](https://wiki.facepunch.com/gmod/Panel) | Panel this line is relative to |   
| 4 | id? | [string](https://wiki.facepunch.com/gmod/string) | String to render next to this line |   

</details>  

Creates a line rendered on screen until the next melon.Debug call  
</details>  
  
<details open>  
<summary><h2>melon.panels.DebugPaint</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_vgui.lua#L22">![link](./images/link.png)</a>   
<code>melon.panels.DebugPaint([Panel](https://wiki.facepunch.com/gmod/Panel), w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | Panel | [Panel](https://wiki.facepunch.com/gmod/Panel) | Panel to render on |   
| 2 | w | [number](https://wiki.facepunch.com/gmod/number) | Width of the panel |   
| 3 | h | [number](https://wiki.facepunch.com/gmod/number) | Height of the panel |   

</details>  

Render a panel with some useful information about it  
</details>  
  
