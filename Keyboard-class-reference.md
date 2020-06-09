## Methods

`bool GetKey(Key key)` - Gets whether the given key is pressed

***

`bool GetKeyDown(Key key)` - Gets whether the given key was just pressed this frame

***

`bool GetKeyUp(Key key)` - Gets whether the given key was just released this frame

## Properties

`KeyboardState CurrentState { get; }` - Gets a snapshot of the current keyboard state

***

`Event<KeyPressedHandler> OnKeyPressed` - Event triggered when a key is pressed

***

`Event<KeyReleasedHandler> OnKeyReleased` - Event triggered when a key is released