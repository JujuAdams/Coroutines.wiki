`__CoroutinesConfig()` is a script that contains a handful of macros that can be used to customize the global behaviour of the Coroutines library. You should edit these macros if you'd like to change default behaviour of the library.

&nbsp;

## `COROUTINES_CHECK_SYNTAX`

**Expected values:** Boolean, `true` or `false`

Whether to perform runtime syntax checking on coroutines. This carries a performance penalty when starting coroutines, but not when executing them. Syntax checking is, furthermore, something of an experimental feature. It may throw false negatives so if you're finding that the syntax checker isn't being helpful:

1. [Make a bug report!](https://github.com/JujuAdams/Coroutines/issues) The problem is likely fixable!
2. Set this macro to `false`

Additionally, runtime syntax checking carries a small performance penalty when creating a coroutine. If you feel like you need a little more speed, and once you've tested your game fully, you may want to set this macro to `false` to reclaim a little CPU time.

&nbsp;

## `COROUTINES_DELAY_REALTIME`

**Expected values:** Boolean, `true` or `false`

Set this macro to `true` to measure `DELAY` command durations in milliseconds. If you need per-frame accuracy then set this this macro to `false`.

&nbsp;

## `COROUTINES_DEFAULT_CANCEL_WHEN_ORPHANED`

**Expected values:** Boolean, `true` or `false`

Controls the default cancellation behaviour for coroutines when their creator is destroyed or garbage collected. Whether or not a specific coroutines is cancelled when orphaned can also be controlled using the `.CancelWhenOrphaned()` method.

**N.B.** A deactivated instance counts as a non-existent instance.

&nbsp;

## `COROUTINES_DEFAULT_CREATOR_WEAK_REFERENCE`

**Expected values:** Boolean, `true` or `false`

This macro is related to the one above. If you're creating a coroutine in the scope of a struct, the coroutine needs to keep a reference to that struct so that the `.GetCreator()` method can return a value. This causes a problem if you're expecting (or intending for) that struct to be garbage collected at some point because the coroutine will keep the struct alive if the coroutine holds a strong reference. Setting this macro to `true` will default every struct reference to a weak reference to avoid this problem. The type of reference that an individual coroutine holds can be further adjusted using the `.WeakReference()` method.