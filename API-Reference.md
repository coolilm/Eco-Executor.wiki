# eAPI function format
This is how the function will look

## Func Name

```lua
funcname(arg: argument_type) : return <return_type>
```

[**Info**]        
funcname, otherfuncname, other_funcname

[**Tip**]                                               
**Any additional info will be here,** not only one type. (Means it could be a warning, error, note, or others)

Desc here

# Instance Functions
Functions related to instance.

### Get Instances

```lua
getinstances() : {Instances} <table>
```

[**Info**]  
getinstances, get_instances

Returns a table containing all instances in the game.

### Get Nil Instances

```lua
getnilinstances() : {NilInstances} <table>
```

[**Info**]  
getnilinstances, get_nil_instances, getnils

Returns a table containing instances with the `Parent` property set to nil.

### Save Instance

```lua
saveinstance(ToSave: Instance) : InstanceBuffer <buffer>
```

[**Info**]  
saveinstance

Saves the `ToSave` by converting it into a buffer.

[**Note**]  
The **buffer** can be used on the `loadinstance`.

### Load Instance

```lua
loadinstance(InstanceBuffer: buffer) : LoadedInstance <Instance>
```

[**Info**]  
loadinstance

[**Warning**]  
**Eco Executor** exclusive.

Loads the instance by converting `InstanceBuffer` into the instance.

### Lock Instance

```lua
lockinstance(target: Instance) : () <void>
```

[**Info**]  
lockinstance

[**Warning**]  
**Eco Executor** exclusive.

Locks the `instance.Parent` property, preventing it from being changed.

### Get Locked Instances

```lua
getlockedinstances() : {LockedInstances} <table>
```

[**Info**]  
getlockedinstances

[**Warning**]  
**Eco Executor** exclusive.

Returns a table containing locked instances.

### Restrict Instance

```lua
restrictinstance(target: Instance) : () <void>
```

[**Info**]  
restrictinstance, rinstance

[**Warning**]  
**Eco Executor** exclusive.

Prevents the instance from getting child or descendant added.

### Free Instance

```lua
freeinstance(target: Instance) : () <void>
```

[**Info**]  
freeinstance

[**Warning**]  
**Eco Executor** exclusive.

Un-restrict the restricted instance.

### Get Restricted Instances

```lua
getrestrictedinstances() : {RestrictedInstances} <table>
```

[**Info**]  
getrestrictedinstances, getrestricts, getrestricted

[**Warning**]  
**Eco Executor** exclusive.

Returns the table containing restricted instances.

### Parent Instance

```lua
parentinstance(TargetInstance: Instance, NewParent: Instance) : ParentedInstance <Instance>
```

[**Info**]  
parentinstance

[**Warning**]  
**Eco Executor** exclusive.

Sets the `TargetInstance.Parent` to a `NewParent`.

### Get Properties

```lua
getproperties(Obj: Instance) : {string} <table>
```

[**Info**]  
getproperties

Returns the table containing the properties of the `Obj`.

### Get Hui

```lua
gethui() : CoreGui <Instance>
```

[**Info**]  
gethui, get_hidden_ui, gethiddenui, get_hui

Returns a **CoreGui**.

### Is Scriptable

```lua
isscriptable(obj: Instance, prop: string) : (scriptable) <boolean>
```

[**Info**]  
isscriptable, is_scriptable

Checks the property of the `obj` and then returns a boolean whether it's scriptable or not.

### Is Network Owner

```lua
isnetworkowner(part: BasePart) : (UserNetworkOwner) <boolean>
```

[**Info**]  
isnetworkowner, is_network_owner

Checks the `part` and then returns a boolean whether its networkship is set to the local player (user) or not.

### Protect Gui

```lua
protect_gui(...: any) : () <void>
```

[**Info**]  
protect_gui

[**Warning**]  
Detectable (noticeable changes).

Protects the gui by randomizing the name and its descendants.