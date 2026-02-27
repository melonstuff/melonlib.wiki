**melon.panels**
<hr>
   
[![client](./images/client.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_vgui.lua#L10)   

Misc panel helpers  
[melon](https://github.com/melonstuff/melonlib/wiki/melon)  
# Functions  
<details open>  
<summary><h2>melon.panels.DebugLine</h2></summary>
   
[![client](./images/client.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_vgui.lua#L67)   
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
   
[![client](./images/client.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_vgui.lua#L22)   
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
  
