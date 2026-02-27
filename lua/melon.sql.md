**melon.sql**
<hr>
   
<a href="https://wiki.facepunch.com/gmod/States">![server](./images/server.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sql/sv_connection.lua#L9">![link](./images/link.png)</a>   

Contains everything needed to interact with multiple SQL drivers  
<a href="https://github.com/melonstuff/melonlib/wiki/melon">melon</a>  
# Members  
<details>  
<summary><h2>melon.sql.Adapters</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![server](./images/server.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sql/sv_adapters.lua#L11">![link](./images/link.png)</a>   

A table of all created sql adapters  
</details>  
  
# Functions  
<details open>  
<summary><h2>melon.sql.NewConnection</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![server](./images/server.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sql/sv_connection.lua#L18">![link](./images/link.png)</a>   
<code>melon.sql.NewConnection() -> [melon.sql.Connection](melon.sql.Connection)</code>  
<details><summary>Argument and Return information</summary>
  
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | conn | [melon.sql.Connection](melon.sql.Connection) | The connection object |   

</details>  

Creates a new connection object  
</details>  
  
<details open>  
<summary><h2>melon.sql.QueryParse</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![server](./images/server.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sql/sv_parsers.lua#L15">![link](./images/link.png)</a>   
<code>melon.sql.QueryParse(query: [string](https://wiki.facepunch.com/gmod/string), escape: [func](https://wiki.facepunch.com/gmod/function), values: [table](https://wiki.facepunch.com/gmod/table)) -> [string](https://wiki.facepunch.com/gmod/string)</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | query | [string](https://wiki.facepunch.com/gmod/string) | The query to parse and convert |   
| 2 | escape | [func](https://wiki.facepunch.com/gmod/function) | The escape function |   
| 3 | values | [table](https://wiki.facepunch.com/gmod/table) | The values to be injected into the query |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | query | [string](https://wiki.facepunch.com/gmod/string) | The converted query |   

</details>  

Takes an input query with the placeholder `??` or `?<number>?`, eg. `SELECT * FROM ?4?`, and converts it into an escaped query  
</details>  
  
# Classes  
<details open>  
<summary><h2>melon.sql.Connection</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![server](./images/server.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sql/sv_connection.lua#L36">![link](./images/link.png)</a>   

The central SQL connection that handles I/O  
#### Accessors  
All of these values have `Set*`/`Get*` methods for them. They can also be indexed by their name, `object.*`  
| Name | Type | Comment |   
| --- | --- | --- |   
| SupportedAdapters | [table](https://wiki.facepunch.com/gmod/table) | A table of adapters each query is required to support |   
| Adapter | [string](https://wiki.facepunch.com/gmod/string) | The connections adapter, what kind of sql variant its using |   
| Host | [string](https://wiki.facepunch.com/gmod/string) | The remote host of this connection, if applicable |   
| Username | [string](https://wiki.facepunch.com/gmod/string) | The remote username of this connection, if applicable |   
| Password | [string](https://wiki.facepunch.com/gmod/string) | The password of this connection, if applicable |   
| Database | [string](https://wiki.facepunch.com/gmod/string) | The database of this connection, if applicable |   
| Port | [string](https://wiki.facepunch.com/gmod/string) | The port of this connection, if applicable |   
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![server](./images/server.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sql/sv_connection.lua#L124">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.sql.Connection:QueryNoResult</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![server](./images/server.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sql/sv_connection.lua#L124">![link](./images/link.png)</a>   
<code>melon.sql.Connection:QueryNoResult(adapters: [table](https://wiki.facepunch.com/gmod/table), ...values: [any](https://wiki.facepunch.com/gmod/any)) -> [bool](https://wiki.facepunch.com/gmod/boolean)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | adapters | [table](https://wiki.facepunch.com/gmod/table) | A table of adapter keys with query values |   
| 2 | ...values | [any](https://wiki.facepunch.com/gmod/any) | Varargs of values to be escaped in those queries |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | passed | [bool](https://wiki.facepunch.com/gmod/boolean) | Did the query get validated successfully |   

</details>  

Sends a query to the connection  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![server](./images/server.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sql/sv_connection.lua#L82">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.sql.Connection:Query</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![server](./images/server.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sql/sv_connection.lua#L82">![link](./images/link.png)</a>   
<code>melon.sql.Connection:Query(done: [func](https://wiki.facepunch.com/gmod/function), adapters: [table](https://wiki.facepunch.com/gmod/table), ...values: [any](https://wiki.facepunch.com/gmod/any)) -> [bool](https://wiki.facepunch.com/gmod/boolean)?</code>  
<details><summary>Argument and Return information</summary>
  
#### Arguments  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | done | [func](https://wiki.facepunch.com/gmod/function) | The function to call with the output values when finished |   
| 2 | adapters | [table](https://wiki.facepunch.com/gmod/table) | A table of adapter keys with query values |   
| 3 | ...values | [any](https://wiki.facepunch.com/gmod/any) | Varargs of values to be escaped in those queries |   
#### Returns  
| # | Name | Type | Description |   
| --- | --- | --- | --- |   
| 1 | passed | [bool](https://wiki.facepunch.com/gmod/boolean) | Did the query get validated successfully |   

</details>  

Sends a query to the connection and calls done with whatever the query returned  
</details>  
<hr>
  
<a href="https://wiki.facepunch.com/gmod/States">![server](./images/server.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sql/sv_connection.lua#L57">![link](./images/link.png)</a> <details open>  
<summary><h2>melon.sql.Connection:Connect</h2></summary>
   
<a href="https://wiki.facepunch.com/gmod/States">![server](./images/server.png)</a> <a href="https://github.com/melonstuff/melonlib/tree/main/lua/melon/core/data/sql/sv_connection.lua#L57">![link](./images/link.png)</a>   
<code>melon.sql.Connection:Connect()</code>  

Attempts to connect to the sql server, if applicable  
</details>  
</details>  
  
