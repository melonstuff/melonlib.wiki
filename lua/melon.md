**melon**
<hr>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/autorun/sh_melon_lib_init.lua#L18">![link](./images/link.png)</a>   

Main module table for the library  
<a href="https://github.com/melonstuff/melonlib/wiki/melon.thirdparty">melon.thirdparty</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.noise">melon.noise</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.PanelDevSuite">melon.PanelDevSuite</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.masks">melon.masks</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.http">melon.http</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.net">melon.net</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.tool">melon.tool</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.panels">melon.panels</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.iter">melon.iter</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.colors">melon.colors</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.math">melon.math</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.text">melon.text</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.table">melon.table</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.lua">melon.lua</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.char">melon.char</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.stencil">melon.stencil</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.str">melon.str</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.sql">melon.sql</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.elements">melon.elements</a> - <a href="https://github.com/melonstuff/melonlib/wiki/melon.string">melon.string</a>  
# Members  
<details>  
<summary><h2>melon.InvalidImage</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_images.lua#L12">![link](./images/link.png)</a>   

Material for loading images  
</details>  
  
<details>  
<summary><h2>melon.LogTypes</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_logging.lua#L9">![link](./images/link.png)</a>   

List of all log types  
</details>  
  
<details>  
<summary><h2>melon.Modules</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_modules.lua#L9">![link](./images/link.png)</a>   

Table of all <a href="https://github.com/melonstuff/melonlib/wiki/melon#melonmoduleobj">melon.MODULEOBJ</a>'s loaded  
</details>  
  
<details>  
<summary><h2>melon.version</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/autorun/sh_melon_lib_init.lua#L26">![link](./images/link.png)</a>   

Version in major.minor.patch format, see <a href="https://github.com/melonstuff/melonlib/wiki/melon#melonparseversion">melon.ParseVersion</a>  
</details>  
  
# Functions  
<details open>  
<summary><h2>melon.AF</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_accessors.lua#L52">![link](./images/link.png)</a>   
<code>melon.AF(table: [table](https://wiki.facepunch.com/gmod/table), name: [string](https://wiki.facepunch.com/gmod/string), default: [any](https://wiki.facepunch.com/gmod/any))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | table | [table](https://wiki.facepunch.com/gmod/table) | Table to add the accessor to |   
| 2 | name | [string](https://wiki.facepunch.com/gmod/string) | String name for the accessor |   
| 3 | default | [any](https://wiki.facepunch.com/gmod/any) | Default value for the accessor |   

</details>  

Good replacement for AccessorFunc  
</details>  
  
<details open>  
<summary><h2>melon.AT</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_accessors.lua#L40">![link](./images/link.png)</a>   
> [!NOTE]  
> This is an alias of [melon.AccessorTable](https://github.com/melonstuff/melonlib/wiki/melon#melonaccessortable)   
</details>  
  
<details open>  
<summary><h2>melon.AccessorFunc</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_accessors.lua#L88">![link](./images/link.png)</a>   
<code>melon.AccessorFunc(table: [table](https://wiki.facepunch.com/gmod/table), name: [string](https://wiki.facepunch.com/gmod/string), default: [any](https://wiki.facepunch.com/gmod/any), type: [TYPE_](https://wiki.facepunch.com/gmod/TYPE))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | table | [table](https://wiki.facepunch.com/gmod/table) | Table to add the accessor to |   
| 2 | name | [string](https://wiki.facepunch.com/gmod/string) | String name of the key |   
| 3 | default | [any](https://wiki.facepunch.com/gmod/any) | Default value of the accessor key |   
| 4 | type | [TYPE_](https://wiki.facepunch.com/gmod/TYPE) | Type of the accessor |   

</details>  
Adds an accessor function to the given table and sets the default if needed
Differences between AccessorFunc
- `tbl:Set*()` calls `tbl:OnAccessorChange(name, from, to)` if it exists on the given table
- `tbl:Set*()` returns `tbl`
- Restricts to a TYPE_ enum instead of a FORCE_  
</details>  
  
<details open>  
<summary><h2>melon.AccessorTable</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_accessors.lua#L9">![link](./images/link.png)</a>   
<code>melon.AccessorTable()</code>  

Dont use this  
</details>  
  
<details open>  
<summary><h2>melon.AddDynamicLogHandler</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_logging.lua#L34">![link](./images/link.png)</a>   
<code>melon.AddDynamicLogHandler(log: [func](https://wiki.facepunch.com/gmod/function)(log: [table](https://wiki.facepunch.com/gmod/table))) -> [number](https://wiki.facepunch.com/gmod/number)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | log | [func](https://wiki.facepunch.com/gmod/function)(log: [table](https://wiki.facepunch.com/gmod/table)) | Function to call when logging, called with logdata |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | type | [number](https://wiki.facepunch.com/gmod/number) | Log Level |   

</details>  

Adds a log handler which just appends to the previous logtypes, returns the level of this handler  
</details>  
  
<details open>  
<summary><h2>melon.AddLoadHandler</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/autorun/sh_melon_lib_init.lua#L37">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.AddLoadHandler()</code>  

Adds a load handler for melonlib, sh_, cl_ and sv_ are all loadhandlers  
</details>  
  
<details open>  
<summary><h2>melon.AddLogHandler</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_logging.lua#L22">![link](./images/link.png)</a>   
<code>melon.AddLogHandler(level: [number](https://wiki.facepunch.com/gmod/number), log: [func](https://wiki.facepunch.com/gmod/function)(level: [table](https://wiki.facepunch.com/gmod/table)))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | level | [number](https://wiki.facepunch.com/gmod/number) | Number, log level |   
| 2 | log | [func](https://wiki.facepunch.com/gmod/function)(level: [table](https://wiki.facepunch.com/gmod/table)) | Function to call when logging, called with logdata |   

</details>  

Adds a log handler  
</details>  
  
<details open>  
<summary><h2>melon.Advise</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_advise.lua#L85">![link](./images/link.png)</a>   
<code>melon.Advise(text: [string](https://wiki.facepunch.com/gmod/string), length: [number](https://wiki.facepunch.com/gmod/number), color: [Color](https://wiki.facepunch.com/gmod/Color), font: [string](https://wiki.facepunch.com/gmod/string), x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number), xmul: [number](https://wiki.facepunch.com/gmod/number), ymul: [number](https://wiki.facepunch.com/gmod/number), dist: [number](https://wiki.facepunch.com/gmod/number)) -> [number](https://wiki.facepunch.com/gmod/number)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | text | [string](https://wiki.facepunch.com/gmod/string) | The text to display |   
| 2 | length | [number](https://wiki.facepunch.com/gmod/number) | The length it should live |   
| 3 | color | [Color](https://wiki.facepunch.com/gmod/Color) | The color of the text |   
| 4 | font | [string](https://wiki.facepunch.com/gmod/string) | The font of the text |   
| 5 | x | [number](https://wiki.facepunch.com/gmod/number) | Where to place it, X |   
| 6 | y | [number](https://wiki.facepunch.com/gmod/number) | Where to place it, Y |   
| 7 | xmul | [number](https://wiki.facepunch.com/gmod/number) | How far it should move horizontally every tick, relative to how much it wants to |   
| 8 | ymul | [number](https://wiki.facepunch.com/gmod/number) | How far it should move vertically every tick, relative to how much it wants to |   
| 9 | dist | [number](https://wiki.facepunch.com/gmod/number) | How far it should move total |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | id | [number](https://wiki.facepunch.com/gmod/number) | The ID of the advice created |   

</details>  

Quickly creates a new "advisory", quick UI feedback  
</details>  
  
<details open>  
<summary><h2>melon.AdviseX</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_advise.lua#L40">![link](./images/link.png)</a>   
<code>melon.AdviseX(advise: [melon.ADVISEINFO](melon.ADVISEINFO)) -> [number](https://wiki.facepunch.com/gmod/number)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | advise | [melon.ADVISEINFO](melon.ADVISEINFO) | The advisory info |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | id | [number](https://wiki.facepunch.com/gmod/number) | The ID of the advisory created |   

</details>  

Creates a new "advisory", quick UI feedback  
</details>  
  
<details open>  
<summary><h2>melon.Assert</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_logging.lua#L90">![link](./images/link.png)</a>   
<code>melon.Assert(expr?: [bool](https://wiki.facepunch.com/gmod/boolean), fmt: [string](https://wiki.facepunch.com/gmod/string), [any](https://wiki.facepunch.com/gmod/any)...) -> [bool](https://wiki.facepunch.com/gmod/boolean)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | expr? | [bool](https://wiki.facepunch.com/gmod/boolean) | Did this expression pass Must be true to pass |   
| 2 | fmt | [string](https://wiki.facepunch.com/gmod/string) | Format string error if we failed |   
| 3 | any | [any](https://wiki.facepunch.com/gmod/any)... | Arguments to pass to the formatter |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | bool | [bool](https://wiki.facepunch.com/gmod/boolean) | Did assertion fail |   

</details>  

Asserts that the expression is explicitly true, truey is not accepted.  
</details>  
  
<details open>  
<summary><h2>melon.AssertEq</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_logging.lua#L111">![link](./images/link.png)</a>   
<code>melon.AssertEq(lhs: [any](https://wiki.facepunch.com/gmod/any), rhs: [any](https://wiki.facepunch.com/gmod/any), fmt?: [string](https://wiki.facepunch.com/gmod/string), [any](https://wiki.facepunch.com/gmod/any)...) -> [bool](https://wiki.facepunch.com/gmod/boolean)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | lhs | [any](https://wiki.facepunch.com/gmod/any) | Left hand side value to compare |   
| 2 | rhs | [any](https://wiki.facepunch.com/gmod/any) | Right hand side value to compare |   
| 3 | fmt? | [string](https://wiki.facepunch.com/gmod/string) | Format string error if we failed |   
| 4 | any | [any](https://wiki.facepunch.com/gmod/any)... | Additional arguments to pass to the formatter |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | bool | [bool](https://wiki.facepunch.com/gmod/boolean) | Did the assertion fail |   

</details>  
Asserts that `lhs == rhs`, otherwise we <a href="https://github.com/melonstuff/melonlib/wiki/melon#melonlog">melon.Log</a> an error
Note that the first two arguments to the formatter are `lhs` and `rhs`  
</details>  
  
<details open>  
<summary><h2>melon.CheckForUpdates</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sv_update.lua#L39">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.CheckForUpdates()</code>  
  
</details>  
  
<details open>  
<summary><h2>melon.DeQuickSerialize</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_quick_serialize.lua#L31">![link](./images/link.png)</a>   
<code>melon.DeQuickSerialize(str: [string](https://wiki.facepunch.com/gmod/string)) -> [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | str | [string](https://wiki.facepunch.com/gmod/string) | String to deserialize |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | tbl | [table](https://wiki.facepunch.com/gmod/table) | Deserialized table |   

</details>  

Deserialized a table serialized with <a href="https://github.com/melonstuff/melonlib/wiki/melon#melonquickserialize">melon.QuickSerialize</a>  
</details>  
  
<details open>  
<summary><h2>melon.Debug</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L13">![link](./images/link.png)</a>   
<code>melon.Debug(f: [func](https://wiki.facepunch.com/gmod/function), clr?: [bool](https://wiki.facepunch.com/gmod/boolean), args: [any](https://wiki.facepunch.com/gmod/any)...) -> [bool](https://wiki.facepunch.com/gmod/boolean)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | f | [func](https://wiki.facepunch.com/gmod/function) | Function to call on hot refresh |   
| 2 | clr? | [bool](https://wiki.facepunch.com/gmod/boolean) | Clear the console before executing |   
| 3 | args | [any](https://wiki.facepunch.com/gmod/any)... | Arguments to pass to the given function |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | did | [bool](https://wiki.facepunch.com/gmod/boolean) | Are debug functions allowed to be ran |   

</details>  

Executes a function only after the gamemodes loaded, used for hot refreshing and stuff  
</details>  
  
<details open>  
<summary><h2>melon.DebugDeprecated</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L401">![link](./images/link.png)</a>   
<code>melon.DebugDeprecated()</code>  

Warn that the function being called is deprecated  
</details>  
  
<details open>  
<summary><h2>melon.DebugHook</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L295">![link](./images/link.png)</a>   
<code>melon.DebugHook(enabled?: [bool](https://wiki.facepunch.com/gmod/boolean), hook: [string](https://wiki.facepunch.com/gmod/string), fn: [function](https://wiki.facepunch.com/gmod/function))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | enabled? | [bool](https://wiki.facepunch.com/gmod/boolean) | Is this enabled |   
| 2 | hook | [string](https://wiki.facepunch.com/gmod/string) | Hook to hook onto |   
| 3 | fn | [function](https://wiki.facepunch.com/gmod/function) | Function to set the hook to |   

</details>  

Sets a debug hook  
</details>  
  
<details open>  
<summary><h2>melon.DebugID</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L388">![link](./images/link.png)</a>   
<code>melon.DebugID(id: [string](https://wiki.facepunch.com/gmod/string))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | id | [string](https://wiki.facepunch.com/gmod/string) | The string to make unique |   

</details>  
Makes an identifier unique only after debugging
This is useful for RenderTarget or Material names where you want to create a new one every refresh  
</details>  
  
<details open>  
<summary><h2>melon.DebugKeybind</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L338">![link](./images/link.png)</a>   
<code>melon.DebugKeybind(key: [KEY_](https://wiki.facepunch.com/gmod/KEY), fn: [function](https://wiki.facepunch.com/gmod/function))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | key | [KEY_](https://wiki.facepunch.com/gmod/KEY) | KEY_ enum to hook |   
| 2 | fn | [function](https://wiki.facepunch.com/gmod/function) | Function to call on press |   

</details>  

Adds a debug keybind, this is overriden on file save so you can only have one  
</details>  
  
<details open>  
<summary><h2>melon.DebugNamed</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L418">![link](./images/link.png)</a>   
<code>melon.DebugNamed(name: [string](https://wiki.facepunch.com/gmod/string), fn: [func](https://wiki.facepunch.com/gmod/function), va: [any](https://wiki.facepunch.com/gmod/any)...)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | name | [string](https://wiki.facepunch.com/gmod/string) | Name of the debug test |   
| 2 | fn | [func](https://wiki.facepunch.com/gmod/function) | Function to call |   
| 3 | va | [any](https://wiki.facepunch.com/gmod/any)... | Arguments to pass |   

</details>  

Registers or calls (if no fn is provided) a "named debug" test, for convenient reuse  
</details>  
  
<details open>  
<summary><h2>melon.DebugNewFileDetected</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L438">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.DebugNewFileDetected(f: [string](https://wiki.facepunch.com/gmod/string))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | f | [string](https://wiki.facepunch.com/gmod/string) | The file name |   

</details>  
  
</details>  
  
<details open>  
<summary><h2>melon.DebugOnce</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L82">![link](./images/link.png)</a>   
<code>melon.DebugOnce(f: [func](https://wiki.facepunch.com/gmod/function), clr?: [bool](https://wiki.facepunch.com/gmod/boolean), args: [any](https://wiki.facepunch.com/gmod/any)...) -> [bool](https://wiki.facepunch.com/gmod/boolean)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | f | [func](https://wiki.facepunch.com/gmod/function) | Function to call on hot refresh |   
| 2 | clr? | [bool](https://wiki.facepunch.com/gmod/boolean) | Clear the console before executing |   
| 3 | args | [any](https://wiki.facepunch.com/gmod/any)... | Arguments to pass to the given function |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | did | [bool](https://wiki.facepunch.com/gmod/boolean) | Are debug functions allowed to be ran |   

</details>  

Identical to <a href="https://github.com/melonstuff/melonlib/wiki/melon#melondebug">melon.Debug</a> except its on a slight delay to stop double refreshing  
</details>  
  
<details open>  
<summary><h2>melon.DebugPanel</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L109">![link](./images/link.png)</a>   
<code>melon.DebugPanel(name: [string](https://wiki.facepunch.com/gmod/string), fun: [func](https://wiki.facepunch.com/gmod/function))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | name | [string](https://wiki.facepunch.com/gmod/string) | Panel name registered with [vgui.Register] |   
| 2 | fun | [func](https://wiki.facepunch.com/gmod/function) | Function thats called with the panel as its only argument |   

</details>  

Creates a debug panel containing the given function, lay this out in fun()  
</details>  
  
<details open>  
<summary><h2>melon.DebugPanel2</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_panel_dev_suite.lua#L45">![link](./images/link.png)</a>   
<code>melon.DebugPanel2(name: [string](https://wiki.facepunch.com/gmod/string), fun: [func](https://wiki.facepunch.com/gmod/function))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | name | [string](https://wiki.facepunch.com/gmod/string) | Panel name registered with [vgui.Register] |   
| 2 | fun | [func](https://wiki.facepunch.com/gmod/function) | Function thats called with the panel as its only argument |   

</details>  

Creates a debug panel containing the given function, lay this out in fun(), visual and functional improvement of <a href="https://github.com/melonstuff/melonlib/wiki/melon#melondebugpanel">melon.DebugPanel</a>  
</details>  
  
<details open>  
<summary><h2>melon.DebugPanel2_HookPaint</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_panel_dev_suite.lua#L96">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.DebugPanel2_HookPaint()</code>  
  
</details>  
  
<details open>  
<summary><h2>melon.DebugPanel2_UnHookPaint</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_panel_dev_suite.lua#L120">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.DebugPanel2_UnHookPaint()</code>  
  
</details>  
  
<details open>  
<summary><h2>melon.DebugPlayer</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L362">![link](./images/link.png)</a>   
<code>melon.DebugPlayer(bots: [bool](https://wiki.facepunch.com/gmod/boolean)) -> [Player](https://wiki.facepunch.com/gmod/PLAYER)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | bots | [bool](https://wiki.facepunch.com/gmod/boolean) | If true, include bots in the search |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | player | [Player](https://wiki.facepunch.com/gmod/PLAYER) | The first player on the server thats superadmin |   

</details>  

Gets a player for debug use  
</details>  
  
<details open>  
<summary><h2>melon.DebugRun</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L324">![link](./images/link.png)</a>   
<code>melon.DebugRun(id: [string](https://wiki.facepunch.com/gmod/string), name: [string](https://wiki.facepunch.com/gmod/string), args: [any](https://wiki.facepunch.com/gmod/any)...) -> [any](https://wiki.facepunch.com/gmod/any)...</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | id | [string](https://wiki.facepunch.com/gmod/string) | Hook to run |   
| 2 | name | [string](https://wiki.facepunch.com/gmod/string) | Hook name to run |   
| 3 | args | [any](https://wiki.facepunch.com/gmod/any)... | Any values to give to the hook |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | ret | [any](https://wiki.facepunch.com/gmod/any)... | Any return values |   

</details>  

Runs a Hook debug  
</details>  
  
<details open>  
<summary><h2>melon.DebugSlider</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L561">![link](./images/link.png)</a>   
<code>melon.DebugSlider(fn: [function](https://wiki.facepunch.com/gmod/function), speed: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | fn | [function](https://wiki.facepunch.com/gmod/function) | Function to call when the slider changes |   
| 2 | speed | [number](https://wiki.facepunch.com/gmod/number) | Play speed, defaults to 2 |   

</details>  

Creates a slider panel to debug animations  
</details>  
  
<details open>  
<summary><h2>melon.DebugWrap</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L66">![link](./images/link.png)</a>   
<code>melon.DebugWrap(fn: [func](https://wiki.facepunch.com/gmod/function)) -> [func](https://wiki.facepunch.com/gmod/function)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | fn | [func](https://wiki.facepunch.com/gmod/function) | Function to wrap Debug around |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | fn | [func](https://wiki.facepunch.com/gmod/function) | Wrapped function |   

</details>  

Wraps a function in Debug, equal to doing:  
  
```lua  
local x = function(...) melon.Debug(f, _, ...) end  
```  
</details>  
  
<details open>  
<summary><h2>melon.DefineNewBehavior</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_index_behavior.lua#L12">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.DefineNewBehavior()</code>  

Weird experiment thats not really used, dont use.  
</details>  
  
<details open>  
<summary><h2>melon.DrawAvatar</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_images.lua#L166">![link](./images/link.png)</a>   
<code>melon.DrawAvatar(stid: [string](https://wiki.facepunch.com/gmod/string), x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number), w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | stid | [string](https://wiki.facepunch.com/gmod/string) | SteamID64 of the player to draw the avatar of |   
| 2 | x | [number](https://wiki.facepunch.com/gmod/number) | X of the image to draw |   
| 3 | y | [number](https://wiki.facepunch.com/gmod/number) | Y of the image to draw |   
| 4 | w | [number](https://wiki.facepunch.com/gmod/number) | W of the image to draw |   
| 5 | h | [number](https://wiki.facepunch.com/gmod/number) | H of the image to draw |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | drawn | [bool](https://wiki.facepunch.com/gmod/boolean) | If the image has been drawn or not, false if loading, true if drawn |   

</details>  

Draws a players avatar image reliably.  
</details>  
  
<details open>  
<summary><h2>melon.DrawBlur</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_blur.lua#L17">![link](./images/link.png)</a>   
<code>melon.DrawBlur(panel: [panel](https://wiki.facepunch.com/gmod/Panel), localX: [number](https://wiki.facepunch.com/gmod/number), localY: [number](https://wiki.facepunch.com/gmod/number), w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number), passes: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | panel | [panel](https://wiki.facepunch.com/gmod/Panel) | Panel to draw the blur on |   
| 2 | localX | [number](https://wiki.facepunch.com/gmod/number) | X relative to 0 of the panel |   
| 3 | localY | [number](https://wiki.facepunch.com/gmod/number) | Y relative to 0 of the panel |   
| 4 | w | [number](https://wiki.facepunch.com/gmod/number) | W of the blur |   
| 5 | h | [number](https://wiki.facepunch.com/gmod/number) | H of the blur |   
| 6 | passes | [number](https://wiki.facepunch.com/gmod/number) | How many passes to run, basically the strength of the blur |   

</details>  

Draws blur!  
</details>  
  
<details open>  
<summary><h2>melon.DrawImage</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_images.lua#L85">![link](./images/link.png)</a>   
<code>melon.DrawImage(url: [string](https://wiki.facepunch.com/gmod/string), x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number), w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | url | [string](https://wiki.facepunch.com/gmod/string) | URL to the image you want to draw |   
| 2 | x | [number](https://wiki.facepunch.com/gmod/number) | X of the image to draw |   
| 3 | y | [number](https://wiki.facepunch.com/gmod/number) | Y of the image to draw |   
| 4 | w | [number](https://wiki.facepunch.com/gmod/number) | W of the image to draw |   
| 5 | h | [number](https://wiki.facepunch.com/gmod/number) | H of the image to draw |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | drawn | [bool](https://wiki.facepunch.com/gmod/boolean) | If the image has been drawn or not, false if loading, true if drawn |   

</details>  

Draw an image, handles loading and everything else for you, for use in a 2d rendering hook.  
</details>  
  
<details open>  
<summary><h2>melon.DrawImageRotated</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_images.lua#L114">![link](./images/link.png)</a>   
<code>melon.DrawImageRotated(url: [string](https://wiki.facepunch.com/gmod/string), x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number), w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number), rot: [number](https://wiki.facepunch.com/gmod/number)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | url | [string](https://wiki.facepunch.com/gmod/string) | URL to the image you want to draw |   
| 2 | x | [number](https://wiki.facepunch.com/gmod/number) | X of the image to draw |   
| 3 | y | [number](https://wiki.facepunch.com/gmod/number) | Y of the image to draw |   
| 4 | w | [number](https://wiki.facepunch.com/gmod/number) | W of the image to draw |   
| 5 | h | [number](https://wiki.facepunch.com/gmod/number) | H of the image to draw |   
| 6 | rot | [number](https://wiki.facepunch.com/gmod/number) | Rotation of the image to draw |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | drawn | [bool](https://wiki.facepunch.com/gmod/boolean) | If the image has been drawn or not, false if loading, true if drawn |   

</details>  

Identical to <a href="https://github.com/melonstuff/melonlib/wiki/melon#melondrawimage">melon.DrawImage</a> except draws it rotated  
</details>  
  
<details open>  
<summary><h2>melon.DrawPanelBlur</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_blur.lua#L40">![link](./images/link.png)</a>   
<code>melon.DrawPanelBlur(panel: [panel](https://wiki.facepunch.com/gmod/Panel), passes: [type](https://wiki.facepunch.com/gmod/TYPE))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | panel | [panel](https://wiki.facepunch.com/gmod/Panel) | Panel to draw the blur on |   
| 2 | passes | [type](https://wiki.facepunch.com/gmod/TYPE) | How many passes to run, basically the strength of the blur |   

</details>  

Draws blur based on a given panels dimensions  
</details>  
  
<details open>  
<summary><h2>melon.Find</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_table.lua#L71">![link](./images/link.png)</a>   
<code>melon.Find(iter: [func](https://wiki.facepunch.com/gmod/function), t: [table](https://wiki.facepunch.com/gmod/table), fn: [func](https://wiki.facepunch.com/gmod/function)) -> [any](https://wiki.facepunch.com/gmod/any)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | iter | [func](https://wiki.facepunch.com/gmod/function) | The iterator function to use. |   
| 2 | t | [table](https://wiki.facepunch.com/gmod/table) | The table to search in. |   
| 3 | fn | [func](https://wiki.facepunch.com/gmod/function) | The reducer function. The function is passed the value, the key, and returns a boolean. |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | new | [any](https://wiki.facepunch.com/gmod/any) | The found value, or nil. |   

</details>  

Loops through `t` using `iter` and tests each element with `fn`. The first to return true  
</details>  
  
<details open>  
<summary><h2>melon.Font</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_fonts.lua#L20">![link](./images/link.png)</a>   
<code>melon.Font(size: [number](https://wiki.facepunch.com/gmod/number), font: [string](https://wiki.facepunch.com/gmod/string), weight: [number](https://wiki.facepunch.com/gmod/number)) -> [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | size | [number](https://wiki.facepunch.com/gmod/number) | Font size to be scaled |   
| 2 | font | [string](https://wiki.facepunch.com/gmod/string) | Optional, font to base the new font off of |   
| 3 | weight | [number](https://wiki.facepunch.com/gmod/number) | Optional, font weight |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | name | [string](https://wiki.facepunch.com/gmod/string) | Font identifier |   

</details>  

For use in 2d rendering hooks, create a font if it doesnt exist with the given size/fontname.  
</details>  
  
<details open>  
<summary><h2>melon.FontGenerator</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_fonts.lua#L119">![link](./images/link.png)</a>   
<code>melon.FontGenerator(font: [string](https://wiki.facepunch.com/gmod/string)) -> [melon.FontGeneratorObject](melon.FontGeneratorObject)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | font | [string](https://wiki.facepunch.com/gmod/string) | Font name for the generator to use |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | gen | [melon.FontGeneratorObject](melon.FontGeneratorObject) | [melon.FontGeneratorObject] that has the given font |   

</details>  
Creates a <a href="https://github.com/melonstuff/melonlib/wiki/melon#melonfontgeneratorobject">melon.FontGeneratorObject</a>, an object that allows you to use the font system to
consistently create fonts of the same font without constant config indexing.  
</details>  
  
<details open>  
<summary><h2>melon.Format</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/format/sh_stringformat.lua#L157">![link](./images/link.png)</a>   
> [!NOTE]  
> This is an alias of [melon.string.Format](https://github.com/melonstuff/melonlib/wiki/melon.string#melonstringformat)   
</details>  
  
<details open>  
<summary><h2>melon.GenerateSuperellipse</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_superellipse.lua#L16">![link](./images/link.png)</a>   
<code>melon.GenerateSuperellipse(n: [number](https://wiki.facepunch.com/gmod/number), x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number), w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number), resolution: [number](https://wiki.facepunch.com/gmod/number)) -> [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | n | [number](https://wiki.facepunch.com/gmod/number) | The number that defines the shape of the superellipse |   
| 2 | x | [number](https://wiki.facepunch.com/gmod/number) | X coordinate of the superellipse |   
| 3 | y | [number](https://wiki.facepunch.com/gmod/number) | Y coordinate of the superellipse |   
| 4 | w | [number](https://wiki.facepunch.com/gmod/number) | Width of the superellipse |   
| 5 | h | [number](https://wiki.facepunch.com/gmod/number) | Height of the superellipse |   
| 6 | resolution | [number](https://wiki.facepunch.com/gmod/number) | Resolution of the superellipse, defaults to 4, lower the number, higher the quality |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | poly | [table](https://wiki.facepunch.com/gmod/table) | Polygon table, for use with [surface.DrawPoly] |   

</details>  

Generates a superellipse or "squircle" polygon, see https://en.wikipedia.org/wiki/Superellipse  
</details>  
  
<details open>  
<summary><h2>melon.GenerateSuperellipseMesh</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_superellipse.lua#L55">![link](./images/link.png)</a>   
<code>melon.GenerateSuperellipseMesh(n: [number](https://wiki.facepunch.com/gmod/number), x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number), w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number), resolution: [number](https://wiki.facepunch.com/gmod/number)) -> [IMesh](https://wiki.facepunch.com/gmod/IMesh)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | n | [number](https://wiki.facepunch.com/gmod/number) | The number that defines the shape of the superellipse |   
| 2 | x | [number](https://wiki.facepunch.com/gmod/number) | X coordinate of the superellipse |   
| 3 | y | [number](https://wiki.facepunch.com/gmod/number) | Y coordinate of the superellipse |   
| 4 | w | [number](https://wiki.facepunch.com/gmod/number) | Width of the superellipse |   
| 5 | h | [number](https://wiki.facepunch.com/gmod/number) | Height of the superellipse |   
| 6 | resolution | [number](https://wiki.facepunch.com/gmod/number) | Resolution of the superellipse, defaults to 5, lower the number, higher the quality |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | mesh | [IMesh](https://wiki.facepunch.com/gmod/IMesh) | Mesh of the given superellipse |   

</details>  

Identical to <a href="https://github.com/melonstuff/melonlib/wiki/melon#melongeneratesuperellipse">melon.GenerateSuperellipse</a> except this generates a Mesh instead of a Polygon  
</details>  
  
<details open>  
<summary><h2>melon.GetPlayerAvatar</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_images.lua#L141">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.GetPlayerAvatar(stid64: [string](https://wiki.facepunch.com/gmod/string)) -> [IMaterial](https://wiki.facepunch.com/gmod/IMaterial)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | stid64 | [string](https://wiki.facepunch.com/gmod/string) | SteamID64 of the players avatar youd like to get |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | avatar | [IMaterial](https://wiki.facepunch.com/gmod/IMaterial) | Material of the players avatar, unreliable, will return nil if invalid |   

</details>  

Gets a players avatar image from the cache if it exists and initiates downloading it if not, dont use.  
</details>  
  
<details open>  
<summary><h2>melon.GradientBuilder</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L345">![link](./images/link.png)</a>   
<code>melon.GradientBuilder(id: [any](https://wiki.facepunch.com/gmod/any), colors: [table](https://wiki.facepunch.com/gmod/table)) -> [melon.GradientBuilderObj](melon.GradientBuilderObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | id | [any](https://wiki.facepunch.com/gmod/any) | The identifier for the builder |   
| 2 | colors | [table](https://wiki.facepunch.com/gmod/table) | A sequential table of {step:number, color:Color}, optional |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | builder | [melon.GradientBuilderObj](melon.GradientBuilderObj) | The gradient builder object |   

</details>  
Creates a <a href="https://github.com/melonstuff/melonlib/wiki/melon#melongradientbuilderobj">melon.GradientBuilderObj</a> object
The following example creates an image that looks like:
!invalidlink(img)(https://i.imgur.com/Nno9xEz.png)  
  
```lua  
local g = melon.GradientBuilder("some_identifier")
    :Step(0, Color(255, 0, 0))
    :Step(25, Color(255, 0, 255))
    :Step(75, Color(0, 255, 0))
    :Step(100, Color(0, 0, 255))
hook.Add("HUDPaint", "RenderGradient", function()
    g:Render(10, 10, 150, 150)
end )  
```  
</details>  
  
<details open>  
<summary><h2>melon.Grid</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_grid.lua#L123">![link](./images/link.png)</a>   
<code>melon.Grid(w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number)) -> [melon.GridObject](melon.GridObject)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | w | [number](https://wiki.facepunch.com/gmod/number) | Width to create the grid as |   
| 2 | h | [number](https://wiki.facepunch.com/gmod/number) | Height to create the grid as |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | grid | [melon.GridObject](melon.GridObject) | Grid object that was created |   

</details>  

Creates a <a href="https://github.com/melonstuff/melonlib/wiki/melon#melongridobject">melon.GridObject</a>  
</details>  
  
<details open>  
<summary><h2>melon.GroupBy</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_table.lua#L90">![link](./images/link.png)</a>   
<code>melon.GroupBy(iter: [func](https://wiki.facepunch.com/gmod/function), t: [table](https://wiki.facepunch.com/gmod/table), fn: [func](https://wiki.facepunch.com/gmod/function)) -> [any](https://wiki.facepunch.com/gmod/any)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | iter | [func](https://wiki.facepunch.com/gmod/function) | The iterator function to use. |   
| 2 | t | [table](https://wiki.facepunch.com/gmod/table) | The table to group. |   
| 3 | fn | [func](https://wiki.facepunch.com/gmod/function) | The reducer function. The function is passed the value, the key, and returns a boolean. |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | new | [any](https://wiki.facepunch.com/gmod/any) | A table of tables, containing the groups. |   

</details>  
Loops through `t` using `iter`. `fn` is expected to return a value for each iteration which will be used to group
the elements of the `iter`. The returned value is a table whose keys are those returned values from `fn`.  
</details>  
  
<details open>  
<summary><h2>melon.HTTP</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_delay_http.lua#L20">![link](./images/link.png)</a>   
<code>melon.HTTP(data: [HTTPRequest](https://wiki.facepunch.com/gmod/HTTPRequest))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | data | [HTTPRequest](https://wiki.facepunch.com/gmod/HTTPRequest) | Data to execute with |   

</details>  

Queues an HTTP request to run whenever available  
</details>  
  
<details open>  
<summary><h2>melon.Image</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_images.lua#L23">![link](./images/link.png)</a>   
<code>melon.Image(url: [string](https://wiki.facepunch.com/gmod/string), callback: [func](https://wiki.facepunch.com/gmod/function))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | url | [string](https://wiki.facepunch.com/gmod/string) | URL to the image to download |   
| 2 | callback | [func](https://wiki.facepunch.com/gmod/function) | Function to be called when download finished/image retrieved, called with IMaterial |   

</details>  

Remote image downloader and cache handler. Discord is unreliable, use imgur.  
</details>  
  
<details open>  
<summary><h2>melon.IsPromise</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_promise.lua#L296">![link](./images/link.png)</a>   
<code>melon.IsPromise(obj: [any](https://wiki.facepunch.com/gmod/any)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | obj | [any](https://wiki.facepunch.com/gmod/any) | The object to test |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | ispromise | [bool](https://wiki.facepunch.com/gmod/boolean) | Is this object a [melon.PromiseObj] |   

</details>  

Is the given object a promise?  
</details>  
  
<details open>  
<summary><h2>melon.IsPromiseError</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_promise.lua#L51">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.IsPromiseError(obj: [any](https://wiki.facepunch.com/gmod/any)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | obj | [any](https://wiki.facepunch.com/gmod/any) | Object ot test |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | iserr | [bool](https://wiki.facepunch.com/gmod/boolean) | Is this object a [melon.PromiseErrorObj] |   

</details>  

Tests if an object is a promise error  
</details>  
  
<details open>  
<summary><h2>melon.JMap</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_table.lua#L34">![link](./images/link.png)</a>   
<code>melon.JMap(iter: [func](https://wiki.facepunch.com/gmod/function), t: [table](https://wiki.facepunch.com/gmod/table), fn: [func](https://wiki.facepunch.com/gmod/function)) -> [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | iter | [func](https://wiki.facepunch.com/gmod/function) | The iterator function to use. |   
| 2 | t | [table](https://wiki.facepunch.com/gmod/table) | The table to map. |   
| 3 | fn | [func](https://wiki.facepunch.com/gmod/function) | The mapping function. The function is passed the value then the key, and is expected to return a new value. |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | new | [table](https://wiki.facepunch.com/gmod/table) | A table with the mapped elements. |   

</details>  
Implements the JavaScript style map function.
Maps a table to a new table, calling `fn` with every key/value pair.  
</details>  
  
<details open>  
<summary><h2>melon.Join</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_table.lua#L114">![link](./images/link.png)</a>   
<code>melon.Join(iter: [func](https://wiki.facepunch.com/gmod/function), t: [table](https://wiki.facepunch.com/gmod/table), sep: [string](https://wiki.facepunch.com/gmod/string)) -> [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | iter | [func](https://wiki.facepunch.com/gmod/function) | The iterator function to use. |   
| 2 | t | [table](https://wiki.facepunch.com/gmod/table) | The table to join. |   
| 3 | sep | [string](https://wiki.facepunch.com/gmod/string) | The reducer function. The function is passed the value, the key, and returns a boolean. |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | new | [string](https://wiki.facepunch.com/gmod/string) | The joined value. |   

</details>  

Loops through `t` using `iter` and concats each element into a string separated by `sep`.  
</details>  
  
<details open>  
<summary><h2>melon.KV2VK</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_table.lua#L131">![link](./images/link.png)</a>   
<code>melon.KV2VK(tbl: [table](https://wiki.facepunch.com/gmod/table)) -> [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | tbl | [table](https://wiki.facepunch.com/gmod/table) | Table to convert |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | new | [table](https://wiki.facepunch.com/gmod/table) | Converted table |   

</details>  

Inverts a tables keys and values (invalidlink(k) = v) into (invalidlink(v) = k) for every pair in the given table.  
</details>  
  
<details open>  
<summary><h2>melon.KillAdvise</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_advise.lua#L106">![link](./images/link.png)</a>   
<code>melon.KillAdvise(id: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | id | [number](https://wiki.facepunch.com/gmod/number) | The advisory ID to kill |   

</details>  

Removes the given advisory immediately  
</details>  
  
<details open>  
<summary><h2>melon.LoadDirectory</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/autorun/sh_melon_lib_init.lua#L50">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.LoadDirectory()</code>  

Loads a directory recursively, for core use  
</details>  
  
<details open>  
<summary><h2>melon.LoadModule</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_modules.lua#L84">![link](./images/link.png)</a>   
<code>melon.LoadModule(folder: [string](https://wiki.facepunch.com/gmod/string))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | folder | [string](https://wiki.facepunch.com/gmod/string) | Module folder name to load |   

</details>  

Loads a module from modules/ dynamically, reading __init__ and everything else.  
</details>  
  
<details open>  
<summary><h2>melon.Log</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_logging.lua#L51">![link](./images/link.png)</a>   
<code>melon.Log(level: [number](https://wiki.facepunch.com/gmod/number), fmt: [string](https://wiki.facepunch.com/gmod/string), fmtargs: [any](https://wiki.facepunch.com/gmod/any)...)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | level | [number](https://wiki.facepunch.com/gmod/number) | The log level |   
| 2 | fmt | [string](https://wiki.facepunch.com/gmod/string) | String format to log |   
| 3 | fmtargs | [any](https://wiki.facepunch.com/gmod/any)... | Arguments for the formatter |   

</details>  

Formats and logs a message, also calls the hook `Melon:Log` with the logdata  
</details>  
  
<details open>  
<summary><h2>melon.MODULE</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_modules.lua#L19">![link](./images/link.png)</a>   
<code>melon.MODULE(name: [string](https://wiki.facepunch.com/gmod/string)) -> [melon.MODULEOBJ](melon.MODULEOBJ)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | name | [string](https://wiki.facepunch.com/gmod/string) | Module to get the object of |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | mod | [melon.MODULEOBJ](melon.MODULEOBJ) | Module object of the name |   

</details>  

Get the <a href="https://github.com/melonstuff/melonlib/wiki/melon#melonmoduleobj">melon.MODULEOBJ</a> of the given name if it exists.  
</details>  
  
<details open>  
<summary><h2>melon.Map</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_table.lua#L11">![link](./images/link.png)</a>   
<code>melon.Map(tbl: [table](https://wiki.facepunch.com/gmod/table), fn: [func](https://wiki.facepunch.com/gmod/function)) -> [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | tbl | [table](https://wiki.facepunch.com/gmod/table) | Table to map |   
| 2 | fn | [func](https://wiki.facepunch.com/gmod/function) | Function that takes k,v and returns a new k,v |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | new | [table](https://wiki.facepunch.com/gmod/table) | Table created by the mapper |   

</details>  

Maps a table to a new table, calling func with every key and value.  
</details>  
  
<details open>  
<summary><h2>melon.Material</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_matcache.lua#L14">![link](./images/link.png)</a>   
<code>melon.Material(path: [string](https://wiki.facepunch.com/gmod/string), opts: [string](https://wiki.facepunch.com/gmod/string)) -> [IMaterial](https://wiki.facepunch.com/gmod/IMaterial)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | path | [string](https://wiki.facepunch.com/gmod/string) | Path to the image |   
| 2 | opts | [string](https://wiki.facepunch.com/gmod/string) | Optional, Options to give the material, identical to [Material]'s second arg |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | name | [IMaterial](https://wiki.facepunch.com/gmod/IMaterial) | Material to the path given |   

</details>  

Automatically caches and returns materials, helper function for rendering hooks, identical to invalidlink(Material) except cached  
</details>  
  
<details open>  
<summary><h2>melon.NewStream</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_stream.lua#L96">![link](./images/link.png)</a>   
<code>melon.NewStream() -> [melon.STREAM](melon.STREAM)</code>  
<details><summary>Argument and Return information</summary>
  
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | stream | [melon.STREAM](melon.STREAM) | The new stream |   

</details>  

Creates a new <a href="https://github.com/melonstuff/melonlib/wiki/melon#melonstream">melon.STREAM</a> object, initialized without any data  
</details>  
  
<details open>  
<summary><h2>melon.Pack</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_table.lua#L166">![link](./images/link.png)</a>   
<code>melon.Pack(args: [any](https://wiki.facepunch.com/gmod/any)...) -> [number](https://wiki.facepunch.com/gmod/number), [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | args | [any](https://wiki.facepunch.com/gmod/any)... | The varargs to pack. |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | length | [number](https://wiki.facepunch.com/gmod/number) | The length of the varargs. |   
| 2 | args | [table](https://wiki.facepunch.com/gmod/table) | A table containing the passed varargs. |   

</details>  

Takes a variable length of arguments and packs them into a table while also returning the length.  
</details>  
  
<details open>  
<summary><h2>melon.ParseCommandArgs</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_concommand.lua#L17">![link](./images/link.png)</a>   
<code>melon.ParseCommandArgs([string](https://wiki.facepunch.com/gmod/string), flags?: [table](https://wiki.facepunch.com/gmod/table)<[string](https://wiki.facepunch.com/gmod/string), [number](https://wiki.facepunch.com/gmod/number)>) -> [table](https://wiki.facepunch.com/gmod/table)<[string](https://wiki.facepunch.com/gmod/string)>, [table](https://wiki.facepunch.com/gmod/table)<[string](https://wiki.facepunch.com/gmod/string), [table](https://wiki.facepunch.com/gmod/table)<[string](https://wiki.facepunch.com/gmod/string)>></code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | string | [string](https://wiki.facepunch.com/gmod/string) | Input string |   
| 2 | flags? | [table](https://wiki.facepunch.com/gmod/table)<[string](https://wiki.facepunch.com/gmod/string), [number](https://wiki.facepunch.com/gmod/number)> | Options for flag handling |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | args | [table](https://wiki.facepunch.com/gmod/table)<[string](https://wiki.facepunch.com/gmod/string)> | Arguments given |   
| 2 | flags | [table](https://wiki.facepunch.com/gmod/table)<[string](https://wiki.facepunch.com/gmod/string), [table](https://wiki.facepunch.com/gmod/table)<[string](https://wiki.facepunch.com/gmod/string)>> | Flags given |   

</details>  
Parse command arguments from `concommand.Add`
Turns `argstr` into a set of arguments and flags
Flags are prefixed with `--` and consume however many arguments are passed or 0 if not specified by the options
If no options are given, accepts all  
</details>  
  
<details open>  
<summary><h2>melon.ParseURL</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_url_parse.lua#L65">![link](./images/link.png)</a>   
<code>melon.ParseURL(url: [string](https://wiki.facepunch.com/gmod/string)) -> [melon.URL](melon.URL)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | url | [string](https://wiki.facepunch.com/gmod/string) | The URL to parse |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | url | [melon.URL](melon.URL) | The parsed URL object |   

</details>  
Parses a string URL into a <a href="https://github.com/melonstuff/melonlib/wiki/melon#melonurl">melon.URL</a> object or nil if it failed
This function is slow, cache its results, also its only really designed for http/https URLs  
</details>  
  
<details open>  
<summary><h2>melon.ParseVersion</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sv_update.lua#L11">![link](./images/link.png)</a>   
<code>melon.ParseVersion(text: [string](https://wiki.facepunch.com/gmod/string)) -> [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | text | [string](https://wiki.facepunch.com/gmod/string) | A string of 3 parts separated by . |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | vers | [table](https://wiki.facepunch.com/gmod/table) | Table that contains 3 members, major, minor and patch |   

</details>  

Parses a string in the format major.minor.patch, 1.0.0, 45.56.67 into the version itself  
</details>  
  
<details open>  
<summary><h2>melon.PostLoad</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_postload.lua#L12">![link](./images/link.png)</a>   
<code>melon.PostLoad(fn: [func](https://wiki.facepunch.com/gmod/function))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | fn | [func](https://wiki.facepunch.com/gmod/function) | Function to call post load |   

</details>  

Call a function post load, needed because of load order issues  
</details>  
  
<details open>  
<summary><h2>melon.ProcessExtras</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_modules.lua#L50">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.ProcessExtras()</code>  

Processes the `extras` parameter of a Module Manifest  
</details>  
  
<details open>  
<summary><h2>melon.Profile</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_profile.lua#L9">![link](./images/link.png)</a>   
<code>melon.Profile()</code>  

Unsure how functional this actually is.  
</details>  
  
<details open>  
<summary><h2>melon.Promise</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_promise.lua#L371">![link](./images/link.png)</a>   
<code>melon.Promise(executor: [fn](https://wiki.facepunch.com/gmod/function)) -> [melon.PromiseObj](melon.PromiseObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | executor | [fn](https://wiki.facepunch.com/gmod/function) | The promise executor function |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | promise | [melon.PromiseObj](melon.PromiseObj) | The created promise |   

</details>  

Creates a promise  
</details>  
  
<details open>  
<summary><h2>melon.PromiseError</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_promise.lua#L64">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.PromiseError(options: [table](https://wiki.facepunch.com/gmod/table)) -> [melon.PromiseErrorObj](melon.PromiseErrorObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | options | [table](https://wiki.facepunch.com/gmod/table) | Object ot test |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | obj | [melon.PromiseErrorObj](melon.PromiseErrorObj) | The promise error |   

</details>  

Creates a <a href="https://github.com/melonstuff/melonlib/wiki/melon#melonpromiseerrorobj">melon.PromiseErrorObj</a>  
</details>  
  
<details open>  
<summary><h2>melon.PromiseWithTraceback</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_promise.lua#L311">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.PromiseWithTraceback(traceback: [string](https://wiki.facepunch.com/gmod/string), executor: [fn](https://wiki.facepunch.com/gmod/function), parent?: [melon.PromiseObj](melon.PromiseObj)) -> [melon.PromiseObj](melon.PromiseObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | traceback | [string](https://wiki.facepunch.com/gmod/string) | Traceback that this promise is at |   
| 2 | executor | [fn](https://wiki.facepunch.com/gmod/function) | The promise executor function |   
| 3 | parent? | [melon.PromiseObj](melon.PromiseObj) | The parent promise |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | promise | [melon.PromiseObj](melon.PromiseObj) | The created promise |   

</details>  

Creates a promise with a user defined traceback  
</details>  
  
<details open>  
<summary><h2>melon.QuickSerialize</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_quick_serialize.lua#L13">![link](./images/link.png)</a>   
<code>melon.QuickSerialize(tbl: [table](https://wiki.facepunch.com/gmod/table)) -> [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | tbl | [table](https://wiki.facepunch.com/gmod/table) | Table to serialize |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | str | [string](https://wiki.facepunch.com/gmod/string) | Serialized table |   

</details>  
Serializes a table very simply, only allows string keys and values
format is key::'value;key2::'value2;  
</details>  
  
<details open>  
<summary><h2>melon.Reduce</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_table.lua#L53">![link](./images/link.png)</a>   
<code>melon.Reduce(iter: [func](https://wiki.facepunch.com/gmod/function), t: [table](https://wiki.facepunch.com/gmod/table), fn: [func](https://wiki.facepunch.com/gmod/function), initial_value: [any](https://wiki.facepunch.com/gmod/any)) -> [any](https://wiki.facepunch.com/gmod/any)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | iter | [func](https://wiki.facepunch.com/gmod/function) | The iterator function to use. |   
| 2 | t | [table](https://wiki.facepunch.com/gmod/table) | The table to reduce. |   
| 3 | fn | [func](https://wiki.facepunch.com/gmod/function) | The reducer function. The function is passed the current value, the value, the key, and returns the next value. |   
| 4 | initial_value | [any](https://wiki.facepunch.com/gmod/any) | The initial value passed to `fn`. |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | new | [any](https://wiki.facepunch.com/gmod/any) | The reduced value. |   

</details>  

Performs a reduction on the given `iter` with the given `fn`.  
</details>  
  
<details open>  
<summary><h2>melon.ReloadAll</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L254">![link](./images/link.png)</a>   
<code>melon.ReloadAll()</code>  

Reloads melonlib, only functions post gamemode loaded  
</details>  
  
<details open>  
<summary><h2>melon.ResolvedPromise</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_promise.lua#L383">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.ResolvedPromise() -> [melon.PromiseObj](melon.PromiseObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | promise | [melon.PromiseObj](melon.PromiseObj) | The resolved promise |   

</details>  

Creates a resolved promise  
</details>  
  
<details open>  
<summary><h2>melon.RunAllPromises</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_promise.lua#L394">![link](./images/link.png)</a>   
<code>melon.RunAllPromises(promises: [table](https://wiki.facepunch.com/gmod/table))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | promises | [table](https://wiki.facepunch.com/gmod/table) | The table of promises |   

</details>  

Runs a table of <a href="https://github.com/melonstuff/melonlib/wiki/melon#melonpromiseobj">melon.PromiseObj</a>es  
</details>  
  
<details open>  
<summary><h2>melon.SanitizeURL</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_url.lua#L28">![link](./images/link.png)</a>   
<code>melon.SanitizeURL(url: [string](https://wiki.facepunch.com/gmod/string)) -> [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | url | [string](https://wiki.facepunch.com/gmod/string) | URL to sanitize |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | new | [string](https://wiki.facepunch.com/gmod/string) | Sanitized URL |   

</details>  

Sanitize a URL for use in filenames, literally only allows alpha characters  
</details>  
  
<details open>  
<summary><h2>melon.Scale</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_scaling.lua#L26">![link](./images/link.png)</a>   
<code>melon.Scale(numin: [number](https://wiki.facepunch.com/gmod/number)) -> [number](https://wiki.facepunch.com/gmod/number)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | numin | [number](https://wiki.facepunch.com/gmod/number) | Number to scale |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | numout | [number](https://wiki.facepunch.com/gmod/number) | Scaled number |   

</details>  

Scales a number based on invalidlink(ScrH) / 1080  
</details>  
  
<details open>  
<summary><h2>melon.ScaleBy</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_scaling.lua#L11">![link](./images/link.png)</a>   
<code>melon.ScaleBy(by: [number](https://wiki.facepunch.com/gmod/number)) -> [func](https://wiki.facepunch.com/gmod/function)(by: [number](https://wiki.facepunch.com/gmod/number)) -> [number](https://wiki.facepunch.com/gmod/number)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | by | [number](https://wiki.facepunch.com/gmod/number) | Number to scale by |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | func | [func](https://wiki.facepunch.com/gmod/function)(by: [number](https://wiki.facepunch.com/gmod/number)) -> [number](https://wiki.facepunch.com/gmod/number) | Function that scales by the given factor |   

</details>  

Creates a function to scale a number by  
</details>  
  
<details open>  
<summary><h2>melon.ScaleN</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_scaling.lua#L39">![link](./images/link.png)</a>   
<code>melon.ScaleN(numin: [number](https://wiki.facepunch.com/gmod/number)...) -> [number](https://wiki.facepunch.com/gmod/number)...</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | numin | [number](https://wiki.facepunch.com/gmod/number)... | Vararg numbers to scale |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | numout | [number](https://wiki.facepunch.com/gmod/number)... | Unpacked scaled numbers |   

</details>  

Scales multiple numbers  
</details>  
  
<details open>  
<summary><h2>melon.SpecialFont</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_fonts.lua#L53">![link](./images/link.png)</a>   
<code>melon.SpecialFont(size: [number](https://wiki.facepunch.com/gmod/number), [FontData](https://wiki.facepunch.com/gmod/FontData)) -> [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | size | [number](https://wiki.facepunch.com/gmod/number) | Font size |   
| 2 | FontData | [FontData](https://wiki.facepunch.com/gmod/FontData) | Options to give the font |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | name | [string](https://wiki.facepunch.com/gmod/string) | Font identifier |   

</details>  
Same as <a href="https://github.com/melonstuff/melonlib/wiki/melon#melonfont">melon.Font</a> except creates it with a invalidlink(FontData) table instead of a font name.
Dont use in rendering hooks as it is exponentially slower  
</details>  
  
<details open>  
<summary><h2>melon.StackOverflowProtection</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L275">![link](./images/link.png)</a>   
<code>melon.StackOverflowProtection(id: [any](https://wiki.facepunch.com/gmod/any)) -> [bool](https://wiki.facepunch.com/gmod/boolean)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | id | [any](https://wiki.facepunch.com/gmod/any) | Identifier used for tracking |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | run | [bool](https://wiki.facepunch.com/gmod/boolean) | Should the loop stop |   

</details>  

Tracks a loop with the given id to prevent stack overflows, nothing fancy.  
</details>  
  
<details open>  
<summary><h2>melon.SubTable</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_table.lua#L147">![link](./images/link.png)</a>   
<code>melon.SubTable(tbl: [table](https://wiki.facepunch.com/gmod/table), from: [number](https://wiki.facepunch.com/gmod/number), to: [number](https://wiki.facepunch.com/gmod/number)) -> [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | tbl | [table](https://wiki.facepunch.com/gmod/table) | Table to get the subtable of |   
| 2 | from | [number](https://wiki.facepunch.com/gmod/number) | Starting index |   
| 3 | to | [number](https://wiki.facepunch.com/gmod/number) | Ending index |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | sub | [table](https://wiki.facepunch.com/gmod/table) | Subtable of the given arguments |   

</details>  

Gets a subtable of the given table from the range of from to to, think string.sub()  
</details>  
  
<details open>  
<summary><h2>melon.TestGradient</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L375">![link](./images/link.png)</a>   
<code>melon.TestGradient() -> [melon.GradientBuilderObj](melon.GradientBuilderObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | builder | [melon.GradientBuilderObj](melon.GradientBuilderObj) | The test gradient |   

</details>  

Creates a standardized test gradient  
</details>  
  
<details open>  
<summary><h2>melon.TextGradient</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L415">![link](./images/link.png)</a>   
<code>melon.TextGradient(text: [string](https://wiki.facepunch.com/gmod/string), font: [string](https://wiki.facepunch.com/gmod/string), x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number), colors: [table](https://wiki.facepunch.com/gmod/table), local_to: [Panel](https://wiki.facepunch.com/gmod/Panel), rotation: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | text | [string](https://wiki.facepunch.com/gmod/string) | The text to render |   
| 2 | font | [string](https://wiki.facepunch.com/gmod/string) | The font of the text |   
| 3 | x | [number](https://wiki.facepunch.com/gmod/number) | The X coord to render it at |   
| 4 | y | [number](https://wiki.facepunch.com/gmod/number) | The Y coord to render it at |   
| 5 | colors | [table](https://wiki.facepunch.com/gmod/table) | A sequential table of {step:number, color:Color} |   
| 6 | local_to | [Panel](https://wiki.facepunch.com/gmod/Panel) | Position this gradient local to this panel, will also clip to it |   
| 7 | rotation | [number](https://wiki.facepunch.com/gmod/number) | Rotation of the gradient, optional |   

</details>  

Renders a piece of gradient text  
  
```lua  
local c = {
    {0,   Color(84, 158, 200)},
    {35,  Color(101, 58, 192)},
    {70,  Color(143, 0, 255)},
    {90,  Color(152, 43, 138)},
    {100, Color(156, 62, 84)},
}
hook.Add("HUDPaint", "TextGradientRender", function()
    melon.TextGradient("Some Text", melon.Font(30), 10, 10, c)
end )  
```  
</details>  
  
<details open>  
<summary><h2>melon.URLExtension</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_url.lua#L13">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.URLExtension(url: [string](https://wiki.facepunch.com/gmod/string)) -> [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | url | [string](https://wiki.facepunch.com/gmod/string) | URL to get the file extension of |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | ext | [string](https://wiki.facepunch.com/gmod/string) | Extension of the URL given |   

</details>  

Gets the extension of a url, relic of the ancient past, dont use.  
</details>  
  
<details open>  
<summary><h2>melon.UnscaledFont</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_fonts.lua#L79">![link](./images/link.png)</a>   
<code>melon.UnscaledFont(size: [number](https://wiki.facepunch.com/gmod/number), font: [string](https://wiki.facepunch.com/gmod/string)) -> [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | size | [number](https://wiki.facepunch.com/gmod/number) | Font size raw |   
| 2 | font | [string](https://wiki.facepunch.com/gmod/string) | Optional, font to base the new font off of |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | name | [string](https://wiki.facepunch.com/gmod/string) | Font identifier |   

</details>  

Same as <a href="https://github.com/melonstuff/melonlib/wiki/melon#melonfont">melon.Font</a> except the size is unscale.  
</details>  
  
<details open>  
<summary><h2>melon.XPack</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_table.lua#L182">![link](./images/link.png)</a>   
<code>melon.XPack(success: [bool](https://wiki.facepunch.com/gmod/boolean), args: [any](https://wiki.facepunch.com/gmod/any)...) -> [number](https://wiki.facepunch.com/gmod/number), [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | success | [bool](https://wiki.facepunch.com/gmod/boolean) | The success value to forward. |   
| 2 | args | [any](https://wiki.facepunch.com/gmod/any)... | The varargs to pack. |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | length | [number](https://wiki.facepunch.com/gmod/number) | The length of the varargs. |   
| 2 | args | [table](https://wiki.facepunch.com/gmod/table) | A table containing the passed varargs. |   

</details>  
Takes a variable length of arguments and packs them into a table while also returning the length.
This function also forwards an initial `success` value separately of the rest of the varargs.  
</details>  
  
<details open>  
<summary><h2>melon.__file__</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_files.lua#L9">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.__file__()</code>  

If you dont understand the source for this, dont use it.  
</details>  
  
<details open>  
<summary><h2>melon.__file_contents__</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_files.lua#L19">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.__file_contents__()</code>  

If you dont understand the source for this, dont use it.  
</details>  
  
<details open>  
<summary><h2>melon.__file_state__</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_files.lua#L29">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.__file_state__()</code>  

If you dont understand the source for this, dont use it.  
</details>  
  
<details open>  
<summary><h2>melon.__load</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/autorun/sh_melon_lib_init.lua#L117">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.__load()</code>  

Loads everything in the library  
</details>  
  
<details open>  
<summary><h2>melon.attr</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_function_attributes.lua#L11">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.attr()</code>  

Weird experiment thats not really used, dont use.  
</details>  
  
<details open>  
<summary><h2>melon.clr</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L95">![link](./images/link.png)</a>   
<code>melon.clr()</code>  

"Clears" the console by spamming newlines, only functions post gamemode loaded  
</details>  
  
# Classes  
<details open>  
<summary><h2>melon.FontGeneratorObject</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_fonts.lua#L108">![link](./images/link.png)</a>   

Font Generator Object  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_fonts.lua#L152">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.FontGeneratorObject:Unscaled</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_fonts.lua#L152">![link](./images/link.png)</a>   
<code>melon.FontGeneratorObject:Unscaled(size: [number](https://wiki.facepunch.com/gmod/number), weight: [number](https://wiki.facepunch.com/gmod/number)) -> [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | size | [number](https://wiki.facepunch.com/gmod/number) | Font size |   
| 2 | weight | [number](https://wiki.facepunch.com/gmod/number) | Font weight |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | font | [string](https://wiki.facepunch.com/gmod/string) | Font identifier |   

</details>  

Identical to <a href="https://github.com/melonstuff/melonlib/wiki/melon.FontGeneratorObject#melonfontgeneratorobjectfont">melon.FontGeneratorObject:Font</a> except unscaled  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_fonts.lua#L170">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.FontGeneratorObject:Preprocess</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_fonts.lua#L170">![link](./images/link.png)</a>   
<code>melon.FontGeneratorObject:Preprocess(size: [number](https://wiki.facepunch.com/gmod/number), font: [string](https://wiki.facepunch.com/gmod/string), weight: [number](https://wiki.facepunch.com/gmod/number)) -> [number](https://wiki.facepunch.com/gmod/number), [number](https://wiki.facepunch.com/gmod/number), [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | size | [number](https://wiki.facepunch.com/gmod/number) | Size of the wanted font |   
| 2 | font | [string](https://wiki.facepunch.com/gmod/string) | Font of the wanted font |   
| 3 | weight | [number](https://wiki.facepunch.com/gmod/number) | Weight of the wanted font |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | size | [number](https://wiki.facepunch.com/gmod/number) | New size of the wanted font |   
| 2 | weight | [number](https://wiki.facepunch.com/gmod/number) | New font of the wanted font |   
| 3 | font | [string](https://wiki.facepunch.com/gmod/string) | New weight of the wanted font |   

</details>  
Called every time a font is wanted
This is to be used to adjust font sizes globally, or whatever else you need  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_fonts.lua#L138">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.FontGeneratorObject:Font</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_fonts.lua#L138">![link](./images/link.png)</a>   
<code>melon.FontGeneratorObject:Font(size: [number](https://wiki.facepunch.com/gmod/number), weight: [number](https://wiki.facepunch.com/gmod/number)) -> [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | size | [number](https://wiki.facepunch.com/gmod/number) | Font size to be scaled |   
| 2 | weight | [number](https://wiki.facepunch.com/gmod/number) | Font weight |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | font | [string](https://wiki.facepunch.com/gmod/string) | Font identifier |   

</details>  

Creates a new font with the given size and font from the object  
</details>  
</details>  
  
<details open>  
<summary><h2>melon.GradientBuilderObj</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L9">![link](./images/link.png)</a>   
A multi-stage gradient builder objects
This makes a mesh and keeps a reference to it, make it once  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L18">![link](./images/link.png)</a> ![internal](./images/internal.png) <details open>  
<summary><h2>melon.GradientBuilderObj:Init</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L18">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.GradientBuilderObj:Init()</code>  
  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L163">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.GradientBuilderObj:Render</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L163">![link](./images/link.png)</a>   
<code>melon.GradientBuilderObj:Render(x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number), w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number), ign?: [bool](https://wiki.facepunch.com/gmod/boolean))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | x | [number](https://wiki.facepunch.com/gmod/number) | X coordinate to render this gradient at |   
| 2 | y | [number](https://wiki.facepunch.com/gmod/number) | Y coordinate to render this gradient at |   
| 3 | w | [number](https://wiki.facepunch.com/gmod/number) | Width of the gradient |   
| 4 | h | [number](https://wiki.facepunch.com/gmod/number) | Height of the gradient |   
| 5 | ign? | [bool](https://wiki.facepunch.com/gmod/boolean) | Ignore the offset of [melon.GradientBuilderObj:LocalTo] |   

</details>  

Renders the gradient to the screen at the given position  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L113">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.GradientBuilderObj:Reset</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L113">![link](./images/link.png)</a>   
<code>melon.GradientBuilderObj:Reset() -> [self](melon.GradientBuilderObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | self | [self](melon.GradientBuilderObj) | The gradbuilder |   

</details>  

Resets all steps, if you dont do this and you add steps every frame you will cause a crash  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L69">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.GradientBuilderObj:ColorMod</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L69">![link](./images/link.png)</a>   
<code>melon.GradientBuilderObj:ColorMod(tl: [Color](https://wiki.facepunch.com/gmod/Color), tr: [Color](https://wiki.facepunch.com/gmod/Color), bl: [Color](https://wiki.facepunch.com/gmod/Color), br: [Color](https://wiki.facepunch.com/gmod/Color)) -> [self](melon.GradientBuilderObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | tl | [Color](https://wiki.facepunch.com/gmod/Color) | Top left color |   
| 2 | tr | [Color](https://wiki.facepunch.com/gmod/Color) | Top right color |   
| 3 | bl | [Color](https://wiki.facepunch.com/gmod/Color) | Bottom left color |   
| 4 | br | [Color](https://wiki.facepunch.com/gmod/Color) | Bottom right color |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | self | [self](melon.GradientBuilderObj) | The gradbuilder |   

</details>  

Modifies the color of a certain quadrant of the gradient  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L46">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.GradientBuilderObj:Alpha</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L46">![link](./images/link.png)</a>   
<code>melon.GradientBuilderObj:Alpha(tl: [number](https://wiki.facepunch.com/gmod/number), tr: [number](https://wiki.facepunch.com/gmod/number), bl: [number](https://wiki.facepunch.com/gmod/number), br: [number](https://wiki.facepunch.com/gmod/number)) -> [self](melon.GradientBuilderObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | tl | [number](https://wiki.facepunch.com/gmod/number) | Top left alpha |   
| 2 | tr | [number](https://wiki.facepunch.com/gmod/number) | Top right alpha |   
| 3 | bl | [number](https://wiki.facepunch.com/gmod/number) | Bottom left alpha |   
| 4 | br | [number](https://wiki.facepunch.com/gmod/number) | Bottom right alpha |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | self | [self](melon.GradientBuilderObj) | The gradbuilder |   

</details>  
Determines the alpha of the different quadrants
Due to how vertexalpha works, this is useless at the moment
I'm finding a way to work around this though, potentially with OverrideBlend  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L130">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.GradientBuilderObj:LocalTo</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L130">![link](./images/link.png)</a>   
<code>melon.GradientBuilderObj:LocalTo(panel: [Panel](https://wiki.facepunch.com/gmod/Panel)) -> [self](melon.GradientBuilderObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | panel | [Panel](https://wiki.facepunch.com/gmod/Panel) | The panel that this gradient is local to |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | self | [self](melon.GradientBuilderObj) | The gradbuilder |   

</details>  
Tells the gradient to render at a position local to this panel
Instead of 0,0 being -x,-y, it will be x,y, where x,y is the LocalToScreen pos of the panel  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L244">![link](./images/link.png)</a> ![internal](./images/internal.png) <details open>  
<summary><h2>melon.GradientBuilderObj:Build</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L244">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.GradientBuilderObj:Build(x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number), w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | x | [number](https://wiki.facepunch.com/gmod/number) | X coordinate to build the mesh to |   
| 2 | y | [number](https://wiki.facepunch.com/gmod/number) | Y coordinate to build the mesh to |   
| 3 | w | [number](https://wiki.facepunch.com/gmod/number) | Width of the gradient |   
| 4 | h | [number](https://wiki.facepunch.com/gmod/number) | Height of the gradient |   

</details>  
Builds the gradient into an invalidlink(IMesh) and renders it once
This function is expensive, not super, but considerably  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L225">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.GradientBuilderObj:Invalidate</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L225">![link](./images/link.png)</a>   
<code>melon.GradientBuilderObj:Invalidate()</code>  

Invalidates the current mesh, causing it to rebuild  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L205">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.GradientBuilderObj:Material</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L205">![link](./images/link.png)</a>   
<code>melon.GradientBuilderObj:Material() -> [IMaterial](https://wiki.facepunch.com/gmod/IMaterial)</code>  
<details><summary>Argument and Return information</summary>
  
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | mat | [IMaterial](https://wiki.facepunch.com/gmod/IMaterial) | The material of the gradient |   

</details>  

Renders the gradient to a material and returns it  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L96">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.GradientBuilderObj:Step</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L96">![link](./images/link.png)</a>   
<code>melon.GradientBuilderObj:Step(perc: [number](https://wiki.facepunch.com/gmod/number), color: [Color](https://wiki.facepunch.com/gmod/Color)) -> [self](melon.GradientBuilderObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | perc | [number](https://wiki.facepunch.com/gmod/number) | The % of where this step is |   
| 2 | color | [Color](https://wiki.facepunch.com/gmod/Color) | The color of this step |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | self | [self](melon.GradientBuilderObj) | The gradbuilder |   

</details>  

Adds a step to the gradient with the given %  
  
```lua  
melon.GradientBuilder()
:Step(0,   red)   --- 0%
:Step(50,  green) --- 50%
:Step(100, blue)  --- 100%  
```  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L145">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.GradientBuilderObj:Vertical</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L145">![link](./images/link.png)</a>   
<code>melon.GradientBuilderObj:Vertical(vertical: [bool](https://wiki.facepunch.com/gmod/boolean)) -> [self](melon.GradientBuilderObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | vertical | [bool](https://wiki.facepunch.com/gmod/boolean) | Vertical (true) or horizontal (false) |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | self | [self](melon.GradientBuilderObj) | The gradbuilder |   

</details>  

Should this gradient be top to bottom instead of left to right?  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L313">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.GradientBuilderObj:ToCSS</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_gradients.lua#L313">![link](./images/link.png)</a>   
<code>melon.GradientBuilderObj:ToCSS() -> [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | css | [string](https://wiki.facepunch.com/gmod/string) | The css repr |   

</details>  

Generates a `linear-gradient()` CSS function call that correlates to this gradient ingame  
</details>  
</details>  
  
<details open>  
<summary><h2>melon.GridObject</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_grid.lua#L12">![link](./images/link.png)</a>   

Grid Object Class  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_grid.lua#L86">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.GridObject:Increment</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_grid.lua#L86">![link](./images/link.png)</a>   
<code>melon.GridObject:Increment(x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | x | [number](https://wiki.facepunch.com/gmod/number) | X to get |   
| 2 | y | [number](https://wiki.facepunch.com/gmod/number) | Y to get |   

</details>  

Increments the value at the given coord  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_grid.lua#L36">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.GridObject:GetSize</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_grid.lua#L36">![link](./images/link.png)</a>   
<code>melon.GridObject:GetSize() -> [number](https://wiki.facepunch.com/gmod/number), [number](https://wiki.facepunch.com/gmod/number)</code>  
<details><summary>Argument and Return information</summary>
  
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | w | [number](https://wiki.facepunch.com/gmod/number) | Width of the object |   
| 2 | h | [number](https://wiki.facepunch.com/gmod/number) | Height of the object |   

</details>  

Get the size of the grid  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_grid.lua#L50">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.GridObject:Set</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_grid.lua#L50">![link](./images/link.png)</a>   
<code>melon.GridObject:Set(x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number), val: [any](https://wiki.facepunch.com/gmod/any))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | x | [number](https://wiki.facepunch.com/gmod/number) | X to set |   
| 2 | y | [number](https://wiki.facepunch.com/gmod/number) | Y to set |   
| 3 | val | [any](https://wiki.facepunch.com/gmod/any) | Value to set the coord to |   

</details>  

Sets a value at X and Y to the given value  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_grid.lua#L22">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.GridObject:SetSize</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_grid.lua#L22">![link](./images/link.png)</a>   
<code>melon.GridObject:SetSize(w: [number](https://wiki.facepunch.com/gmod/number), h: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | w | [number](https://wiki.facepunch.com/gmod/number) | Width to set |   
| 2 | h | [number](https://wiki.facepunch.com/gmod/number) | Height to set |   

</details>  

Set the size of the grid  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_grid.lua#L102">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.GridObject:Update</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_grid.lua#L102">![link](./images/link.png)</a>   
<code>melon.GridObject:Update()</code>  

Updates the grid object  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_grid.lua#L69">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.GridObject:Get</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_grid.lua#L69">![link](./images/link.png)</a>   
<code>melon.GridObject:Get(x: [number](https://wiki.facepunch.com/gmod/number), y: [number](https://wiki.facepunch.com/gmod/number)) -> [any](https://wiki.facepunch.com/gmod/any)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | x | [number](https://wiki.facepunch.com/gmod/number) | X to get |   
| 2 | y | [number](https://wiki.facepunch.com/gmod/number) | Y to get |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | val | [any](https://wiki.facepunch.com/gmod/any) | Value of the coord |   

</details>  

Gets a value at the given coords  
</details>  
</details>  
  
<details open>  
<summary><h2>melon.MODULEOBJ</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_modules.lua#L32">![link](./images/link.png)</a>   

Defines a melonlib module  
#### Accessors  
All of these values have `Set*`/`Get*` methods for them. They can also be indexed by their name, `object.*`  
| Name | Type | Comment |   
| --- | --- | --- |   
| Name | [string](https://wiki.facepunch.com/gmod/string) | Name of the module |   
| ID | [string](https://wiki.facepunch.com/gmod/string) | Folder of the module |   
</details>  
  
<details open>  
<summary><h2>melon.PromiseErrorObj</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_promise.lua#L13">![link](./images/link.png)</a> ![internal](./images/internal.png)   

Describes an error returned from a promise  
</details>  
  
<details open>  
<summary><h2>melon.PromiseObj</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_promise.lua#L78">![link](./images/link.png)</a>   

A promise object  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_promise.lua#L157">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.PromiseObj:Next</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_promise.lua#L157">![link](./images/link.png)</a>   
<code>melon.PromiseObj:Next(success: [fn](https://wiki.facepunch.com/gmod/function), failure: [fn](https://wiki.facepunch.com/gmod/function)) -> [self](melon.PromiseObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | success | [fn](https://wiki.facepunch.com/gmod/function) | Function to call on success |   
| 2 | failure | [fn](https://wiki.facepunch.com/gmod/function) | Function to call on failure |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | self | [self](melon.PromiseObj) | The PromiseObj |   

</details>  

Attaches a success/and or failure handler.  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_promise.lua#L125">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.PromiseObj:Cancel</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sh_promise.lua#L125">![link](./images/link.png)</a>   
<code>melon.PromiseObj:Cancel()</code>  

Marks the Promise as cancelled, and cancels all consuming Promises.  
</details>  
</details>  
  
<details open>  
<summary><h2>melon.STREAM</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_stream.lua#L9">![link](./images/link.png)</a>   

Simple way to pass around a mutable string builder  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_stream.lua#L56">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.STREAM:WriteLn</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_stream.lua#L56">![link](./images/link.png)</a>   
<code>melon.STREAM:WriteLn(data: [string](https://wiki.facepunch.com/gmod/string)) -> [self](melon.STREAM)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | data | [string](https://wiki.facepunch.com/gmod/string) | The string to write to the buffer |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | self | [self](melon.STREAM) |  |   

</details>  

Appends a string to the end of the buffer, identical to <a href="https://github.com/melonstuff/melonlib/wiki/melon.STREAM#melonstreamwrite">melon.STREAM:Write</a> except it also appends a newline.  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_stream.lua#L28">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.STREAM:Write</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_stream.lua#L28">![link](./images/link.png)</a>   
<code>melon.STREAM:Write(data: [string](https://wiki.facepunch.com/gmod/string)) -> [self](melon.STREAM)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | data | [string](https://wiki.facepunch.com/gmod/string) | The string to write to the buffer |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | self | [self](melon.STREAM) |  |   

</details>  
Appends a string to the end of the buffer, uses the concatenation operator so if youre using this
for tables/objects remember to override this!  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_stream.lua#L83">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.STREAM:Append</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_stream.lua#L83">![link](./images/link.png)</a>   
<code>melon.STREAM:Append(stream: [melon.STREAM](melon.STREAM)) -> [self](melon.STREAM)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | stream | [melon.STREAM](melon.STREAM) | The stream to append, gets consumed |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | self | [self](melon.STREAM) |  |   

</details>  

Appends the given stream to the current stream  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_stream.lua#L68">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.STREAM:Consume()</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_stream.lua#L68">![link](./images/link.png)</a>   
<code>melon.STREAM:Consume()() -> [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | str | [string](https://wiki.facepunch.com/gmod/string) | The written string |   

</details>  

Gets the written string and resets the stream,  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_stream.lua#L43">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.STREAM:WriteFmt</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_stream.lua#L43">![link](./images/link.png)</a>   
<code>melon.STREAM:WriteFmt(fmt: [string](https://wiki.facepunch.com/gmod/string), [any](https://wiki.facepunch.com/gmod/any)...) -> [self](melon.STREAM)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | fmt | [string](https://wiki.facepunch.com/gmod/string) | String format to use, see [melon.string] for a reference |   
| 2 | any | [any](https://wiki.facepunch.com/gmod/any)... | Any values to be passed to the formatter |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | self | [self](melon.STREAM) |  |   

</details>  

Appends a <a href="https://github.com/melonstuff/melonlib/wiki/melon.string#melonstringformat">melon.string.Format</a> formatted string to the end of the buffer  
</details>  
</details>  
  
<details open>  
<summary><h2>melon.URL</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_url_parse.lua#L10">![link](./images/link.png)</a>   

A URL represented by its component parts  
#### Accessors  
All of these values have `Set*`/`Get*` methods for them. They can also be indexed by their name, `object.*`  
| Name | Type | Comment |   
| --- | --- | --- |   
| name | [type](https://wiki.facepunch.com/gmod/TYPE) | Description |   
</details>  
  
# DataClasses  
> [!NOTE]  
> DataClasses act as regular classes, except that they are virtual constructs used only one place, usually passing to or from functions.  
<details open>  
<summary><h2>melon.ADVISEINFO</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/cl_advise.lua#L31">![link](./images/link.png)</a>   
Information for advisories
All values are optional, (see <a href="https://github.com/melonstuff/melonlib/wiki/melon#melonadvisex">melon.AdviseX</a>)  
| Name | Type | Comment |   
| --- | --- | --- |   
| time | [number](https://wiki.facepunch.com/gmod/number) | Time to start at, `CurTime` |   
| text | [string](https://wiki.facepunch.com/gmod/string) | Text to display |   
| length | [number](https://wiki.facepunch.com/gmod/number) | Time in seconds to run |   
| dist | [number](https://wiki.facepunch.com/gmod/number) | How far to move total |   
| pos | [table](https://wiki.facepunch.com/gmod/table)<[number](https://wiki.facepunch.com/gmod/number)> | Table `(x, y)` to unpack into the position |   
| x | [number](https://wiki.facepunch.com/gmod/number) | X coordinate to display at |   
| y | [number](https://wiki.facepunch.com/gmod/number) | Y coordinate to display at |   
| xmul | [number](https://wiki.facepunch.com/gmod/number) | How far to move horizontally every frame |   
| ymul | [number](https://wiki.facepunch.com/gmod/number) | How far to move vertically every frame |   
| sinmul | [number](https://wiki.facepunch.com/gmod/number) | How strong should a sine wave for movement be |   
| xsin | [number](https://wiki.facepunch.com/gmod/number) | How strong should the sine wave be horizontally |   
| ysin | [number](https://wiki.facepunch.com/gmod/number) | How strong should the sine wave be vertically |   
| font | [string](https://wiki.facepunch.com/gmod/string) | Font name of the text |   
| color | [Color](https://wiki.facepunch.com/gmod/Color) | Color of the text |   
</details>  
  
<details open>  
<summary><h2>melon.LOGINFO</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_logging.lua#L198">![link](./images/link.png)</a>   

Information passed to and from the logger  
| Name | Type | Comment |   
| --- | --- | --- |   
| message | [string](https://wiki.facepunch.com/gmod/string) | Message passed to the logger, post format |   
| trace | [string](https://wiki.facepunch.com/gmod/string) | Traceback from the caller |   
| time | [number](https://wiki.facepunch.com/gmod/number) | Time from `os.time` from when the log was created |   
| level | [melon.LOG_](melon.LOG_) | Logging level |   
| handler | [fn](https://wiki.facepunch.com/gmod/function) | The handler function |   
| fmt_time | [string](https://wiki.facepunch.com/gmod/string) | The formatted time of when the logging took place |   
</details>  
  
# Enumerations  
<details>  
<summary><h2>melon.LOG_</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_logging.lua#L180">![link](./images/link.png)</a>   

Log types  
| Name | Description |   
| --- | --- |   
| LOG_IMPORTANT | Important, green text |   
| LOG_ERROR | Error, red text or an actual error on the client |   
| LOG_WARNING | A warning |   
| LOG_MESSAGE | A verbose message |   
</details>  
  
# Console Commands  
<details>  
<summary><h2>cleer</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/misc/sv_clearcmd.lua#L9">![link](./images/link.png)</a>   

"Clears" the console by spamming it with a bunch of empty space  
</details>  
  
<details>  
<summary><h2>melon_raw_reload</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/autorun/sh_melon_lib_init.lua#L190">![link](./images/link.png)</a>   

Reloads melonlib  
</details>  
  
<details>  
<summary><h2>melon_reload_fonts</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![client](./images/client.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/drawing/sh_fonts.lua#L182">![link](./images/link.png)</a> ![internal](./images/internal.png)   

Resets all fonts forcefully  
</details>  
  
# Hooks  
<details>  
<summary><h2>Melon:Debug</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/preload/sh_debug.lua#L29">![link](./images/link.png)</a>   
<code>Melon:Debug(time: [number](https://wiki.facepunch.com/gmod/number))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | time | [number](https://wiki.facepunch.com/gmod/number) | When the hook was ran, from `os.time`. |   

</details>  

Called when <a href="https://github.com/melonstuff/melonlib/wiki/melon#melondebug">melon.Debug</a> is called and should run  
</details>  
  
<details>  
<summary><h2>Melon:DoneLoading</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/autorun/sh_melon_lib_init.lua#L176">![link](./images/link.png)</a>   
<code>Melon:DoneLoading()</code>  

Called after MelonLib is done loading entirely  
  
```lua  
-- For using melonlib utilities from outside a module
local function load()
    AddCSLuaFile("some_cl_file.lua")
    if CLIENT then
        include("some_cl_file.lua")
    end
end
hook.Add("Melon:DoneLoading", load)
if melon then
    load()
end  
```  
</details>  
  
<details>  
<summary><h2>Melon:DoneLoading:Core</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/autorun/sh_melon_lib_init.lua#L136">![link](./images/link.png)</a>   
<code>Melon:DoneLoading:Core()</code>  

Called after the core is loaded but before any modules are loaded  
</details>  
  
<details>  
<summary><h2>Melon:DoneLoading:Modules</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/autorun/sh_melon_lib_init.lua#L152">![link](./images/link.png)</a>   
<code>Melon:DoneLoading:Modules()</code>  

Called after all modules are done loading  
</details>  
  
<details>  
<summary><h2>Melon:DoneLoading:PreLoad</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/autorun/sh_melon_lib_init.lua#L126">![link](./images/link.png)</a>   
<code>Melon:DoneLoading:PreLoad()</code>  

Called before the core any modules are loaded  
</details>  
  
<details>  
<summary><h2>Melon:NetSchema:Recv</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L40">![link](./images/link.png)</a>   
<code>Melon:NetSchema:Recv(data: [table](https://wiki.facepunch.com/gmod/table), ply: [Player](https://wiki.facepunch.com/gmod/PLAYER)) -> [bool](https://wiki.facepunch.com/gmod/boolean)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | data | [table](https://wiki.facepunch.com/gmod/table) | The data sent over the net message |   
| 2 | ply | [Player](https://wiki.facepunch.com/gmod/PLAYER) | If SERVER, then the player that sent it, otherwise nil |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | skip | [bool](https://wiki.facepunch.com/gmod/boolean) | If true, skip calling recv on the schema object |   

</details>  

Called when a NetSchema message is sent  
</details>  
  
<details>  
<summary><h2>Melon:NewFileDetected</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/autorun/sh_melon_lib_init.lua#L81">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>Melon:NewFileDetected()</code>  
  
</details>  
  
