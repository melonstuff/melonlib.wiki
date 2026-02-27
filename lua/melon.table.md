**melon.table**
<hr>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_table.lua#L9)   

Contains table helpers  
[melon](https://github.com/melonstuff/melonlib/wiki/melon)  
# Functions  
<details open>  
<summary><h2>melon.table.Insert</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_table.lua#L47)   
<code>melon.table.Insert([table](https://wiki.facepunch.com/gmod/table), [any](https://wiki.facepunch.com/gmod/any), [number](https://wiki.facepunch.com/gmod/number)?) -> [number](https://wiki.facepunch.com/gmod/number)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | table | [table](https://wiki.facepunch.com/gmod/table) | Table to insert into |   
| 2 | any | [any](https://wiki.facepunch.com/gmod/any) | Value to insert |   
| 3 | number? | [number](https://wiki.facepunch.com/gmod/number) | Index to insert into |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | number | [number](https://wiki.facepunch.com/gmod/number) | Index the element was inserted into |   

</details>  

Identical to `table.insert()`, except the index value is last so it can be omitted it easily  
</details>  
  
<details open>  
<summary><h2>melon.table.Pop</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_table.lua#L31)   
<code>melon.table.Pop([table](https://wiki.facepunch.com/gmod/table)) -> [any](https://wiki.facepunch.com/gmod/any)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | table | [table](https://wiki.facepunch.com/gmod/table) | Table to pop off of |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | any | [any](https://wiki.facepunch.com/gmod/any) | The popped value if we got one |   

</details>  

Removes the last element from the table  
</details>  
  
<details open>  
<summary><h2>melon.table.Top</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/extensions/sh_table.lua#L19)   
<code>melon.table.Top([table](https://wiki.facepunch.com/gmod/table)) -> [any](https://wiki.facepunch.com/gmod/any)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | table | [table](https://wiki.facepunch.com/gmod/table) | Table to get the top value of |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | any | [any](https://wiki.facepunch.com/gmod/any) | The value |   

</details>  

Gets the top value of the table  
</details>  
  
