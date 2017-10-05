## Introduction

For calling a function in a new (ahk) thread.
Basic  usage:

```autohotkey
fn := new threadFunc("functionNameOrObject")
ret := fn.call()
```

## Motivation

## Documentation

Make a new `threadFunc` object,

```autohotkey
fn := new threadFunc(fn [,boundParams:="",threadSettings:="",failRet:="",mute:=true])
```

* `fn`, a _function name_, `func`, `boundFunc` or any other callable object. This is the function to be called in a new thread.
* `boundParams`, an `array` of parameters to bind to the threadFunc. Bound parameters are passed _first_ to `fn` when called.
* `threadSettings`, an array of thread settings. See below.
* `failRet`, an optional value to be returned in case the new thread causes an exception and doesn't return normally. See below.
* `mute`, suppresses error messages if `true`. 

###  Thread settings

This parameter should be an associative array on the form

```autohotkey
threadSettings := {funcName1:[param1,...], funcName2:"param1"} ; The parameters can be a comma delimited string or an array.
```

where the function `funcName` will be called with the associated parameters in the new thread, to set thread settings. For example,

```autohotkey
threadSettings := {SendMode:"Event", SetKeyDelay:[50,120]} 
```

will cause the function in the new thread to use these settings. `funcName` can also be a `func` object.  The intended usage is in particular for `v2`, where all commands are functions. Hence, in `v1` you need to define the corresponding function yourself, eg,

```autohotkey
threadSettings := {"SetKeyDelay":[100,200]}

SetKeyDelay(x,y){	; Needed for v1, but not for v2.
	SetKeyDelay, x, y
}
```

### Exceptions

If the function in the new thread causes an exception to be thrown, you cannot catch it, eg,

```autohotkey
try
	mythreadFunc.call()	; Calling thread cannot catch exceptions. But it will not exit due to exceptions in the new thread.
```

will still cause the exception, if not handled in the new thread. However, the _calling thread_ will continue. You can set the parameter `failRet` to any value you want to be returned from the function call if there was an error. __Note:__ You can easily modify the class to `catch` exceptions in the method `newThread()`, if desired.

### Misc

* Recursive function calls are supported.
* You can use a `threadFunc` with `setTimer`. You could easily modify the class to retain the return value from the timer thread.