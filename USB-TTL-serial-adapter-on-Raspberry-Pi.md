An NFC reader such as the Adafruit PN532 breakout board can be easily connected to a Raspberry Pi via the Pi's UART or a USB TTL serial adapter (FTDI and others). Both work fine but there's a surprising difference when using a USB adapter. The time delta between closing the serial port and a next open influences the read time for the first call. This can be reproduced with a serial loopback device (TX connected to RX) and a little Python script.

    import serial
    import time
    
    port = "/dev/ttyUSB0"  # for the first adapter
    
    tty = serial.Serial(port, baudrate=115200, timeout=2.0)
    tty.write("echo"); tty.read(4); tty.close() #  ensure clean start
    
    for count in range(500):
        wait = float(count) / 100
        time.sleep(wait)
        
        tty = serial.Serial(port, baudrate=115200, timeout=2.0)
        t0 = time.time(); tty.write("echo"); tty.read(4); t1 = time.time()
        
        print("{:.2f} sec close to open, {:6.1f} ms to echo".format(wait, (t1-t0)*1000))

