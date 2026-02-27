**melon.stencil**
<hr>
   
[![client](./images/client.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_stencil.lua#L23)   

Stencil helpers  
[melon](https://github.com/melonstuff/melonlib/wiki/melon)  
  
```lua  
melon.stencil.Start()
   surface.SetDrawColor(255, 255, 255)
   surface.DrawTexturedRectRotated(w / 2, h / 2, w, 50, CurTime() * 10)
melon.stencil.Cut()
   draw.Text({
       text = "Some Text",
       pos = {w / 2, h / 2},
       yalign = 1,
       xalign = 1,
       font = melon.Font(60),
       color = Color(255, 0, 0)
   })
melon.stencil.End()  
```  
# Functions  
<details open>  
<summary><h2>melon.stencil.Cut</h2></summary>
   
[![client](./images/client.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_stencil.lua#L59)   
<code>melon.stencil.Cut()</code>  

Tells the stencil to start cutting  
</details>  
  
<details open>  
<summary><h2>melon.stencil.Deny</h2></summary>
   
[![client](./images/client.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_stencil.lua#L72)   
<code>melon.stencil.Deny()</code>  

Tells the stencil to start cutting but flip it, deny everything thats drawn!  
</details>  
  
<details open>  
<summary><h2>melon.stencil.End</h2></summary>
   
[![client](./images/client.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_stencil.lua#L85)   
<code>melon.stencil.End()</code>  

Ends the cutout  
</details>  
  
<details open>  
<summary><h2>melon.stencil.Start</h2></summary>
   
[![client](./images/client.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_stencil.lua#L31)   
<code>melon.stencil.Start()</code>  

Starts the cutout  
</details>  
  
