Dataset is a [CAShapeLayer] (https://developer.apple.com/library/mac/documentation/GraphicsImaging/Reference/CAShapeLayer_class/index.html) subclass and thus you can change it's strokeColor and fillColor properties among others.

### Properties

```swift
var xAxis: Axis
var yAxis: Axis
```
> 

***

```swift
var label: String
```
> The string that is displayed on the labelLayer. Changing this will automatically update the legend.

***

```swift
var data: [CGFloat]
```
> The data for the dataset. Changing this will automatically refresh the graph.
***

```swift
var defaultPoint: CAShapeLayer
```
> The template for all points on the line. You can change any [CAShapeLayer](https://developer.apple.com/library/mac/documentation/GraphicsImaging/Reference/CAShapeLayer_class/index.html) properties (e.g. strokeColor, lineWidth). Changing any properties will automatically refresh all points.

***

```swift
var color: CGColor
```
> This is a convenience property which, when set, will (a) set the strokeColor to given color and (b) set the fillColor to a very transparent version of the given color, and (c) update the defaultPoint fillColor and (d) update the legendMarker fillColor

***

```swift
var legendElement: CALayer
var legendMarker: CAShapeLayer
var legendLabel: CATextLayer
```
> The legendElement is a container for the legendMarker and legendLabel, which is displayed in the top-right of graph when legendEnabled is true. legendLabel is automatically updated when the Dataset.label property is changed. legendMarker is automatically updated when the Dataset.color property is changed.

***
