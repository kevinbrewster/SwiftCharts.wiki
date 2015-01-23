## Properties

```swift
var axisLine: CAShapeLayer
```
> The vertical or horizontal line representing the axis. You can change any [CAShapeLayer](https://developer.apple.com/library/mac/documentation/GraphicsImaging/Reference/CAShapeLayer_class/index.html) properties (e.g. strokeColor, lineWidth)

***

```swift
var range: (min: CGFloat, max: CGFloat, interval: CGFloat?)
```
> A tuple representing the minimum and maximum values of the axis, as well as the interval at which ticks are displayed. X-axis always has 1.0 as the interval. Changing this property will automatically update the ticks for the axis.

***

## Methods

```swift
func showGrid(length: CGFloat)
```
> Called by LineChart when grids are enabled

***