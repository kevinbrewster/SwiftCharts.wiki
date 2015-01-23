### Properties

```swift
var value: CGFloat
```
> The value that the tick represents

***

```swift
var labelLayer: CATextLayer
```
> The sublayer that displays the formatted value that the tick represents. Edit as you would any [CATextLayer](https://developer.apple.com/library/ios/documentation/GraphicsImaging/Reference/CATextLayer_class/index.html). For example, you can change the string, font, fontSize, foregroundColor properties.

***

```swift
var label: String
```
> The string that is displayed on the labelLayer. Changing this will automatically update the labelLayer.

***