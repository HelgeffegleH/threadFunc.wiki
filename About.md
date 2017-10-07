## Introduction

For calling a function in a new (ahk) [thread](https://lexikos.github.io/v2/docs/misc/Threads.htm#Threads "Visist ahk documentation").
Basic  usage:

```autohotkey
fn := new threadFunc(functionNameOrObject)
ret := fn.call()
```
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

### Calling

You call the `threadFunc` as you call any other `func` object, that is,

```autohotkey
tf.call([param1, ....])
```

### Binding

You can bind parameters to the `threadFunc`,

```autohotkey
tf.bind([param1, ....])
```

In contrast to `func` and `boundFunc` objects, you can call bind any number of times, each time overwrites the old bound parameters.

###  Thread settings

This parameter should be an associative array on the form

```autohotkey
threadSettings := {funcName1:[param1,...], funcName2:"param1"}
```

where the function `funcName` will be called with the associated parameters in the new thread. For example,

```autohotkey
threadSettings := {SendMode:"Event", SetKeyDelay:[50,120]} 
```

will cause the function in the new thread to use these settings. `funcName` can also be a `func` object. The parameters can be a comma delimited string or an array. The intended usage is in particular for `v2`, where all commands are functions. Hence, in `v1` you need to define the corresponding function yourself, eg,

```autohotkey
threadSettings := {"SetKeyDelay":[100,200]}

SetKeyDelay(x,y){	; Needed for v1, but not for v2.
	SetKeyDelay, x, y
}
```

Thread settings can be changed at any time by calling,
```autohotkey
tf.setThreadSettings([threadSettings:=""])
```

### Exceptions

If the function in the new thread causes an exception to be thrown, you cannot catch it, eg,

```autohotkey
try				; Calling thread cannot catch exceptions.
	mythreadFunc.call() 	; But it will not exit due to exceptions in the new thread.
```

will still cause the exception, if not handled in the new thread. However, the _calling thread_ will continue. You can set the parameter `failRet` to any value you want to be returned from the function call if there was an error. __Note:__ You can easily modify the class to `catch` exceptions in the method `newThread()`, if desired.

### Misc

* Recursive function calls are supported.
* You can use a `threadFunc` with `setTimer`. You could easily modify the class to retain the return value from the timer thread. This is of course a bit wasteful.


## Motivating example

`threadFuncs` can be useful in the context of shared code, where your code asks for a _user function_ as input, and then call this function from your code. Now, your code's threads can use whichever settings fit for your code, and you do not need to consider which thread settings the user expects or sets in its function. Case study:

```autohotkey
yourFunction()
yourFunction(){
	dhw_setting:=A_DetectHiddenWindows	; Get user settings for later restoring
	DetectHiddenWindows("On")		; Set your settings
	; Do things where detectHiddenWindows needs to be on
	DetectHiddenWindows(dhw_setting)	; Restore user settings
	try					; Protect agains user exception.
		userFunc()			; User might set detectHiddenWindows off.
	DetectHiddenWindows("On")		; Need to set on again
	; Do things where detectHiddenWindows needs to be on
	DetectHiddenWindows(dhw_setting) 	; Restore user settings
}
```

The above case certainly isn't unmanagable, but what if you are calling the user function multiple times, then it gets tedious. When using a `threadFunc`, the code will look like this instead,

```autohotkey
userTf:= new threadFunc("userFunc")
myTf := new threadFunc("yourFunction",boundParams := [userTf], threadSettings := {detectHiddenWindows:"on"})
myTf.call()
yourFunction(userFunc){
	; This is called in a new thread where detecthiddenwindows is on
	; Do things where detectHiddenWindows needs to be on
	userFunc.call()	; User function is called with user default settings.
			; Thread setting changes in userFunc func does not affect this thread.
			; Exceptions in userFunc doesn't exit this thread.
	; Do things where detectHiddenWindows needs to be on
	; Doesn't need to restore user settings
}
```

You don't ask the user to input a `threadFunc`, you make the `threadFunc` yourself, the user doesn't need to know.

Calling functions via `threadFunc` object also lets you write more general functions, where you do not need to hard-code various thread settings.

### When to, and when not to use

Do use when thread settings matters or might be unknown, and when the time it takes to make a function call is negligible relative to the time it takes to perform the action of the function.

Do not use when thread settings doesn't matter, for example when doing arithmetics in a loop.

# Namespace

Only the class name `threadFunc` is super-global, all appropriate variables are declared as `local`.

# Free

The code in this repository is free for anyone to use in any _peaceful_ context.


