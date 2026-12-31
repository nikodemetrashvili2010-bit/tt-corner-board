# tt-corner-board

This is a board for testing Tiny Tapeout chips. The normal Tiny Tapeout kit can't change the voltage, so I'm making this board to change it for my own silicon chip that I designed.

I need this because my chip has 48 tiny oscillators that work like a fingerprint, and their speed varies with voltage and temperature. I want to know if the fingerprint stays the same when that happens.

So this board basically sets the voltage to 1.62, 1.8 or 1.95 V. It measures the real voltage, the current and the temperature, and sends all the information to the computer.

The board's brain is an ESP32-S3. The regulator makes the voltage, the meter checks it, and it connects to the small board the chip sits on, which is made by Tiny Tapeout.

My chip: https://github.com/nikodemetrashvili2010-bit/tt-ro-puf
