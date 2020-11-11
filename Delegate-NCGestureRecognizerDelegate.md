NCGestureRecognizerDelegate delegate is used for overriding response to the handled gestures.

```Objective-C
@protocol NCGestureRecognizerDelegate <NSObject>
@optional

- (BOOL)locationView:(NCLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        shouldRecognizeSingleTapGesture:(CGPoint)location;

- (BOOL)locationView:(NCLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        shouldRecognizeDoubleTapGesture:(CGPoint)location;

- (BOOL)locationView:(NCLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        shouldRecognizeLongPressGesture:(CGPoint)location;

- (BOOL)locationView:(NCLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        shouldRecognizePanGesture:(CGPoint)displacement;

- (BOOL)locationView:(NCLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        shouldRecognizePinchGesture:(CGPoint)location;

- (CGPoint)pinchFocus:(NCLocationView *)view recognizer:(UIGestureRecognizer *)recognizer;

- (void)locationView:(NCLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        didRecognizeSingleTapGesture:(CGPoint)location;

- (void)locationView:(NCLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        didRecognizeDoubleTapGesture:(CGPoint)location;

- (void)locationView:(NCLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        didRecognizeLongPressGesture:(CGPoint)location;

- (void)locationView:(NCLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        didRecognizePanGesture:(CGPoint)displacement;

- (void)locationView:(NCLocationView *)view
        recognizer:(UIGestureRecognizer *)recognizer
        didRecognizePinchGesture:(CGPoint)location;

@end
```
