#Activity Indicator
```swift
var activityIndicator = UIActivityIndicatorView()

...

func initializeActivityIndicator() {
    activityIndicator.activityIndicatorViewStyle = UIActivityIndicatorViewStyle.WhiteLarge
    activityIndicator.color = UIColor.darkGrayColor()
    activityIndicator.center = self.view.center
    // activityIndicator.center = CGPointMake(view.center.x, recentSearchesTableView.center.y)
    activityIndicator.hidesWhenStopped = true
    view.addSubview(activityIndicator)
}
```

#Alert
```swift
self.alert("Oops, we need to go back!") {
    self.navigationController?.popViewControllerAnimated(true)
    return
}

...

private func alert(message: String, completion: () -> Void = {}) {
    let alertController = UIAlertController(title: "Error", message: message, preferredStyle: UIAlertControllerStyle.Alert)

    let okAction = UIAlertAction(title: "OK", style: UIAlertActionStyle.Default) { (result : UIAlertAction) -> Void in
        completion()
    }

    alertController.addAction(okAction)
    self.presentViewController(alertController, animated: true, completion: nil)
}
```

#Safe Array Subscript Operator
```swift
extension Array {
    subscript (safe index: Int) -> Element? {
        return indices ~= index ? self[index] : nil
    }
}
```

#Array remove first by value
```swift
extension Array where Element: Equatable {
    mutating func remove(_ object: Element) {
        if let index = index(of: object) {
            remove(at: index)
        }
    }
}
```

#Make entire view resign when tapped
```swift
override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?) {
    self.endEditing(true)
}
```

#Add insets to borderless UITextField
```swift
var padding: UIEdgeInsets?

override func textRect(forBounds bounds: CGRect) -> CGRect {
    if let padding = self.padding {
        return UIEdgeInsetsInsetRect(bounds, padding)
    } else {
        return super.textRect(forBounds: bounds)
    }
}

override func placeholderRect(forBounds bounds: CGRect) -> CGRect {
    if let padding = self.padding {
        return UIEdgeInsetsInsetRect(bounds, padding)
    } else {
        return super.placeholderRect(forBounds: bounds)
    }
}

override func editingRect(forBounds bounds: CGRect) -> CGRect {
    if let padding = self.padding {
        return UIEdgeInsetsInsetRect(bounds, padding)
    } else {
        return super.editingRect(forBounds: bounds)
    }
}
```

#UITest examples
###Async assertions using NSPredicate
```swift
let firstCell = app.cells.elementBoundByIndex(0)

let predicateExists = NSPredicate(format: "exists == 1")
expectationForPredicate(predicateExists, evaluatedWithObject: firstCell, handler: nil)
waitForExpectationsWithTimeout(5, handler: nil)

let cells = app.cells
let predicateGreaterThanZero = NSPredicate(format: "count > 0")
expectationForPredicate(predicateGreaterThanZero, evaluatedWithObject: cells, handler: nil)
waitForExpectationsWithTimeout(5, handler: nil)
```