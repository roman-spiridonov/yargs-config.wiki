ConfigYargs extends Config object [nested-config](https://github.com/roman-spiridonov/nested-config) package.
See Config object documentation in nested-config's API docs [here](https://github.com/roman-spiridonov/nested-config/wiki).

<a name="ConfigYargs"></a>

## ConfigYargs
**Kind**: global class  

* [ConfigYargs](#ConfigYargs)
    * [new ConfigYargs(config, defaults)](#new_ConfigYargs_new)
    * _instance_
        * [.getMetaYargsObj(propStr)](#ConfigYargs+getMetaYargsObj) ⇒ <code>object</code>
        * [.runFromCmd(propStr, cb)](#ConfigYargs+runFromCmd)
    * _inner_
        * [~RunFromCmdCallback](#ConfigYargs..RunFromCmdCallback) : <code>function</code>

<a name="new_ConfigYargs_new"></a>

### new ConfigYargs(config, defaults)
Provides helper functions and meta descriptions for embedded configs.


| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | current configuration (leave empty {} if you want all current values to equal defaults) |
| defaults | <code>object</code> | default configuration |

<a name="ConfigYargs+getMetaYargsObj"></a>

### configYargs.getMetaYargsObj(propStr) ⇒ <code>object</code>
Get the meta object in a format suitable for usage() function of yargs library.

**Kind**: instance method of [<code>ConfigYargs</code>](#ConfigYargs)  

| Param | Type | Description |
| --- | --- | --- |
| propStr | <code>Array.&lt;string&gt;</code> | property object reference. |

<a name="ConfigYargs+runFromCmd"></a>

### configYargs.runFromCmd(propStr, cb)
Starts command-line application with yargs, supporting piped inputs.

**Kind**: instance method of [<code>ConfigYargs</code>](#ConfigYargs)  

| Param | Type | Description |
| --- | --- | --- |
| propStr | <code>string</code> | where to look for settings (e.g. inside 'formula' property); leave empty to use whole config |
| cb | [<code>RunFromCmdCallback</code>](#ConfigYargs..RunFromCmdCallback) | calls when done |

<a name="ConfigYargs..RunFromCmdCallback"></a>

### ConfigYargs~RunFromCmdCallback : <code>function</code>
**Kind**: inner typedef of [<code>ConfigYargs</code>](#ConfigYargs)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| err | <code>Error</code> \| <code>null</code> | returns error as a first argument in case it occurred, null if everything was ok |
| data | <code>string</code> | input data for a script |
| argv | <code>object</code> | yargs object (add app-specific instructions) |

