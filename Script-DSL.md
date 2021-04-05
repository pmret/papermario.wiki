Paper Mario uses a custom scripting language to implement most of its high-level game logic. These scripts are compiled into bytecode that is read by an interpreter at runtime.

# The `SCRIPT` macro

Our `SCRIPT` procedural macro takes in a readable DSL and emits script bytecode.

```c
#include "common.h"
#include "script_api/common.h"

Script my_script = SCRIPT({
    // ...
});
```

## Expressions

Supported expression formats:

* `360` (integer)
* `0xDEADBEEF` (hex integer)
* `"hello"` (C string)
* `0.5` (float - note lack of `f` suffix unlike C)

You cannot use complex expressions involving variables or function calls.

For constant (compile-time) expressions, anything enclosed in double-parentheses will be considered a single token by the parser and be evaluated as arbitrary C rather than script code. For example:

```c
// This is a syntax error (at the moment):
SetPlayerPos(0, 100 * 2, 0);

// This is valid, because ((100 * 2)) is computed as 200 at compile-time:
SetPlayerPos(0, ((100 * 2)), 0);
```

```c
// Never do this, it will be evaluated at compile-time and not do what you want!
SetPlayerPos(0, ((SI_VAR(0) * 2)), 0);

// Instead, you can do:
SI_VAR(0) *= 2;
SetPlayerPos(0, SI_VAR(0), 0);
```

## Functions

You can call a script API function with standard function-calling syntax:

```c
GetPlayerPos($x, $y, $z);
$y += 10;
SetPlayerPos($x, $y, $z);
```

Some script API functions are 'blocking.' This means that they do not immediately return control to your script. A script containing no blocking statements will execute fully in a single frame (this is why infinite loops that lack a blocking statement will freeze the game).


## Blocks

A block is a single statement or a series of statements wrapped in curly brackets separated by semicolons. It is also valid to have a semicolon after, for example, an `if (cond) { ... }` block, but it is optional.

## Control flow

### `if` and `else`

```c
if (SI_VAR(0) == 0) {
    // ...
}
```

You can also use `else`.

```c
if (SI_VAR(0) > 30) {
    // ...
} else {
    // ...
}
```

`else if` can be used as a natural consequence of `if (cond) { ... }` being a valid block.

```c
if (SI_VAR(0) > 30) {
   // ...
} else if (SI_VAR(0) > 20) {
   // ...
} else {
   // ...
}
```

The `if` condition must be in one of the following forms:

* `_ == _` (equal to)
* `_ != _` (not equal to)
* `_ > _` (greater than)
* `_ < _` (less than)
* `_ >= _` (greater than or equal to)
* `_ <= _` (less than or equal to)
* `_ & _` (is flag set)
* `_ !& _` (is flag unset)

You cannot put complex expressions (such as those involving boolean `and`) in an `if` condition.

### `match`

A `match` can be considered a cousin of C's `switch`. It allows you to perform a bunch of checks on a value and execute the first block which has a true condition.

```c
match (SI_VAR(0)) {
    == 0 {
        // Executed if SI_VAR(0) == 0
    }

    != 0 {
        // Executed if SI_VAR(0) != 0
    }

    > 0 {
        // Never executed, because the `!= 0` condition will be tested first
    }
}
```

The following `match` conditions can be used:

* `_, _, _, ...` (equal to any of these)
* `== _` (equal to)
* `!= _` (not equal to)
* `> _` (greater than)
* `< _` (less than)
* `>= _` (greater than or equal to)
* `<= _` (less than or equal to)
* `& _` (is flag set)
* `else` (catch-all/default; always executes)

A `match` can be broken out of with `break`.

`matchc` can also be used to compare the given expression without dereferencing variables. This is usually never needed.

### `loop`

```c
loop {
    // This is an infinite loop
    // (be careful of creating infinite loops, they will freeze the game unless you use a blocking statement or `break` within)
}

loop 4 {
    // This will run 4 times
}

$i = 5;
loop $i {
    // This will run 5 times, decrementing $i each time
}
// $i is no longer 5

// You can also create conditional loops
$j = 0;
loop {
    $j += 1;
} until ($j == 10)
```

Loops can be broken out of with `break`.

### `break`

Within a `loop`, `break` jumps to the statement immediately following the loop.

Within a `match`, `break` jumps to the statement immediately following the match.

At the top-level, `break` **signals the end of the script data**. (This is primarily for matching buggy scripts in the original game; it disables the default behaviour of implicitly appending `return; break` to the script. You probably want to use `return` if writing new scripts.)

If you're inside, for example, a `loop` inside a `match`, but want to break out of the `match`, you can use `break match`. `break loop` is also supported.

### `return`

Stops script execution and returns control to any parent scripts `await`ing this one.

### `goto` and labels

```c
foo:
    goto foo;
```

If you create a label with a number as its name (e.g. `0:`), it will be allocated that label index rather than using the next available label index.

### `sleep`

`sleep` is a blocking statement that pauses your script for a given amount of time.

```c
// Wait for 10 frames before continuing
sleep 10;
```

```c
// Wait for 2 seconds before continuing
sleep 2 secs;
```

## Variables

You can use [the `SI` macros](https://github.com/ethteck/papermario/blob/abbeb58dd221d2849360fa138de24fd395d2a926/include/si.h#L102-L111) to use and mutate specific variables.

Named variables begin with `$` and are allocated to `SI_VAR` indexes automatically.

```c
$i = 10;
```

Is equivalent to

```c
SI_VAR(0) = 10;
```

Scripts should avoid combining use of `SI_VAR(_)` and `$`-variables.

Variables can be mutated using the following statements:

* `_ = _` (set)
* `_ += _` (increment)
* `_ -= _` (decrement)
* `_ *= _` (multiply)
* `_ /= _` (divide)
* `_ %= _` (modulo; integers only)
* `_ &= _` (bitwise AND)
* `_ |= _` (bitwise OR)

Any of the above operators can be suffixed with `f` or `c` for explicit floating-point or constant (non-variable-using) operation. `f` is implied where the right-hand-side is a float literal.

## Controlling other scripts

### `spawn` and `await`

You can run another script with `spawn` or `await`. The latter will block until the new script returns.

```c
Script spawn_example = SCRIPT({
    spawn child_script;
    // control reaches here immediately
});

Script await_example = SCRIPT({
    await child_script;
    // control reaches here 21 frames later (there is 1 frame of latency unless priority control is used)
});

Script child_script = SCRIPT({
    sleep 20;
});
```

The local variables of the calling script are copied to spawned/awaited scripts. When `await` finishes, variables from it copied back. This allows you to pass parameter variables to scripts, or have scripts return values to their caller. An example of this is `enter_walk`:

```c
#include "common.h"
#include "script_api/map.h"

Script main = SCRIPT({
    SI_VAR(0) = callback;
    spawn enter_walk;
})

Script callback = SCRIPT({
    // Executed after the player has entered the map
})
```

### `spawn` and `parallel` blocks

You can also perform lightweight threading with a `spawn` block. In the following example, both `very_long_script` and `other_very_long_script` will be executed at the same time.

```c
spawn {
    await very_long_script;
}

await other_very_long_script;
```

The `parallel` block is similar but will be killed when the parent script returns. For example:

```c
parallel {
    sleep 10 secs;
    SetPlayerPos(0, -1000, 0); // This will never execute
}

sleep 5 secs;
return;
```

### `kill`, `suspend`, and `resume`

When using `spawn` with another script, you can access its script instance ID. This allows you to control the other script whilst it runs.

```c
$other_id = spawn other_script;
sleep 10;
kill $other_id;
```

`suspend` and `resume` pause and resume the script instance. `kill` forces the script instance to terminate.

### `group`

Some scripts spawned by the engine begin in a specific group. A script can change its group with the `group` statement:

```c
group 0x2B;
```

Groups of scripts can be controlled together:

```c
group 0x2B;
kill group 0x2B;

// The script will be killed before control reaches here
```

You can also use `kill others _`, `suspend others _`, and `resume others _` to control scripts in a specific group _excluding this one_.

**Groups have specific, yet-unknown meanings to the game engine, so it is generally recommended you avoid them when modding.**

## `bind`

`bind` allows you to tell the engine to spawn a script when a trigger is activated.

```c
bind collider_10_interacted_with to TriggerFlag_WALL_INTERACT 10;
```

`bind` will only spawn the script if it doesn't already exist. For example, if the script `collider_10_interacted_with` ended with an infinite sleeping loop (and thus never returned) like `loop { sleep 1 }`, it would not be spawned again if the player interacted with collider ID 10 again.

Bound scripts can use the `unbind` statement to revoke the binding they were spawned with.

## Implementation details

Script compilation is performed by [compile_dsl_macros.py](../blob/master/tools/compile_dsl_macros.py) between `cpp` and `cc1`. In the interests of performance, this is only done for files that actually contain scripts.

Tooling and editors should be passed `-DSCRIPT(...)={}` to avoid them attempting to parse/lint the DSL syntax as a C struct literal.