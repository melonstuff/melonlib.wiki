**melon.math**
<hr>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_math.lua#L11)   

Misc math functions  
[melon](https://github.com/melonstuff/melonlib/wiki/melon)  
# Functions  
<details open>  
<summary><h2>melon.math.distance</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_math.lua#L59)   
<code>melon.math.distance(x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | x | [number](https://wiki.facepunch.com/gmod/number) | X Coordinate |   
| 2 | y | [number](https://wiki.facepunch.com/gmod/number) | Y Coordinate |   

</details>  

Gets the distance between x and y  
</details>  
  
<details open>  
<summary><h2>melon.math.max</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_math.lua#L22)   
<code>melon.math.max(tbl: [table](https://wiki.facepunch.com/gmod/table), key?: [any](https://wiki.facepunch.com/gmod/any)) -> [number](https://wiki.facepunch.com/gmod/number)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | tbl | [table](https://wiki.facepunch.com/gmod/table) | Table to get the max of |   
| 2 | key? | [any](https://wiki.facepunch.com/gmod/any) | Check a specific key if valid, otherwise all, seems useless |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | max | [number](https://wiki.facepunch.com/gmod/number) | Max value from the table |   

</details>  

math.max on all table elements  
</details>  
  
<details open>  
<summary><h2>melon.math.min</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_math.lua#L41)   
<code>melon.math.min(tbl: [table](https://wiki.facepunch.com/gmod/table), key?: [any](https://wiki.facepunch.com/gmod/any)) -> [number](https://wiki.facepunch.com/gmod/number)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | tbl | [table](https://wiki.facepunch.com/gmod/table) | Table to get the min of |   
| 2 | key? | [any](https://wiki.facepunch.com/gmod/any) | Check a specific key if valid, otherwise all, seems useless |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | max | [number](https://wiki.facepunch.com/gmod/number) | Min value from the table |   

</details>  

math.min on all table elements  
</details>  
  
<details open>  
<summary><h2>melon.math.sum</h2></summary>
   
[![shared](./images/shared.png)](https://wiki.facepunch.com/gmod/States) [![link](./images/link.png)](https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_math.lua#L71)   
<code>melon.math.sum(table: [table](https://wiki.facepunch.com/gmod/table)) -> [number](https://wiki.facepunch.com/gmod/number)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | table | [table](https://wiki.facepunch.com/gmod/table) | Table to get the sum of |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | sum | [number](https://wiki.facepunch.com/gmod/number) | Sum of all the tables contents |   

</details>  

Gets the sum of an entire table  
</details>  
  
