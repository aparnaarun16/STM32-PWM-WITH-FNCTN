TIM3_CH1 is usually on:

PA6 (common)
or PB4 / PC6 depending on MCU


🔴 5. Timer configuration check

In CubeMX:

PWM mode enabled
Prescaler ≠ 0 (try 83 or 84 for 1MHz timer)
ARR ≠ 0 (try 999 or 1000)

Example good config:

Prescaler = 83
ARR = 999
PWM freq = 1 kHz

POLARITY -High
