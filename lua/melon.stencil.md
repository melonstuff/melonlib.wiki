**melon.stencil**
<hr>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_stencil.lua#L23">![link](./images/link.png)</a>   

Stencil helpers  
<a href="https://github.com/melonstuff/melonlib/wiki/melon">melon</a>  
  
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
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_stencil.lua#L59">![link](./images/link.png)</a>   
<code>melon.stencil.Cut()</code>  

Tells the stencil to start cutting  
</details>  
  
<details open>  
<summary><h2>melon.stencil.Deny</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_stencil.lua#L72">![link](./images/link.png)</a>   
<code>melon.stencil.Deny()</code>  

Tells the stencil to start cutting but flip it, deny everything thats drawn!  
</details>  
  
<details open>  
<summary><h2>melon.stencil.End</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_stencil.lua#L85">![link](./images/link.png)</a>   
<code>melon.stencil.End()</code>  

Ends the cutout  
</details>  
  
<details open>  
<summary><h2>melon.stencil.Start</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_stencil.lua#L31">![link](./images/link.png)</a>   
<code>melon.stencil.Start()</code>  

Starts the cutout  
</details>  
  
