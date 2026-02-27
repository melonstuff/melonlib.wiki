**melon.elements**
<hr>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_draggable.lua#L10">![link](./images/link.png)</a>   

Contains all PANEL objects added by the library  
<a href="https://github.com/melonstuff/melonlib/wiki/melon">melon</a>  
# Classes  
<details open>  
<summary><h2>melon.elements.Button</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_button.lua#L11">![link](./images/link.png)</a>   

Generic unstyled button  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_button.lua#L80">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Button:Click</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_button.lua#L80">![link](./images/link.png)</a>   
<code>melon.elements.Button:Click(enum: [MOUSE_](https://wiki.facepunch.com/gmod/MOUSE), double?: [bool](https://wiki.facepunch.com/gmod/boolean))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | enum | [MOUSE_](https://wiki.facepunch.com/gmod/MOUSE) | What was the MOUSE_ enum of the click |   
| 2 | double? | [bool](https://wiki.facepunch.com/gmod/boolean) | Was this click a double click |   

</details>  

Called on any click, dont override this unless you have to  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_button.lua#L113">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Button:RightClick</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_button.lua#L113">![link](./images/link.png)</a>   
<code>melon.elements.Button:RightClick(double?: [bool](https://wiki.facepunch.com/gmod/boolean))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | double? | [bool](https://wiki.facepunch.com/gmod/boolean) | Was this click a double click |   

</details>  

Called on right click, override this.  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_button.lua#L102">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Button:LeftClick</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_button.lua#L102">![link](./images/link.png)</a>   
<code>melon.elements.Button:LeftClick(double?: [bool](https://wiki.facepunch.com/gmod/boolean))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | double? | [bool](https://wiki.facepunch.com/gmod/boolean) | Was this click a double click |   

</details>  

Called on left click, override this.  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_button.lua#L67">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Button:CanClick</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_button.lua#L67">![link](./images/link.png)</a>   
<code>melon.elements.Button:CanClick(enum: [MOUSE_](https://wiki.facepunch.com/gmod/MOUSE), double?: [bool](https://wiki.facepunch.com/gmod/boolean)) -> [bool](https://wiki.facepunch.com/gmod/boolean)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | enum | [MOUSE_](https://wiki.facepunch.com/gmod/MOUSE) | What was the MOUSE_ enum of the click |   
| 2 | double? | [bool](https://wiki.facepunch.com/gmod/boolean) | Was this click a double click |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | can_click | [bool](https://wiki.facepunch.com/gmod/boolean) | Should we fire the click event |   

</details>  

Override this to determine whether or not to fire click events  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_button.lua#L125">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Button:OtherClick</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_button.lua#L125">![link](./images/link.png)</a>   
<code>melon.elements.Button:OtherClick(enum: [MOUSE_](https://wiki.facepunch.com/gmod/MOUSE), double?: [bool](https://wiki.facepunch.com/gmod/boolean))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | enum | [MOUSE_](https://wiki.facepunch.com/gmod/MOUSE) | What was the MOUSE_ enum of the click |   
| 2 | double? | [bool](https://wiki.facepunch.com/gmod/boolean) | Was this click a double click |   

</details>  

Called on any click that isnt right or left.  
</details>  
</details>  
  
<details open>  
<summary><h2>melon.elements.Draggable</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_draggable.lua#L32">![link](./images/link.png)</a>   

Draggable Panel object  
  
```lua  
local p = vgui.Create("DPanel")
p:SetSize(400, 400)
p:Center()
p:MakePopup()
p.drag = vgui.Create("Melon:Draggable", p)
p.drag:SetSize(200, 200)
p.drag:Center()
p.drag:SetAreaOf(p)  
```  
  
```lua  
local p = vgui.Create("DPanel")
p:SetSize(400, 400)
p:Center()
p:MakePopup()
p.drag = vgui.Create("Melon:Draggable", p)
p.drag:SetSize(200, 200)
p.drag:Center()
p.drag:SetAreaOf(p)  
```  
#### Accessors  
All of these values have `Set*`/`Get*` methods for them. They can also be indexed by their name, `object.*`  
| Name | Type | Comment |   
| --- | --- | --- |   
| AreaOf | [panel](https://wiki.facepunch.com/gmod/Panel) | Panel to drag when dragging this panel, think a topbar of a frame |   
| Bounded | [panel](https://wiki.facepunch.com/gmod/Panel) | Panel to limit the draggable area to, you can also pass true for the parent or false to disable |   
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_draggable.lua#L113">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Draggable:EndDragging</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_draggable.lua#L113">![link](./images/link.png)</a>   
<code>melon.elements.Draggable:EndDragging()</code>  

Called when the panel stops being dragged, remember to invalidlink(SetCursor)  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_draggable.lua#L103">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Draggable:StartDragging</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_draggable.lua#L103">![link](./images/link.png)</a>   
<code>melon.elements.Draggable:StartDragging()</code>  

Called when the panel starts being dragged, remember to invalidlink(SetCursor)  
</details>  
</details>  
  
<details open>  
<summary><h2>melon.elements.Mask</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_mask.lua#L11">![link](./images/link.png)</a>   

A basepanel thats children render adheres to a mask  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_mask.lua#L63">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Mask:Mask</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_mask.lua#L63">![link](./images/link.png)</a>   
<code>melon.elements.Mask:Mask(w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | w | [number](https://wiki.facepunch.com/gmod/number) | Width of the panel |   
| 2 | h | [number](https://wiki.facepunch.com/gmod/number) | Height of the panel |   

</details>  

Called once per frame to determine the mask of the panel, override this  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_mask.lua#L47">![link](./images/link.png)</a> ![internal](./images/internal.png) <details open>  
<summary><h2>melon.elements.Mask:PaintMaskRelative</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_mask.lua#L47">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.elements.Mask:PaintMaskRelative()</code>  

Paints the mask texture relative to the given panel  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_mask.lua#L129">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Mask:DoMask</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_mask.lua#L129">![link](./images/link.png)</a>   
<code>melon.elements.Mask:DoMask(pnl: [Panel](https://wiki.facepunch.com/gmod/Panel), w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | pnl | [Panel](https://wiki.facepunch.com/gmod/Panel) | Panel were rendering the mask of |   
| 2 | w | [number](https://wiki.facepunch.com/gmod/number) | Width of the panel |   
| 3 | h | [number](https://wiki.facepunch.com/gmod/number) | Height of the panel |   

</details>  
Called when a mask render has been requested
Override this if you wish to modify anything about how the mask is rendered, or use stacked masks
Remember, call pnl.OldPaint and self:PaintMaskRelative  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_mask.lua#L80">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Mask:MakeMask</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_mask.lua#L80">![link](./images/link.png)</a>   
<code>melon.elements.Mask:MakeMask(panel: [panel](https://wiki.facepunch.com/gmod/Panel))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | panel | [panel](https://wiki.facepunch.com/gmod/Panel) | Panel to add to this mask |   

</details>  
Adds a panel to this mask, must be called with no arguments in Init after child initialization
And this must be called on all children when added
IMPORTANT, This function overrides Paint and OnChildAdded  
</details>  
</details>  
  
<details open>  
<summary><h2>melon.elements.Resizable</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_resizeable.lua#L20">![link](./images/link.png)</a>   

Resizable Panel object  
  
```lua  
local p = vgui.Create("Melon:Resizable")
p:SetSize(400, 400)
p:Center()
p:MakePopup()
p:SetMaxSize(600, 600)
p:SetMinSize(200, 200)  
```  
  
```lua  
local p = vgui.Create("Melon:Resizable")
p:SetSize(400, 400)
p:Center()
p:MakePopup()
p:SetMaxSize(600, 600)
p:SetMinSize(200, 200)  
```  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_resizeable.lua#L38">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Resizable:SetMaxSize</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_resizeable.lua#L38">![link](./images/link.png)</a>   
<code>melon.elements.Resizable:SetMaxSize(w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | w | [number](https://wiki.facepunch.com/gmod/number) | Width of the max size |   
| 2 | h | [number](https://wiki.facepunch.com/gmod/number) | Height of the max size |   

</details>  

Sets the maximum size for the panel to be resizable to  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_resizeable.lua#L140">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Resizable:StartDragging</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_resizeable.lua#L140">![link](./images/link.png)</a>   
<code>melon.elements.Resizable:StartDragging()</code>  

Called when the panel starts being resized, remember to invalidlink(SetCursor)  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_resizeable.lua#L80">![link](./images/link.png)</a> ![internal](./images/internal.png) <details open>  
<summary><h2>melon.elements.Resizable:WithinDragRegion</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_resizeable.lua#L80">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.elements.Resizable:WithinDragRegion(x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number)) -> [bool](https://wiki.facepunch.com/gmod/boolean)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | x | [number](https://wiki.facepunch.com/gmod/number) | X to check |   
| 2 | y | [number](https://wiki.facepunch.com/gmod/number) | Y to check |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | is | [bool](https://wiki.facepunch.com/gmod/boolean) | Is it within the draggable region |   

</details>  

Check if a coord is within the drag region  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L185">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Resizable:AnimDone</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L185">![link](./images/link.png)</a>   
<code>melon.elements.Resizable:AnimDone()</code>  

Called when the animation is done, if you replace Paint you need to call this by hand  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_resizeable.lua#L64">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Resizable:SetDragSize</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_resizeable.lua#L64">![link](./images/link.png)</a>   
<code>melon.elements.Resizable:SetDragSize(size: [number](https://wiki.facepunch.com/gmod/number), pad: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | size | [number](https://wiki.facepunch.com/gmod/number) | Size of the draggable area |   
| 2 | pad | [number](https://wiki.facepunch.com/gmod/number) | Padding from the edge of the draggable area |   

</details>  

Sets the draggable corner size and padding  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L196">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Resizable:OnTabChanged</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L196">![link](./images/link.png)</a>   
<code>melon.elements.Resizable:OnTabChanged(new: [panel](https://wiki.facepunch.com/gmod/Panel), old: [panel](https://wiki.facepunch.com/gmod/Panel))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | new | [panel](https://wiki.facepunch.com/gmod/Panel) | New tab panel |   
| 2 | old | [panel](https://wiki.facepunch.com/gmod/Panel) | Old tab panel |   

</details>  

Called when the tab is changed  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_resizeable.lua#L150">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Resizable:EndDragging</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_resizeable.lua#L150">![link](./images/link.png)</a>   
<code>melon.elements.Resizable:EndDragging()</code>  

Called when the panel stops being resized, remember to invalidlink(SetCursor)  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_resizeable.lua#L51">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Resizable:SetMinSize</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_resizeable.lua#L51">![link](./images/link.png)</a>   
<code>melon.elements.Resizable:SetMinSize(w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | w | [number](https://wiki.facepunch.com/gmod/number) | Width of the min size |   
| 2 | h | [number](https://wiki.facepunch.com/gmod/number) | Height of the min size |   

</details>  

Sets the minimum size for the panel to be resizable to  
</details>  
</details>  
  
<details open>  
<summary><h2>melon.elements.ScrollBar</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/scroller/cl_scrollbar.lua#L18">![link](./images/link.png)</a>   

Scrollbar for ScrollPanels, handles the actual scrolling logic  
#### Accessors  
All of these values have `Set*`/`Get*` methods for them. They can also be indexed by their name, `object.*`  
| Name | Type | Comment |   
| --- | --- | --- |   
| ScrollAmount | [number](https://wiki.facepunch.com/gmod/number) | Current scroll pos in pixels |   
| Canvas | [Panel](https://wiki.facepunch.com/gmod/Panel) | Current canvas panel |   
| Horizontal | [boolean](https://wiki.facepunch.com/gmod/boolean) | Is the scrollbar horizontal |   
| OverflowAmount | [number](https://wiki.facepunch.com/gmod/number) | How much is the scrollbar currently overflowing, negative if up |   
| iRealScrollAmount | [number](https://wiki.facepunch.com/gmod/number) | Internal, current real scroll position, interpolated |   
| iGrabbed | [table](https://wiki.facepunch.com/gmod/table) | Internal, grab data |   
| iGripColor | [Color](https://wiki.facepunch.com/gmod/Color) | Internal, grip color |   
| iPanning | [boolean](https://wiki.facepunch.com/gmod/boolean) | Internal, are we panning |   
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/scroller/cl_scrollbar.lua#L241">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.ScrollBar:GetDomain</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/scroller/cl_scrollbar.lua#L241">![link](./images/link.png)</a>   
<code>melon.elements.ScrollBar:GetDomain() -> [number](https://wiki.facepunch.com/gmod/number)</code>  
<details><summary>Argument and Return information</summary>
  
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | num | [number](https://wiki.facepunch.com/gmod/number) | The domain |   

</details>  

Returns the "Domain", the actual scrollable area of the canvas, so (canvas_size - parent_size)  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/scroller/cl_scrollbar.lua#L223">![link](./images/link.png)</a> ![internal](./images/internal.png) <details open>  
<summary><h2>melon.elements.ScrollBar:Grab</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/scroller/cl_scrollbar.lua#L223">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.elements.ScrollBar:Grab()</code>  

Initiates grip grabbing  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/scroller/cl_scrollbar.lua#L192">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.ScrollBar:ScrollTo</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/scroller/cl_scrollbar.lua#L192">![link](./images/link.png)</a>   
<code>melon.elements.ScrollBar:ScrollTo(pos: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | pos | [number](https://wiki.facepunch.com/gmod/number) | Position to scroll to |   

</details>  

Scrolls to the given coordinate, if horizontal than X, if vertical than Y  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/scroller/cl_scrollbar.lua#L207">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.ScrollBar:ScrollToChild</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/scroller/cl_scrollbar.lua#L207">![link](./images/link.png)</a>   
<code>melon.elements.ScrollBar:ScrollToChild(pnl: [Panel](https://wiki.facepunch.com/gmod/Panel))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | pnl | [Panel](https://wiki.facepunch.com/gmod/Panel) | Panel to scroll to |   

</details>  

Scrolls to a child panel, if the panel isnt a child then silently fails  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/scroller/cl_scrollbar.lua#L175">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.ScrollBar:AddScroll</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/scroller/cl_scrollbar.lua#L175">![link](./images/link.png)</a>   
<code>melon.elements.ScrollBar:AddScroll(delta: [number](https://wiki.facepunch.com/gmod/number), pixels?: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | delta | [number](https://wiki.facepunch.com/gmod/number) | Scroll delta to add |   
| 2 | pixels? | [number](https://wiki.facepunch.com/gmod/number) | Optional, how many pixels to scroll instead of delta |   

</details>  

Scrolls the scrollbar however much is specified  
</details>  
</details>  
  
<details open>  
<summary><h2>melon.elements.ScrollPanel</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/scroller/cl_scrollpanel.lua#L20">![link](./images/link.png)</a>   

A general purpose unstyled scrollpanel rewrite containing over-content scrollbars, smooth scrolling and canvas based scrolling.  
#### Accessors  
All of these values have `Set*`/`Get*` methods for them. They can also be indexed by their name, `object.*`  
| Name | Type | Comment |   
| --- | --- | --- |   
| ScrollPerDelta | [number](https://wiki.facepunch.com/gmod/number) | How many pixels to scroll per-scroll wheel delta, unscaled |   
| ScrollbarSize | [number](https://wiki.facepunch.com/gmod/number) | How wide should the scrollbars be |   
| ScrollbarPad | [number](https://wiki.facepunch.com/gmod/number) | How much padding should the scrollbars have |   
| ScrollbarMaxOverflow | [number](https://wiki.facepunch.com/gmod/number) | How much overflow in pixels should we allocate to the scrollbars, unscaled |   
| PanningEnabled | [boolean](https://wiki.facepunch.com/gmod/boolean) | Should we allow panning on the scrollbars with middle mouse button note you need to call :Pan() yourself |   
| Canvas | [Panel](https://wiki.facepunch.com/gmod/Panel) | Canvas panel |   
| VerticalScrollEnabled | [boolean](https://wiki.facepunch.com/gmod/boolean) | Should we allow vertical scrolling |   
| HorizontalScrollEnabled | [boolean](https://wiki.facepunch.com/gmod/boolean) | Should we allow horizontal scrolling |   
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/scroller/cl_scrollpanel.lua#L116">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.ScrollPanel:Pan</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/scroller/cl_scrollpanel.lua#L116">![link](./images/link.png)</a>   
<code>melon.elements.ScrollPanel:Pan()</code>  
Start panning, should only be called while MOUSE_MIDDLE is down
Automatically abides by the PanningEnabled accessor  
</details>  
</details>  
  
<details open>  
<summary><h2>melon.elements.Tabs</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L15">![link](./images/link.png)</a>   

Handles multiple tabs, think DPropertySheet without the visuals and builtin handling  
#### Accessors  
All of these values have `Set*`/`Get*` methods for them. They can also be indexed by their name, `object.*`  
| Name | Type | Comment |   
| --- | --- | --- |   
| ActiveTab | [any](https://wiki.facepunch.com/gmod/any) | Active tab keyname |   
| AnimTime | [number](https://wiki.facepunch.com/gmod/number) | Animation time |   
| InitialTab | [any](https://wiki.facepunch.com/gmod/any) | First tab keyname |   
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L79">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Tabs:SetTab</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L79">![link](./images/link.png)</a>   
<code>melon.elements.Tabs:SetTab(name: [string](https://wiki.facepunch.com/gmod/string))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | name | [string](https://wiki.facepunch.com/gmod/string) | Name of the tab to set |   

</details>  

Sets the current tab to the given tab, animates!  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L127">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Tabs:SetTabPending</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L127">![link](./images/link.png)</a>   
<code>melon.elements.Tabs:SetTabPending(name: [string](https://wiki.facepunch.com/gmod/string))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | name | [string](https://wiki.facepunch.com/gmod/string) | Name of the tab to set |   

</details>  

Sets the current tab to the given tab on the next tick  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L161">![link](./images/link.png)</a> ![internal](./images/internal.png) <details open>  
<summary><h2>melon.elements.Tabs:Paint</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L161">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.elements.Tabs:Paint()</code>  

Handles applying animation progress, read the source before replacing the Paint of this, Paint the parent instead  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L62">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Tabs:AddFutureTab</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L62">![link](./images/link.png)</a>   
<code>melon.elements.Tabs:AddFutureTab(name: [any](https://wiki.facepunch.com/gmod/any), [fn](https://wiki.facepunch.com/gmod/function)(name: [self](melon.elements.Tabs)) -> [Panel](https://wiki.facepunch.com/gmod/Panel))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | name | [any](https://wiki.facepunch.com/gmod/any) | Identifier for the tab |   
| 2 | fn | [fn](https://wiki.facepunch.com/gmod/function)(name: [self](melon.elements.Tabs)) -> [Panel](https://wiki.facepunch.com/gmod/Panel) | Function to run to generate the tab |   

</details>  

Adds a tab that will be generated when the tab gets switched to  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L138">![link](./images/link.png)</a> ![internal](./images/internal.png) <details open>  
<summary><h2>melon.elements.Tabs:Think</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L138">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.elements.Tabs:Think()</code>  

Handles animation progress stuff, dont touch, if you do touch replace it  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L38">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.elements.Tabs:AddTab</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_tabs.lua#L38">![link](./images/link.png)</a>   
<code>melon.elements.Tabs:AddTab(name: [any](https://wiki.facepunch.com/gmod/any), panel: [Panel](https://wiki.facepunch.com/gmod/Panel)) -> [Panel](https://wiki.facepunch.com/gmod/Panel)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | name | [any](https://wiki.facepunch.com/gmod/any) | Keyname for the tab |   
| 2 | panel | [Panel](https://wiki.facepunch.com/gmod/Panel) | Valid Panel to add to the tab handler |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | added | [Panel](https://wiki.facepunch.com/gmod/Panel) | Panel that was added |   

</details>  

Adds the given panel as a tab with the name given to the handler  
</details>  
</details>  
  
# Panels  
<details open>  
<summary><h2>Melon:RichText</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_richtext.lua#L18">![link](./images/link.png)</a>   

A RichText renderer and layout system  
> [!NOTE]  
> This is a Panel, it can be created using `vgui.Create("Melon:RichText")`. Its `PANEL` metatable can be accessed with `melon.elements.RichText`   
#### Accessors  
All of these values have `Set*`/`Get*` methods for them. They can also be indexed by their name, `object.*`  
| Name | Type | Comment |   
| --- | --- | --- |   
| Color | [Color](https://wiki.facepunch.com/gmod/Color) | Color of the tetx |   
| Font | [string](https://wiki.facepunch.com/gmod/string) | Font of the text |   
| Underline | [number](https://wiki.facepunch.com/gmod/number) | Should the text be underlined If so, how far should it be from the text baseline, scaled. |   
| Strikethrough | [bool](https://wiki.facepunch.com/gmod/boolean) | Should the text be struck through |   
| Interactable | [fn](https://wiki.facepunch.com/gmod/function) | Function to run on text click |   
| Custom | [fn](https://wiki.facepunch.com/gmod/function) | Function to run instead of rendering the text |   
</details>  
  
<details open>  
<summary><h2>Melon:TextEntry</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/elements/cl_text_entry.lua#L12">![link](./images/link.png)</a>   

Wrapper Panel to allow use of raw TextEntry's without painful manual  
> [!NOTE]  
> This is a Panel, it can be created using `vgui.Create("Melon:TextEntry")`. Its `PANEL` metatable can be accessed with `melon.elements.TextEntry`   
</details>  
  
