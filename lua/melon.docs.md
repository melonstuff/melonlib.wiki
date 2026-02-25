<center><strong>melon.docs</strong></center>
<hr>
  
![shared](./images/shared.png)   

Contains everything you need to generate documentation using the MelonDoc format  
See: [melon.docs.github](https://github.com/melonstuff/melonlib/wiki/melon.docs.github), [melon.docs.LuaTypes](https://github.com/melonstuff/melonlib/wiki/melon.docs.LuaTypes)  
<details open>  
<summary><h2>melon.docs.AnalyzeFile</h2></summary>
  
![shared](./images/shared.png)   
 <code>melon.docs.AnalyzeFile(path: [string](https://wiki.facepunch.com/gmod/string)) -> [table](https://wiki.facepunch.com/gmod/table)<[melon.docs.CHUNK](melon.docs.CHUNK)></code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `path` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | Description |  
#### Returns  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `n/a` | <code>[table](https://wiki.facepunch.com/gmod/table)<[melon.docs.CHUNK](melon.docs.CHUNK)></code> | Table of chunks |  

</details>  

Reads the input file and parses the documentation chunks from it  
</details>  
  
<details open>  
<summary><h2>melon.docs.AnalyzeFolder</h2></summary>
  
![shared](./images/shared.png)   
 <code>melon.docs.AnalyzeFolder(path: [string](https://wiki.facepunch.com/gmod/string)) -> [table](https://wiki.facepunch.com/gmod/table)<[string](https://wiki.facepunch.com/gmod/string), [table](https://wiki.facepunch.com/gmod/table)<[melon.docs.CHUNK](melon.docs.CHUNK)>></code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `path` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | Path to the folder |  
#### Returns  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `n/a` | <code>[table](https://wiki.facepunch.com/gmod/table)<[string](https://wiki.facepunch.com/gmod/string), [table](https://wiki.facepunch.com/gmod/table)<[melon.docs.CHUNK](melon.docs.CHUNK)>></code> | Chunks sorted by file |  

</details>  

Analyzes a folder and its subdirectories recursively for documentation chunks  
</details>  
  
<details open>  
<summary><h2>melon.docs.ChunkLines</h2></summary>
  
![shared](./images/shared.png) ![internal](./images/internal.png)  
 <code>melon.docs.ChunkLines()</code>  
  
</details>  
  
<details open>  
<summary><h2>melon.docs.DocTest</h2></summary>
  
![shared](./images/shared.png) ![internal](./images/internal.png)  
 <code>melon.docs.DocTest(a: [string](https://wiki.facepunch.com/gmod/string), [number](https://wiki.facepunch.com/gmod/number), [table](https://wiki.facepunch.com/gmod/table)<[number](https://wiki.facepunch.com/gmod/number)>) -> [type](https://github.com/melonstuff/melonlib/wiki)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `a` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | A string typed argument |  
| 2 | `n/a` | <code>[number](https://wiki.facepunch.com/gmod/number)</code> | A number argument |  
| 3 | `n/a` | <code>[table](https://wiki.facepunch.com/gmod/table)<[number](https://wiki.facepunch.com/gmod/number)></code> | A table argument |  
#### Returns  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `n/a` | <code>[type](https://github.com/melonstuff/melonlib/wiki)</code> | Some return |  

</details>  

Some description  
</details>  
  
<details open>  
<summary><h2>melon.docs.FlattenFolder</h2></summary>
  
![shared](./images/shared.png) ![internal](./images/internal.png)  
 <code>melon.docs.FlattenFolder()</code>  

Avoids recursion limits in [melon.docs.AnalyzeFolder](https://github.com/melonstuff/melonlib/wiki/melon.docs#melondocsanalyzefolder)  
</details>  
  
<details open>  
<summary><h2>melon.docs.IntoModules</h2></summary>
  
![shared](./images/shared.png)   
 <code>melon.docs.IntoModules([table](https://wiki.facepunch.com/gmod/table)<[string](https://wiki.facepunch.com/gmod/string), [table](https://wiki.facepunch.com/gmod/table)<[melon.docs.CHUNK](melon.docs.CHUNK)>>) -> [melon.docs.MODULE](melon.docs.MODULE)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `n/a` | <code>[table](https://wiki.facepunch.com/gmod/table)<[string](https://wiki.facepunch.com/gmod/string), [table](https://wiki.facepunch.com/gmod/table)<[melon.docs.CHUNK](melon.docs.CHUNK)>></code> | Chunks to modulate (lol) |  
#### Returns  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `n/a` | <code>[melon.docs.MODULE](melon.docs.MODULE)</code> | _G Module |  

</details>  

Sorts the given doc chunks into modules based on their names  
</details>  
  
<details open>  
<summary><h2>melon.docs.IsChunk</h2></summary>
  
![shared](./images/shared.png) ![internal](./images/internal.png)  
 <code>melon.docs.IsChunk()</code>  
  
</details>  
  
<details open>  
<summary><h2>melon.docs.IsModule</h2></summary>
  
![shared](./images/shared.png) ![internal](./images/internal.png)  
 <code>melon.docs.IsModule()</code>  
  
</details>  
  
<details open>  
<summary><h2>melon.docs.NewArg</h2></summary>
  
![shared](./images/shared.png)   
 <code>melon.docs.NewArg(id: [string](https://wiki.facepunch.com/gmod/string)) -> [melon.docs.ARG](melon.docs.ARG)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `id` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | ID of the argument |  
#### Returns  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `n/a` | <code>[melon.docs.ARG](melon.docs.ARG)</code> | Created ARG |  

</details>  

Declares a new documentation "argument" or "tag"  
</details>  
  
<details open>  
<summary><h2>melon.docs.NewChunk</h2></summary>
  
![shared](./images/shared.png) ![internal](./images/internal.png)  
 <code>melon.docs.NewChunk()</code>  
  
</details>  
  
<details open>  
<summary><h2>melon.docs.NewType</h2></summary>
  
![shared](./images/shared.png)   
 <code>melon.docs.NewType(id: [string](https://wiki.facepunch.com/gmod/string)) -> [melon.docs.TYPE](melon.docs.TYPE)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `id` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | ID of the type |  
#### Returns  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `n/a` | <code>[melon.docs.TYPE](melon.docs.TYPE)</code> | Created TYPE |  

</details>  

Creates and registers a new [melon.docs.TYPE](https://github.com/melonstuff/melonlib/wiki/melon.docs.TYPE)  
</details>  
  
<details open>  
<summary><h2>melon.docs.NormalizeComment</h2></summary>
  
![shared](./images/shared.png) ![internal](./images/internal.png)  
 <code>melon.docs.NormalizeComment()</code>  
  
</details>  
  
<details open>  
<summary><h2>melon.docs.NormalizeExample</h2></summary>
  
![shared](./images/shared.png)   
 <code>melon.docs.NormalizeExample([string](https://wiki.facepunch.com/gmod/string)) -> [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `n/a` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | Example string to normalize |  
#### Returns  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `n/a` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | Normalized example |  

</details>  

Normalizes an example strings indentation  
</details>  
  
<details open>  
<summary><h2>melon.docs.ParseLine</h2></summary>
  
![shared](./images/shared.png)   
 <code>melon.docs.ParseLine([string](https://wiki.facepunch.com/gmod/string)) -> [melon.docs.ARG](melon.docs.ARG), [any](https://wiki.facepunch.com/gmod/any)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `n/a` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | Line to parse |  
#### Returns  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `n/a` | <code>[melon.docs.ARG](melon.docs.ARG)</code> | Arg type of line this is |  
| 2 | `data` | <code>[any](https://wiki.facepunch.com/gmod/any)</code> | Data parsed by the doctype |  

</details>  

Parses a line into its argument type and its arguments  
</details>  
  
<details open>  
<summary><h2>melon.docs.ParseLuaType</h2></summary>
  
![shared](./images/shared.png)   
 <code>melon.docs.ParseLuaType([string](https://wiki.facepunch.com/gmod/string)) -> [melon.docs.LUATYPE](melon.docs.LUATYPE)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `n/a` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | Input string to parse |  
#### Returns  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `n/a` | <code>[melon.docs.LUATYPE](melon.docs.LUATYPE)</code> | Description |  

</details>  

Parses the input string into a lua type w/ generics  
</details>  
  
<details open>  
<summary><h2>melon.docs.ParseNameTypeDoc</h2></summary>
  
![shared](./images/shared.png)   
 <code>melon.docs.ParseNameTypeDoc([string](https://wiki.facepunch.com/gmod/string), [melon.doc.CHUNK](https://github.com/melonstuff/melonlib/wiki), index: [number](https://wiki.facepunch.com/gmod/number)) -> [melon.docs.TYPE](melon.docs.TYPE), [string](https://wiki.facepunch.com/gmod/string), [bool](https://wiki.facepunch.com/gmod/boolean), [string](https://wiki.facepunch.com/gmod/string)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `n/a` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | String to parse |  
| 2 | `n/a` | <code>[melon.doc.CHUNK](https://github.com/melonstuff/melonlib/wiki)</code> | Chunk to push warnings to |  
| 3 | `index` | <code>[number](https://wiki.facepunch.com/gmod/number)</code> | Where to push the warning to |  
#### Returns  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `n/a` | <code>[melon.docs.TYPE](melon.docs.TYPE)</code> | Type parsed from the param |  
| 2 | `doc` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | The docstring for this param |  
| 3 | `optional` | <code>[bool](https://wiki.facepunch.com/gmod/boolean)</code> | Is this optional |  
| 4 | `name` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | Param name given if one is given |  

</details>  

Parses a `(name: type) doc` set  
</details>  
  
<details open>  
<summary><h2>melon.docs.RegisterGenerator</h2></summary>
  
![shared](./images/shared.png)   
 <code>melon.docs.RegisterGenerator(id: [string](https://wiki.facepunch.com/gmod/string), [fn](https://wiki.facepunch.com/gmod/function)([melon.docs.MODULE](melon.docs.MODULE), [table](https://wiki.facepunch.com/gmod/table), [string](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean), [a](https://github.com/melonstuff/melonlib/wiki), [b](https://github.com/melonstuff/melonlib/wiki))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `id` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | Identifier for the generator |  
| 2 | `n/a` | <code>[fn](https://wiki.facepunch.com/gmod/function)([melon.docs.MODULE](melon.docs.MODULE), [table](https://wiki.facepunch.com/gmod/table), [string](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean), [a](https://github.com/melonstuff/melonlib/wiki), [b](https://github.com/melonstuff/melonlib/wiki)</code> | The function called when this generator should be ran |  

</details>  

Registers a new generator that converts documentation strings into actual documentation  
</details>  
  
<details open>  
<summary><h2>melon.docs.RunGenerator</h2></summary>
  
![shared](./images/shared.png)   
 <code>melon.docs.RunGenerator(id: [string](https://wiki.facepunch.com/gmod/string), path: [string](https://wiki.facepunch.com/gmod/string))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `id` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | The ID of the generator |  
| 2 | `path` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | The path to run the generator on, relative to "LUA" |  

</details>  

Runs a generator on the given path, this will generally alter the fs  
</details>  
  
<details open>  
<summary><h2>melon.docs.WriteFile</h2></summary>
  
![shared](./images/shared.png)   
 <code>melon.docs.WriteFile(name: [string](https://wiki.facepunch.com/gmod/string), content: [string](https://wiki.facepunch.com/gmod/string)) -> [bool](https://wiki.facepunch.com/gmod/boolean)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `name` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | Name of the file |  
| 2 | `content` | <code>[string](https://wiki.facepunch.com/gmod/string)</code> | Contents of the file |  
#### Returns  
| # | Name | Type | Description |  
| ---    | ---  | ---  | ---         |  
| 1 | `n/a` | <code>[bool](https://wiki.facepunch.com/gmod/boolean)</code> | Was this successful |  

</details>  

Writes the given file to disk, directory is known from the generator  
</details>  
  
