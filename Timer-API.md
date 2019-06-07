# class Timer

# Constructors

`RTC(id,*, mode=Timer.ONE_SHOT, callback=None, period_ms=0)`

`id` 為 `0` ~ `3`

# Methods

### `init(*, mode=Timer.ONE_SHOT, callback=None, period_ms=0)`

### `stop()`

### `callback(func)`

# Constants

`Timer.ONE_SHOT`、`Timer.PERIODIC`

# Example Code

	form machine import Timer
	timer = Timer()

