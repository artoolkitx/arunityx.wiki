## When building inside XCode 
 *Error:* 
```
Undefined symbols for architecture arm64:   "_vImageRotate90_ARGB8888"
```
Which means you need to add the Accelerate.framework to your build.