This struct is a wrapper around an `ActivityWidget`.

It:
- Creates an `ActivityIdentifier` with the associated metadata.
- Creates an `ActivityWidget`
- Handles the creation and usage of dynamic properties

### Dynamic properties
Dynamic properties are a wrapper around a type and can execute a function when the contained value changes.  
They are used to update UI elements from another thread, this way the main UI thread is not blocked.