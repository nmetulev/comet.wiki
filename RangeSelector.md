#RangeSelector

RangeSelector is a "double slider" control for range values.

##Syntax

``` xml
<c:RangeSelector x:Name="RangeSelector" 
                 ValueChanged="RangeSelector_ValueChanged" 
                 Minimum="0" 
                 Maximum="100"></c:RangeSelector>
```

## Example

![Imgur](http://i.imgur.com/ErimI0g.gif)

## Members

### Events

Event | Description
----- | -----------
ValueChanged | Event raised when lower or upper range values are changed. RangeChangedEventArgs contain what value changed as well as the old and new value

### Properties

Property (type) | Description
--------------- | -----------
Minimum (double) | The lower bounds of the RangeSelector - or what is the lowest a user can select
Maximum (double) | The upper bounds of the RangeSelector - or what is the highest a user can select
RangeMin (double) | Current lower bound selected
RangeMax (double) | Current upper bound selected
