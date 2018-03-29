All action creators should accept a single object which contains the configuration of the action.

# createAction Option Schema
```javascript
{
  // The action function is what is called to perform the main operation.
  // This is typically set by one of the preset wrappers (see: createApiAction)
  actionFunction: (actionPayload) => { ... }, // REQUIRED

  // Data to send to the calling function.
  // By default, createAction will send the action an object containing all properties set in options,
  //   except for the properties detailed here
  // If the payload is an array, the array entries will be spread as separate arguments to the function.
  // If the payload is a function, the function will be called with this option object as an argument,
  //   and the payload will become the returned value.
  // All other types are sent as the first argument of the actionFunction.
  actionPayload: [arg1, arg2, arg3],
  actionPayload: (options) => { ... },
  actionPayload: { foo: 'bar' },

  // Redux action type, which is included in the object sent with Redux dispatch calls.
  // While Required, this is typically left to be set by the action definition.
  actionType: 'some_string_constant', // REQUIRED
  

  // Functions which are called immediately after the actionFunction finishes.
  // As their name suggests, only one is called depending on the outcome of the action.
  // These functions have some special properties to let them manipulate the resulting data.
  // The return value of these functions will directly set the payload property of the post-action dispatch call.
  // If the function returns undefined, the respective onUnhandled function is called to set the payload.
  // If the VALUE of these callbacks are a STRING, the callback will become an alert which uses the value as a body.
  onError: (response) => { ... },
  onSuccess: (response) => { ... },
  
  // Functions which describe default actions to take when the action is completed.
  // These are only called under 2 conditions: 
  //   1: the respective onError/Success function is undefined.
  //   2: the respective onError/Success function returns undefined.
  // onUnhandledResult is a simple shorthand which sets both error and success functions.
  // If all event callbacks are left with undefined results, the payload becomes the direct response of the action.
  onUnhandledError: (response) => { ... },
  onUnhandledSuccess: (response) => { ... },
  onUnhandledResult: (response) => { ... },

  // Any additional properties to be sent to either the pre-action dispatch or post-action dispatch.
  // While additional properties can be defined here, the basic properties (payload, status, type) cannot be modified.
  preDispatch: { foo: 'bar' },
  postDispatch: { foo: 'bar' },

  /******  Unless overridden by setting actionPayload, all other properties will be sent to the actionFunction  ******/
}
```