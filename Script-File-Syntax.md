## Accessing Memory
* `byte(address)` - the 8-bit value at the specified address
* `word(address)` - the 16-bit value at the specified address
* `tbyte(address)` - the 24-bit value at the specified address
* `dword(address)` - the 32-bit value at the specified address
* `bit0(address)` - the least significant bit of the specified address
* `bit1(address)` - the second least significant bit of the specified address
* `bit2(address)` - the third least significant bit of the specified address
* `bit3(address)` - the fourth least significant bit of the specified address
* `bit4(address)` - the fifth least significant bit of the specified address
* `bit5(address)` - the sixth least significant bit of the specified address
* `bit6(address)` - the seventh least significant bit of the specified address
* `bit7(address)` - the most significant bit of the specified address
* `bit(index, address)` - the `index`th bit of the specified address (`index` must be between 0 and 31)
* `low4(address)` - the four least significant bits of the specified address
* `high4(address)` - the four most significant bits of the specified address
* `prev(accessor(address))` - the value of the specified address from the previous frame (_accessor_ is one of the above - i.e. `byte`)
* `prior(accessor(address))` - the last differing value of the specified address (_accessor_ is one of the above - i.e. `byte`)
* `bitcount(accessor(address))` - the number of non-zero bits at the specified address (_accessor_ is one of the above - i.e. `byte`)

## Arithmetic Operations
* `left + right` - adds numerical values or concatenates string values
* `left - right` - subtracts the second value from the first value
* `left * right` - multiplies numerical values
* `left / right` - divides the first value by the second value, the remainder is discarded
* `left % right` - calculates the remainder when the first value is divided by the second value

## Comparisons
* `left == right` - the two values are equal
* `left != right` - the two values are not equal
* `left > right` - the first value is greater than the second value
* `left >= right` - the first value is greater than or equal to the second value
* `left < right` - the first value is less than the second value
* `left <= right` - the first value is less than or equal to the second value

`left` and `right` must be a memory address, a constant, or a function that evaluates to a memory address or constant

#### Logical Comparisons
* `left && right` - both conditions must be true
* `left || right` - either condition must be true
* `!left` - the condition must be false

`left` and `right` must be comparisons or functions that evaluate to comparisons

#### Order of Operations
Operators are evaluated in this order (within a level, operators are evaluated left to right as they're read from the expression):
* Parentheses
* Multiplication, division, and modulus
* Addition and subtraction
* Comparisons
* Not
* And
* Or

The following statement:
`N + M * A < B && C > X || D / G * H > Y + Z`

Would be interpreted as:
`(((N + (M * A)) < B) && (C > X)) || (((D / G) * H) > (Y + Z))`

It is particularly important to understand how this affects the creation of alt groups:

`A == N && B == X || B == Y`

Because AND has higher precedence than OR, the interpreter sees:

`(A == N && B == X) || (B == Y)`

Which is two alt groups and no core group. An achievement must have a core group, so an `always_true` core group will be generated. You can use parentheses to force a different order. What was intended was:

`A == N && (B == X || B == Y)`

Here, `A == N` becomes the core group and there are two alt groups: `B == X` and `B == Y`.

## Variables
* `name = value`

`name` must start with a letter or underscore and may contain additional letters, numbers or underscores.

`value` may be a numerical constant, string constant, or expression. 
The expression will not be evaluated until the variable is used, which allows variables to be assigned to function calls, memory accessors, or logical comparisons to be evaluated later.

Variables allow storage of values for for later use. 

They may be assigned constant or calculated values. 

Variables within a function (including function parameters) are only accessible within the function. 

Variables outside a function may be used inside or outside of functions. 

Variables may not be referenced before they are defined.

#### Arrays
* `name = [ value1, value2 ]`

An array is a variable that stores multiple values. Arrays are accessed using square brackets. Indices are zero-based, so to access the first item of the array, use `name[0]`.

* `array_push(array, value)`

Appends `value` to the end of the array.

* `array_pop(array)`

Removes and returns the last `value` from an array. If the array is empty, integer 0 is returned. You can use `length()` to determine if the array is empty before calling `array_pop`.

#### Dictionaries
* `name = { key: value, key: value }`

A dictionary is a special type of variable that maps integer values to other values - typically string constants.
`key` may be a numerical constant or a variable or function call that evaluates to a numerical constant.

Dictionaries can be accessed or modified using square brackets: `value = name[key]`. `name[key] = value`

## Functions
* `function name(parameters) { code }`

A function is a reusable piece of code that may have slightly different behavior controlled by parameters that are passed to the function.

A function may `return` anything that can be assigned to a variable (numerical or string constants, or an expression to be evaluated later)

This shorthand defines a function that just returns the specified expression:

* `function name(parameters) => expression`

Functions are called by using the function name in an expression. Parameters may be passed by index or key.

* `variable = name(parameter1, parameter2)`
* `variable = name(p1 = parameter1, p2 = parameter2)`

## Loops
* `for key in dictionary { code }`

Executes the specified code for each key in the provided dictionary.

* `for item in array { code }`

Executes the specified code for each item in the provided array.

* `for index in range(start, stop, [step]) { code }`

Executes the specified code for each integer in the inclusive range between `start` and `stop`. If `step` is not specified, it's value is 1. `range(1, 5)` is equivalent to `[1,2,3,4,5]` and `range(1, 5, 2)` is equivalent to `[1,3,5]`.

## If/Else
* `if (condition) { code }`
* `if (condition) { code } else { code }`

Allows arbitrary execution of code. Typically used inside functions or loops to change behavior based on parameter or loop index values.

## Comments
* `// This is a comment`

Anytime the interpreter finds a double slash, the rest of the current line is ignored.

## Special functions
* `always_true()`

Defines the clause "1==1". Typically only used to move a PauseIf/ResetIf to an alt group:

`byte(0x1234) == 8 && (always_true() || (never(byte(0x2345) == 12) && unless(byte(0x3456) == 6)))`

This allows the achievement (core group) to trigger while the `never` is paused by the `unless`.

* `always_false()`

Defines the clause "0==1". Typically used for constructing  alt chains:

```
trigger = always_false()
for test in tests
    trigger = trigger || test
achievement(..., trigger = trigger)
```

If more than two alt groups exist, the `always_false` group will be removed from the final achievement code, but you can't OR conditions together without a starting condition.

* `format(format_string, parameters...)`

Builds a string by inserting `parameters` into placeholders in the `format_string`.

For example:
```
stage_names = {
    1: "Downtown"
}
stage_1_label = format("Stage {0} - {1}", 1, stage_names[1])
```
Would set `stage_1_label` to "Stage 1 - Downtown"

* `length(object)`

Returns the number of elements in a dictionary or array, or the number of characters in a string.

## Defining Achievements
* `achievement(title, description, points, trigger, [id], [published], [modified], [badge])`

Defines a new achievement with the specified `title` (string), `description` (string), `points` (integer), and `trigger`.
`trigger` is an expression with one or more comparisons. 

`id`, `published`, `modified`, and `badge` are optional parameters populated when generating a script from existing achievements. `id` is the achievement ID, and if provided when calling the `achievement` function, will generate a local achievement definition that the toolkit will merge into the existing achievement instead of putting as a separate local achievement. `badge` can be used to specify the image associated to the achievement. The others are used to document properties of the achievement, but are not used by the editor.

```
function current_board() => byte(0x0088)
function current_player() => byte(0x008C)
function trigger_win_game() => current_board() == 0x8B && current_player() == 0
achievement(
    title = "Score!", description = "Win a game with at least 600 points", points = 25,
    trigger = trigger_win_game() && byte(0x0573) >= 0xF6 // 0x0573 is hundreds place of score
)
```
First, a couple of helper functions are defined to make the code easier to read. 
Because all functions are inlined and evaluated on use, this expands to:
```
trigger = byte(0x0088) == 0x8B && byte(0x008C) == 0 && byte(0x0573) >= 0xF6
```
Achievement triggers support six special helper functions:
* ```repeated(count, comparison)``` - adds a HitCount to the condition - the specified comparison must be true for `count` frames to trigger the achievement. The frames do not have to be consecutive.
* ```once(comparison)``` - shorthand for ```repeated(1, comparison)``` - the specified comparison must have been true at one point, but is not required to currently be true to trigger the achievement.
* ```tally(count, comparisons)``` - adds a HitCount to the condition where multiple conditions may be true in the same frame. `comparison` may be an array of conditions, or multiple conditions passed as individual parameters. Each condition that is true on each frame will tally a HitCount. Multiple HitCounts may be tallied in the same frame. The overall tally must reach `count` to trigger the achievement.
* ```never(comparison)``` - this becomes a ResetIf. If the comparison is ever true, all HitCounts in the achievement are reset to 0. 
* ```unless(comparison)``` - this becomes a PauseIf. The group containing the PauseIf is not processed while this condition is true.
* ```measured(comparison, [when])``` - this adds a Measured flag to the comparison. If the comparison is `repeated`, the measurement will be the current number of hits out of the repeated target. Otherwise, the measurement will be the left side value out of the right side value (regardless of the comparison operation). Measurements are displayed in the overlay and have no effect on the behavior of the achievement. Use the `when` parameter to specify a secondary condition that must be true for the Measured value to be reported (i.e. for achievements where the player must be using a specific character). If the `when` condition is false, the Measured value will be 0, regardless of the values in the associated memory. Also note that the `when` condition must be true for the achievement to trigger.

`comparison` may be a series of AND'd or OR'd conditions. This will cause `repeated`, `once`, and `measured` to generate a series of OrNext and AndNext conditions, and `never` and `unless` will generate a series of ResetIf/PauseIf conditions.

## Defining Rich Presence
* `rich_presence_display(format_string, parameters...)`

Defines the Rich Presence script. Only one string may be defined per script - if called multiple times, the last one will win.

`format_string` is a string with zero or more placeholders that will be evaluated by the emulator at runtime. Uses the same syntax as the `format` function.
For each placeholder a parameter must be defined using the `rich_presence_` helper functions:
* `rich_presence_value(name, expression, format)`
* `rich_presence_lookup(name, expression, dictionary, fallback)`

`name` is the name to associate to the placeholder. 

`expression` is a memory accessor, arithmetic expression, or a function that evaluates to a memory accessor or arithmetic expression.

`dictionary` is the key to value map used to convert the result of `expression` into a string.

`fallback` is an optional parameter that tells the display string what to display if the value isn't found in the dictionary. Default is empty string "".

`format` is one of the following:
* `VALUE` - number (default)
* `SECS` - the value is a number of seconds that should be formatted as `MM:SS`
* `FRAMES` - the value is a number of frames that should be converted to seconds and displayed as `MM:SS`
* `POINTS` - the value should be displayed as a six digit score value followed by the word 'POINTS'
* `MILLISECS` - the value is a number of hundredths of a second and will be displayed as `MM:SS.FF`
* `MINUTES` - the value is a number of minutes that should be formatted as `HHhMM`
* `SECS_AS_MINS` - the value is a number of seconds that should be formatted as `HHhMM`

```
function lives() => byte(0x05D4) + 1
function stage() => byte(0x003A)
stages = { 1: "Downtown", 2: "Sewers" }
rich_presence_display("{0}, {1} lives",
    rich_presence_lookup("Stage", stage(), stages),
    rich_presence_value("Lives", lives())
)
```

#### Conditional Rich Presence

* `rich_presence_conditional_display(condition, format_string, parameters...)`

Defines a conditional Rich Presence display string. When executing the Rich Presence script, each condition is examined in order. If the condition is matched, that display string will be used. If no conditions are matched, the default display string will be used. You must still provide a default display string by calling `rich_presence_display`.

This function has the same structure as `rich_presence_display` with the additional `condition` parameter. `condition` must evaluate to one or more comparisons.

```
rich_presence_conditional_display(is_title_screen(), "Title Screen")
rich_presence_display("Playing Battle {0} in {1}", 
    rich_presence_value("Battle", current_level()),
    rich_presence_lookup("Landscape", current_landscape(), landscapes)
)
```

## Defining Leaderboards
* `leaderboard(title, description, start, cancel, submit, value, format)`

Defines a Leaderboard. `title` and `description` must be strings.

`start`, `cancel`, and `submit` are trigger expressions similar to the `achievement`'s `trigger` parameter.

`value` is a memory accessor, arithmetic expression, or a function that evaluates to a memory accessor or arithmetic expression.

`format` is one of the following:
* `VALUE` - number (default)
* `SECS` - the value is a number of seconds that should be formatted as `MM:SS`
* `FRAMES` - the value is divided by 60 and displayed as `MM:SS`
* `POINTS` - the value should be displayed as a zero-padded six digit number
* `MILLISECS` - the value is a number of hundredths of a second and will be displayed as `MM:SS.FF`
* `MINUTES` - the value is a number of minutes that should be formatted as `HHhMM`
* `SECS_AS_MINS` - the value is a number of seconds that should be formatted as `HHhMM`
