Point is a [CAShapeLayer] (https://developer.apple.com/library/mac/documentation/GraphicsImaging/Reference/CAShapeLayer_class/index.html) subclass and points are created by the [Dataset](https://github.com/kevinbrewster/SwiftCharts/wiki/Dataset/) object when it's 'data' property is set. The shape and color of a Point is determined by the [Dataset.defaultPoint](https://github.com/kevinbrewster/SwiftCharts/wiki/Dataset/), but can be individually changed after creation. 

### Properties

```swift
var value: CGFloat
```
> The value of the Dataset.data member that the point represents

***

```swift
weak var dataset: Dataset?
```
> The dataset that contains the data which the point represents

***

```swift
var highlighted: Bool
```
> Toggle to make the point grow bigger or smaller

***