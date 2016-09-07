An NFC reader such as the Adafruit PN532 breakout board can be easily connected to a Raspberry Pi via the Pi's UART or a USB to Serial converter (FTDI and others). Both work fine but there's one surprising difference when using a USB serial converter. The time delta between closing the serial port and a next open influences the read time for the first call. This can be reproduced with a serial loopback device (TXD connected to RXD) and the following Python script.

    import serial
    import time

    tty = serial.Serial("/dev/ttyUSB0", baudrate=115200, timeout=2.0)
    tty.write("echo"); tty.read(4); tty.close()
    
    for count in range(500):
        wait = float(count) / 100
        time.sleep(wait)

        tty = serial.Serial("/dev/ttyUSB0", baudrate=115200, timeout=2.0)
        t0 = time.time(); tty.write("echo"); tty.read(4); t1 = time.time()
        
        print("{:.2f} sec from close to open, {:6.1f} ms to echo".format(wait, (t1 - t0) * 1000))

