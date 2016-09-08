An NFC reader such as the Adafruit PN532 breakout board can be easily connected to a Raspberry Pi via the Pi's UART or a USB TTL serial adapter (FTDI and others). Both work fine but there's a surprising difference when using a USB adapter. The time delta between closing the serial port and a next open influences the read time for the first call. This can be reproduced with a serial loopback device (TX connected to RX) and a little Python script.

    import serial
    import time
    
    port = "/dev/ttyUSB0"  # for the first adapter
    
    for count in range(500):
        wait = float(count) / 100
        time.sleep(wait)
        tty = serial.Serial(port, baudrate=115200, timeout=2.0)
        t0 = time.time()
        assert tty.write("echo") == 4
        assert tty.read(4) == "echo"
        t1 = time.time()
        tty.close()
        print("{:.2f} sec close to open, {:6.1f} ms to echo".format(wait, (t1-t0)*1000))

The script gradually increases the wait time between the serial port close and open calls and measures the time from send to receive. The output gets interesting when the wait time comes across the first second where there is suddenly a quite excessive turnaround time for the "echo" string.

    0.99 sec close to open,    1.3 ms to echo
    1.00 sec close to open,    1.2 ms to echo
    1.01 sec close to open,    1.2 ms to echo
    1.02 sec close to open,    1.2 ms to echo
    1.03 sec close to open, 1013.5 ms to echo
    1.04 sec close to open,    1.2 ms to echo
    1.05 sec close to open,  993.6 ms to echo
    1.06 sec close to open,    1.2 ms to echo
    1.07 sec close to open,  973.5 ms to echo
    1.08 sec close to open,  963.1 ms to echo
