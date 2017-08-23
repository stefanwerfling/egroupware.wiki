## Call Hook
Call a Hook in your Code. 

"Hooks" provide a method **"process"** and call all hooks by location. Over the first parameter set a string with name of a hook. Retrun value is a array with key appname and value array data.
When set on the first parameter a array, then set as key "location" a hookname.

<pre>
Test
test
</pre>

`<?php`

`// ...`

`$hreturns = Api\Hooks::process('name_of_hook');`

`// or`

`$hreturns = Api\Hooks::process(array(`

`'location' => 'name_of_hook', `

`'key2' => 'more data'`

`));`



Use **"single"** method and call only one hook by app:

`$hreturn = Api\Hooks::single('name_of_hook', 'myapp');`


