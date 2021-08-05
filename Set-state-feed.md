# Set-state feed

The set-state feed is used to set the state of the heat-pump controlled by the WiFIR
This is done by sending a state string which is a string of `key=value` pairs. As many options as desired can be concatenated together using `:` as a separator.

Example:
```
P=On:T=22.56C:M=Heat
```


## Keys

| key | Description | Value type |
|-----|-------------|------------|
| `P` | Power state.  | Bool string |
| `T` | Temperature. | float |
| `M` | The mode the heat-pump should be in | Opmode string |
| `H` | Horizontal swing | Swing strings |
| `V` | Vertical swing | Swing strings |
| `S` | Fan speed | Fan speed string |
| `B` | Beeps on/off | Bool string |

### Bool strings
`On` `Yes` `True` or `1` will all evaluate to a boolean true  
`Off` `No` `False` or `0` will all evaluate to a boolean false

### Opmode strings
These are generic modes, and may or may not be supported depending on the heat-pump model used. 

`Auto` and `Automatic` evaluate to an automatic mode  
`Off` and `Stop` evaluate to an off mode  
`Cool` and `COOLING` evaluate to a cooling mode  
`Heat` and `HEATING` evaluate to a heating mode  
`Dry`, `DRYING` and `DEHUMIDIFY` evaluate to a drying mode  
`Fan`, `FANONLY` and `fan_only` evaluate to a fan only mode  

### Swing strings
These are generic modes, and may or may not be supported depending on the heat-pump model used. 

`Auto`, `Automatic`, `On` and `Swing` evaluate to an automatic mode (Value of 0)  
`Off` and `Stop` evaluate to an off mode (Value of -1)  
`Mid`, `Middle`, `Med`, `Medium`, `Centre` evaluate to a centered swing (Value of 3)  

#### Horizontal specific strings
`LeftMax`, `Left Max`, `MaxLeft`, `Max Left` evaluates to the left-most horizontal swing (Value of 1)  
`Left` evaluates to a left horizontal swing (Value of 2)  
`Right` evaluates to a right horizontal swing (Value of 4)  
`RightMax`,`MaxRight`, `Max Right` evaluates to a right-most horizontal swing (Value of 5)   
`Wide` evaluates to a wide horizontal swing (value of 6)  

#### Vertical specific strings
`Min`, `Minimum`, `Lowest`, `Bottom`, `Down` evaluates to the lowest vertical swing (Value of 5)  
`Low` evaluates to a low vertical swing (Value of 4)  
`High`, `Hi` evaluates to a high vertical swing (Value of 2)
`Highest`, `Max`, `Maximum`, `Top`, `Up` evaluates to the highest vertical swing (value of 1)

### Fan Speed strings
`Auto` and `Automatic` evaluate to an automatic mode  
`Min`, `Minimum`, `Lowest` evaluates to the lowest fan speed
`Low`, `Lo` evaluates to the second lowest fan speed
`Mid`, `Med`, `Medium` evaluates to the medium fan speed
`Hi`, `High` evaluates to the second highest fan speed
`Max`, `Maximum`, `Highest` evaluates to the highest fan speed