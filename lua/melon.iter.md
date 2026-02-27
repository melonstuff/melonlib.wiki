**melon.iter**
<hr>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_iter.lua#L8)   

Contains functions relating to custom iterators  
[melon](https://github.com/melonstuff/melonlib/wiki/melon)  
# Functions  
<details open>  
<summary><h2>melon.iter.Break</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_iter.lua#L146)   
<code>melon.iter.Break()</code>  
Breaks the current iter
Only to be called inside a [melon.iter.NewIter](https://github.com/melonstuff/melonlib/wiki/melon.iter#meloniternewiter) wrapped iterator  
</details>  
  
<details open>  
<summary><h2>melon.iter.GetState</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_iter.lua#L92)   
<code>melon.iter.GetState(lvl: [number](https://wiki.facepunch.com/gmod/number)) -> [table](https://wiki.facepunch.com/gmod/table)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | lvl | [number](https://wiki.facepunch.com/gmod/number) | How many levels down from the top should we go |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | table | [table](https://wiki.facepunch.com/gmod/table) | The state from the stack if it was found |   

</details>  

Gets a stack state from the given level, providing 0 gives you the Top  
</details>  
  
<details open>  
<summary><h2>melon.iter.Goto</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_iter.lua#L127)   
<code>melon.iter.Goto(i: [number](https://wiki.facepunch.com/gmod/number), lvl: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | i | [number](https://wiki.facepunch.com/gmod/number) | The index to jump to |   
| 2 | lvl | [number](https://wiki.facepunch.com/gmod/number) | How many levels down in the stack should be run this on |   

</details>  
Jumps to the given index in the active iterator
Only to be called inside a [melon.iter.NewIter](https://github.com/melonstuff/melonlib/wiki/melon.iter#meloniternewiter) wrapped iterator  
</details>  
  
<details open>  
<summary><h2>melon.iter.NewIter</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_iter.lua#L23)   
<code>melon.iter.NewIter(input: [fn](https://wiki.facepunch.com/gmod/function)) -> [fn](https://wiki.facepunch.com/gmod/function)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | input | [fn](https://wiki.facepunch.com/gmod/function) | The iterator function |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | fn | [fn](https://wiki.facepunch.com/gmod/function) | The wrapped iterator function |   

</details>  
Wraps the input iterator function to allow for [melon.iter](https://github.com/melonstuff/melonlib/wiki/melon.iter).* functions to work
This is only designed for non state-altering iterators that are number indexed  
</details>  
  
<details open>  
<summary><h2>melon.iter.Next</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_iter.lua#L165)   
<code>melon.iter.Next(offset?: [number](https://wiki.facepunch.com/gmod/number)) -> [any](https://wiki.facepunch.com/gmod/any)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | offset? | [number](https://wiki.facepunch.com/gmod/number) | The amount to add to the current index |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | any | [any](https://wiki.facepunch.com/gmod/any) | The next value in the iterator |   

</details>  

Returns the next value in the iterator  
</details>  
  
<details open>  
<summary><h2>melon.iter.ReverseArgs</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_iter.lua#L182)   
<code>melon.iter.ReverseArgs([any](https://wiki.facepunch.com/gmod/any)...) -> [any](https://wiki.facepunch.com/gmod/any)...</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | any | [any](https://wiki.facepunch.com/gmod/any)... | Args to reverse |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | any | [any](https://wiki.facepunch.com/gmod/any)... | Reversed arguments |   

</details>  

Reverses the given arguments  
</details>  
  
<details open>  
<summary><h2>melon.iter.SetOverflowProtect</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_iter.lua#L69)   
<code>melon.iter.SetOverflowProtect([number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | number | [number](https://wiki.facepunch.com/gmod/number) | How many iterations before [melon.iter.NewIter] iterators error out |   

</details>  

Sets the number of iterations before all iterators cancel  
</details>  
  
<details open>  
<summary><h2>melon.iter.Skip</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_iter.lua#L105)   
<code>melon.iter.Skip(i: [number](https://wiki.facepunch.com/gmod/number), lvl: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | i | [number](https://wiki.facepunch.com/gmod/number) | How many indices to skip |   
| 2 | lvl | [number](https://wiki.facepunch.com/gmod/number) | How many levels down in the stack should be run this on |   

</details>  
Skips the given number of indices into the future of the iterator
Only to be called inside a [melon.iter.NewIter](https://github.com/melonstuff/melonlib/wiki/melon.iter#meloniternewiter) wrapped iterator  
</details>  
  
<details open>  
<summary><h2>melon.iter.Top</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_iter.lua#L80)   
<code>melon.iter.Top() -> [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | table | [table](https://wiki.facepunch.com/gmod/table) | Stack state |   

</details>  

Returns the top of the current iterator stack  
</details>  
  
