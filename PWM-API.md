# class PWM

Pulse Width Modulation

# Constructors

    machine.PWM(pin_no,freq *, duty=0)

# Methods

    pwm.deinit()

	pwm.freq([frequency])

	pwm.duty([duty cycle])

	pwm.stop()

# Constants

    PWM.CLK_SRC_2M
    PWM.CLK_SRC_20M
    PWM.CLK_SRC_40M

# Examples

    >>> from machine import PWM

	>>> p7 = PWM(7,freq=1000,duty=512)
	>>> p7.duty(1024)
	>>> p7.duty(512)
	>>> p7.duty(256)

	>>> p7.freq(1000)
	>>> p7.freq(2000)
	>>> p7.freq(19000)

