As with any library, there are some nuances to bear in mind. Coroutines, due to their asynchronous nature, are liable to be tricky to debug. They can also be overused, solving problems through over-engineered solutions. Here's our best guidance on what to do and what to avoid when using coroutines.

&nbsp;

## Do

### Use `oCoroutineManager`

`oCoroutineManager` is a persistent object that you can find in the Coroutines folder when importing the library. Drag an instance of this object into the first room in your game and it'll take care of calling `CoroutineEventHook()` for you without you lifting a fingers. However, be careful when you're using instance deactivation! If `oCoroutineManager` is deactivated then coroutines will fail to execute properly.

&nbsp;

## Don't

### Have two coroutines setting the same variable at the same time

It's really easy to end up with two coroutines arguing over what the "correct" value for a variable is if both coroutines are liable to try to set a variable at the same time. This can end up in a deadlock situation where coroutines never finish execution because neither coroutine can bring a variable to where it needs to be to get the coroutine to complete.
