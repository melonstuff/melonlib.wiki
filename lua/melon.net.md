**melon.net**
<hr>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net.lua#L14">![link](./images/link.png)</a>   

Network handlers and abstractions  
<a href="https://github.com/melonstuff/melonlib/wiki/melon">melon</a>  
# Members  
<details>  
<summary><h2>melon.net.Listeners</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net.lua#L22">![link](./images/link.png)</a>   

Table of all network listeners  
</details>  
  
# Functions  
<details open>  
<summary><h2>melon.net.AwaitNotify</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_notify.lua#L80">![link](./images/link.png)</a>   
<code>melon.net.AwaitNotify(id: [string](https://wiki.facepunch.com/gmod/string), on: [function](https://wiki.facepunch.com/gmod/function))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | id | [string](https://wiki.facepunch.com/gmod/string) | The identifier of the notification |   
| 2 | on | [function](https://wiki.facepunch.com/gmod/function) | The callback, called with the status and data passed from the server |   

</details>  

Awaits a notification from the server  
  
```lua  
local loading = true
melon.net.AwaitNotify("create_file", function(status)
    print("Status: ", status)
    loading = false
end )
net.Start("create_file")
net.WriteString("some.txt")
net.SendToServer()  
```  
</details>  
  
<details open>  
<summary><h2>melon.net.ClearAwait</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_notify.lua#L91">![link](./images/link.png)</a>   
<code>melon.net.ClearAwait(id: [string](https://wiki.facepunch.com/gmod/string))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | id | [string](https://wiki.facepunch.com/gmod/string) | The identifier of the notification |   

</details>  

Removes an await notification callback  
</details>  
  
<details open>  
<summary><h2>melon.net.Notify</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![server](./images/server.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_notify.lua#L53">![link](./images/link.png)</a>   
<code>melon.net.Notify(ply: [Player](https://wiki.facepunch.com/gmod/PLAYER), id: [string](https://wiki.facepunch.com/gmod/string), type: [melon.net.NOTIFY_](melon.net.NOTIFY_), data: [any](https://wiki.facepunch.com/gmod/any))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | ply | [Player](https://wiki.facepunch.com/gmod/PLAYER) | The player to notify |   
| 2 | id | [string](https://wiki.facepunch.com/gmod/string) | The string ID of the notification for callbacks on the client |   
| 3 | type | [melon.net.NOTIFY_](melon.net.NOTIFY_) | The notification type |   
| 4 | data | [any](https://wiki.facepunch.com/gmod/any) | Data to send to the client callback, uses net.WriteType so be careful |   

</details>  
Notifies a player of the completion of a serverside task
Paired with <a href="https://github.com/melonstuff/melonlib/wiki/melon.net#melonnetawaitnotify">melon.net.AwaitNotify</a>  
  
```lua  
net.Receive("create_file", function(_, ply)
    local name = net.ReadString()
    local f = file.Open(name, "w", "DATA")
    if not f then
        return melon.net.Notify(ply, "create_file", melon.net.NOTIFY_FAILURE)
    end
    f:Write("created!")
    f:Close()
    melon.net.Notify(ply, "create_file", melon.net.NOTIFY_SUCCESS)
end )  
```  
</details>  
  
<details open>  
<summary><h2>melon.net.Recv</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net.lua#L81">![link](./images/link.png)</a>   
> [!NOTE]  
> This is an alias of [melon.net.Watch](https://github.com/melonstuff/melonlib/wiki/melon.net#melonnetwatch)   
</details>  
  
<details open>  
<summary><h2>melon.net.Schema</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L91">![link](./images/link.png)</a>   
<code>melon.net.Schema(identifier: [string](https://wiki.facepunch.com/gmod/string)) -> [melon.net.SchemaObj](melon.net.SchemaObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | identifier | [string](https://wiki.facepunch.com/gmod/string) | String identifier for the schema |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | obj | [melon.net.SchemaObj](melon.net.SchemaObj) | The schema object |   

</details>  

Creates a new schema object  
  
```lua  
---- Creates and registers the schema
local schema = melon.net.Schema("unique_name")
    --- Contains a string
    :Value ("SomeString",  melon.net.TYPE_STRING)
    ---- And another schema
    :Schema("SomeSchema", "some_other_schema")
--- Called when the schema message gets recieved
function schema:Recv(sender)
    print(self.SomeString) -- "hi!"
    print(self.SomeSchema.TestString) -- "hello!"
    print(self.SomeSchema.TestInteger) -- nil
end
--- Registers another schema
melon.net.Schema("some_other_schema")
    --- Contains another string
    :Value("TestString",  melon.net.TYPE_STRING)
    --- Contains an optional integer
    :Value("TestInteger", melon.net.TYPE_INTEGER, true)
--- Due to this being used as a sub-schema, it does not need a recv assigned to it
schema:Send({
    SomeString = "hi!",
    SomeSchema = {
        TestString = "hello!",
        --- Omitting TestInteger
    }
}, player) --- Sending to `player`, if youre sending to the server from the client this can be omitted  
```  
</details>  
  
<details open>  
<summary><h2>melon.net.SchemaFromTable</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L107">![link](./images/link.png)</a>   
<code>melon.net.SchemaFromTable(name: [string](https://wiki.facepunch.com/gmod/string), tbl: [table](https://wiki.facepunch.com/gmod/table), done: [table](https://wiki.facepunch.com/gmod/table)) -> [melon.net.SchemaObj](melon.net.SchemaObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | name | [string](https://wiki.facepunch.com/gmod/string) | Name of the schema to be registered as |   
| 2 | tbl | [table](https://wiki.facepunch.com/gmod/table) | Table to make a schema out of |   
| 3 | done | [table](https://wiki.facepunch.com/gmod/table) | Table of already created schemas to avoid infinite recursion |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | obj | [melon.net.SchemaObj](melon.net.SchemaObj) | The schema object |   

</details>  
Makes a schema from the given table with the types of values given
Generates nested schemas for you, but not arrays
Due to this features immediate use case, every value is optional by default  
</details>  
  
<details open>  
<summary><h2>melon.net.Unwatch</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net.lua#L72">![link](./images/link.png)</a>   
<code>melon.net.Unwatch(msg: [string](https://wiki.facepunch.com/gmod/string), name: [string](https://wiki.facepunch.com/gmod/string))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | msg | [string](https://wiki.facepunch.com/gmod/string) | Message name added with [util.AddNetworkString] |   
| 2 | name | [string](https://wiki.facepunch.com/gmod/string) | Identifier of the watcher to be removed |   

</details>  

Unwatches a network message added with <a href="https://github.com/melonstuff/melonlib/wiki/melon.net#melonnetwatch">melon.net.Watch</a>  
  
```lua  
melon.net.Unwatch("ping_net_name", "Other Identifier")  
```  
</details>  
  
<details open>  
<summary><h2>melon.net.Watch</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net.lua#L47">![link](./images/link.png)</a>   
<code>melon.net.Watch(msg: [string](https://wiki.facepunch.com/gmod/string), name: [string](https://wiki.facepunch.com/gmod/string), callback: [fn](https://wiki.facepunch.com/gmod/function))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | msg | [string](https://wiki.facepunch.com/gmod/string) | Message name added with [util.AddNetworkString] to watch |   
| 2 | name | [string](https://wiki.facepunch.com/gmod/string) | Identifier for the watcher |   
| 3 | callback | [fn](https://wiki.facepunch.com/gmod/function) | Function callback for whenever the listener recieves an input |   

</details>  
Watches a network message, replacement for invalidlink(net.Receive) that takes multiple callbacks
Only use if you desperately need  
  
```lua  
util.AddNetworkString("ping_net_name")
melon.net.Watch("ping_net_name", "Identifier", function(len, ply)
    net.Start("ping_net_name")
    net.WriteString("Pong :)")
    net.Send(ply)
end )
melon.net.Watch("ping_net_name", "Other Identifier", function(len, ply)
    print("Ponged from Identifier :)")
end )  
```  
</details>  
  
# Classes  
<details open>  
<summary><h2>melon.net.SchemaObj</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L198">![link](./images/link.png)</a>   

Net Schema Object  
#### Accessors  
All of these values have `Set*`/`Get*` methods for them. They can also be indexed by their name, `object.*`  
| Name | Type | Comment |   
| --- | --- | --- |   
| Identifier | [string](https://wiki.facepunch.com/gmod/string) | String identifier for this message |   
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L255">![link](./images/link.png)</a> ![internal](./images/internal.png) <details open>  
<summary><h2>melon.net.SchemaObj:Init</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L255">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.net.SchemaObj:Init()</code>  

Internal initialization for a Schema Object  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L243">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.net.SchemaObj:RecvOn</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L243">![link](./images/link.png)</a>   
<code>melon.net.SchemaObj:RecvOn(on: [melon.net.RECV_ON_](melon.net.RECV_ON_)) -> [self](melon.net.SchemaObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | on | [melon.net.RECV_ON_](melon.net.RECV_ON_) | Where to allow recieving from |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | self | [self](melon.net.SchemaObj) | The SchemaObj |   

</details>  
This is set to recv on CLIENT by default, you need to switch this in order to be
able to recieve on server.
This is here to prevent abuse where the client can send large schemas over the network
and the server has to sit there and take it, just to reject it later  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L332">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.net.SchemaObj:Array</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L332">![link](./images/link.png)</a>   
<code>melon.net.SchemaObj:Array(name: [string](https://wiki.facepunch.com/gmod/string), type: [melon.net.TYPE_](melon.net.TYPE_), optional?: [bool](https://wiki.facepunch.com/gmod/boolean)) -> [self](melon.net.SchemaObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | name | [string](https://wiki.facepunch.com/gmod/string) | Keyname of the array |   
| 2 | type | [melon.net.TYPE_](melon.net.TYPE_) | Type enum of the data being sent |   
| 3 | optional? | [bool](https://wiki.facepunch.com/gmod/boolean) | Is this array optional |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | self | [self](melon.net.SchemaObj) | The SchemaObj |   

</details>  
Adds an array to the schema, which sends a sequental table of allowed types
Tables are always scrubbed for server safety  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L227">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.net.SchemaObj:Recv</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L227">![link](./images/link.png)</a>   
<code>melon.net.SchemaObj:Recv(data: [table](https://wiki.facepunch.com/gmod/table), sender: [Player](https://wiki.facepunch.com/gmod/PLAYER), obj: [melon.net.SchemaObj](melon.net.SchemaObj))</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | data | [table](https://wiki.facepunch.com/gmod/table) | The data recieved |   
| 2 | sender | [Player](https://wiki.facepunch.com/gmod/PLAYER) | If on the server then this is the player that sent the message |   
| 3 | obj | [melon.net.SchemaObj](melon.net.SchemaObj) | The SchemaObj |   

</details>  
Function to call when recieving data
You should treat this like a method even though it isnt really one, as seen in the example  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L453">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.net.SchemaObj:Send</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L453">![link](./images/link.png)</a>   
<code>melon.net.SchemaObj:Send(tbl: [table](https://wiki.facepunch.com/gmod/table), to: [table](https://wiki.facepunch.com/gmod/table)<[Player](https://wiki.facepunch.com/gmod/PLAYER)>) -> [bool](https://wiki.facepunch.com/gmod/boolean)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | tbl | [table](https://wiki.facepunch.com/gmod/table) | Table to write |   
| 2 | to | [table](https://wiki.facepunch.com/gmod/table)<[Player](https://wiki.facepunch.com/gmod/PLAYER)> | A table of players or a player, accepts what net.Send does, doesn't matter on the client since it uses net.SendToServer. |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | success | [bool](https://wiki.facepunch.com/gmod/boolean) | Was the write successful |   

</details>  
Starts the `melon` net message and sends the schema
Writes the actual net.Write* calls to the netbuffer  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L563">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.net.SchemaObj:Read</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L563">![link](./images/link.png)</a>   
<code>melon.net.SchemaObj:Read() -> [table](https://wiki.facepunch.com/gmod/table)</code>  
<details><summary>Argument and Return information</summary>
  
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | tbl | [table](https://wiki.facepunch.com/gmod/table) | The read schema table |   

</details>  

Reads the schema table from the net message  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L503">![link](./images/link.png)</a> ![internal](./images/internal.png) <details open>  
<summary><h2>melon.net.SchemaObj:WriteValue</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L503">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.net.SchemaObj:WriteValue()</code>  
  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L354">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.net.SchemaObj:Validate</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L354">![link](./images/link.png)</a>   
<code>melon.net.SchemaObj:Validate(args: [table](https://wiki.facepunch.com/gmod/table)) -> [bool](https://wiki.facepunch.com/gmod/boolean)?, [number](https://wiki.facepunch.com/gmod/number), [any](https://wiki.facepunch.com/gmod/any)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | args | [table](https://wiki.facepunch.com/gmod/table) | Table to validate if it meets the schema or not |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | does | [bool](https://wiki.facepunch.com/gmod/boolean) | Does this table match the schema |   
| 2 | key | [number](https://wiki.facepunch.com/gmod/number) | If not valid, key of the bad value |   
| 3 | value | [any](https://wiki.facepunch.com/gmod/any) | If not valid, the invalid schema name |   

</details>  

Is the argument table provided valid to this schema  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L293">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.net.SchemaObj:Value</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L293">![link](./images/link.png)</a>   
<code>melon.net.SchemaObj:Value(name: [string](https://wiki.facepunch.com/gmod/string), type: [melon.net.TYPE_](melon.net.TYPE_), optional?: [bool](https://wiki.facepunch.com/gmod/boolean)) -> [self](melon.net.SchemaObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | name | [string](https://wiki.facepunch.com/gmod/string) | Keyname of the value |   
| 2 | type | [melon.net.TYPE_](melon.net.TYPE_) | Type of the value |   
| 3 | optional? | [bool](https://wiki.facepunch.com/gmod/boolean) | Is this value optional |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | self | [self](melon.net.SchemaObj) | The SchemaObj |   

</details>  

Adds a value row to the schema  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L582">![link](./images/link.png)</a> ![internal](./images/internal.png) <details open>  
<summary><h2>melon.net.SchemaObj:ReadValue</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L582">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.net.SchemaObj:ReadValue()</code>  
  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L277">![link](./images/link.png)</a> ![internal](./images/internal.png) <details open>  
<summary><h2>melon.net.SchemaObj:Add</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L277">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.net.SchemaObj:Add()</code>  
  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L372">![link](./images/link.png)</a> ![internal](./images/internal.png) <details open>  
<summary><h2>melon.net.SchemaObj:ValidateValue</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L372">![link](./images/link.png)</a> ![internal](./images/internal.png)   
<code>melon.net.SchemaObj:ValidateValue()</code>  
  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L310">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.net.SchemaObj:Schema</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L310">![link](./images/link.png)</a>   
<code>melon.net.SchemaObj:Schema(name: [string](https://wiki.facepunch.com/gmod/string), identifier: [string](https://wiki.facepunch.com/gmod/string), optional?: [bool](https://wiki.facepunch.com/gmod/boolean)) -> [self](melon.net.SchemaObj)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | name | [string](https://wiki.facepunch.com/gmod/string) | Keyname of the schema |   
| 2 | identifier | [string](https://wiki.facepunch.com/gmod/string) | Identifier for the schema thats registered in melon.net.schemas |   
| 3 | optional? | [bool](https://wiki.facepunch.com/gmod/boolean) | Is this schema optional |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | self | [self](melon.net.SchemaObj) | The SchemaObj |   

</details>  

Adds a schema row to the schema, used to send nested schemas  
</details>  
</details>  
  
# Enumerations  
<details>  
<summary><h2>melon.net.NOTIFY_</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_notify.lua#L21">![link](./images/link.png)</a>   

Describes the type of notification for <a href="https://github.com/melonstuff/melonlib/wiki/melon.net#melonnetnotify">melon.net.Notify</a>  
| Name | Description |   
| --- | --- |   
| NOTIFY_OTHER | Custom notification |   
| NOTIFY_SUCCESS | Successful response |   
| NOTIFY_WARNING | Warning response |   
| NOTIFY_FAILURE | Failure response |   
| NOTIFY_INSUFFICIENT_PERMISSIONS | Insufficient permissions, duh |   
</details>  
  
<details>  
<summary><h2>melon.net.RECV_ON_</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L149">![link](./images/link.png)</a>   
  
| Name | Description |   
| --- | --- |   
| RECV_ON_CLIENT | Recieve on the client |   
| RECV_ON_SERVER | Recieve on the server |   
| RECV_ON_SHARED | Recieve from both |   
</details>  
  
<details>  
<summary><h2>melon.net.TYPE_</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![shared](./images/shared.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sh_net_schema.lua#L169">![link](./images/link.png)</a>   
  
| Name | Description |   
| --- | --- |   
| TYPE_STRING | String |   
| TYPE_INTEGER | I32 |   
| TYPE_FLOAT | Double |   
| TYPE_ENUM | U8 |   
| TYPE_BOOL | Boolean |   
| TYPE_ANGLE | Angle |   
| TYPE_VECTOR | Vector |   
| TYPE_ENTITY | Entity |   
| TYPE_PLAYER | Player (sent via UserID) |   
| TYPE_SCHEMA | Another NetSchema |   
| TYPE_ARRAY | An array of primitives |   
</details>  
  
