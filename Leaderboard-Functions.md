### `leaderboard(title, description, start, cancel, submit, value, format)`

Defines a leaderboard. `title` and `description` must be strings.

`start`, `cancel`, and `submit` are trigger expressions similar to the [`achievement`](Achievement-Functions)'s `trigger` parameter.

`value` is a memory accessor, arithmetic expression, or a function that evaluates to a memory accessor or arithmetic expression.

`format` is one of the following:
* `VALUE` - number (default)
* `SECS` - the value is a number of seconds that should be formatted as `MM:SS`
* `FRAMES` - the value is divided by 60 and displayed as `MM:SS`
* `POINTS` - the value should be displayed as a zero-padded six digit number
* `MILLISECS` - the value is a number of hundredths of a second and will be displayed as `MM:SS.FF`
* `MINUTES` - the value is a number of minutes that should be formatted as `HHhMM`
* `SECS_AS_MINS` - the value is a number of seconds that should be formatted as `HHhMM`

**NOTE**: Leaderboards are not currently editable in the toolkit. As such, when a script generates a leaderboard, you have to go to the leaderboard definition in the left pane and copy the start/cancel/submit/value definitions to the clipboard and paste them into the web page for editing leaderboards.