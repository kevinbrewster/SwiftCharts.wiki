### Properties

```swift
var datasets: [Dataset]
```
> Edit this array to add/remove datasets. Graph will automatically refresh when datasets property is changed.

***

```swift
var title: CATextLayer
```
> Edit as you would any [CATextLayer](https://developer.apple.com/library/ios/documentation/GraphicsImaging/Reference/CATextLayer_class/index.html). For example, you can change the string, font, fontSize, foregroundColor properties.

***

```swift
var legendEnabled: Bool
```
> Toggle to show the legend in the top right. Legend elements are automatically updated when label/color properties of Dataset are changed

***

```swift
var animationDurations: CFTimeInterval
var animationTimingFunction: CAMediaTimingFunction
```
> Change these properties to customize the animations when Datasets or their data are modified.

***

### Methods

```swift
func closestPointTo(refPoint: CGPoint) -> Point?
```
> Useful for responding to user interaction (e.g. implementing a tooltip). Note that both the refPoint and Point.position are in the LineChart's coordinate system (i.e. graph origin is 0,0). You will want to convert from view's to LineChart's coordinate system using lineChart.convertPoint(locationInWindow, toLayer: lineChart.datasets.first) and from LineChart's to view's using lineChart.convertPoint(point.position, fromLayer: lineChart.datasets.first)

***