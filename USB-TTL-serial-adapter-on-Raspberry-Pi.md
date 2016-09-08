An NFC reader such as the Adafruit PN532 breakout board can be easily connected to a Raspberry Pi via the Pi's UART or a USB TTL serial adapter (FTDI and others). Both work fine but there's a surprising difference when using a USB adapter. The time delta between closing the serial port and a next open influences the read time for the first call. This can be reproduced with a serial loopback device (TX connected to RX) and a little Python script.

    import serial
    import time
    
    port = "/dev/ttyUSB0"  # for the first adapter
    echo = "echo"
    
    for count in range(500):
        wait = float(count) / 100
        time.sleep(wait)
        with serial.Serial(port, baudrate=115200, timeout=2.0) as tty:
            t0 = time.time()
            assert tty.write(echo) == len(echo)
            assert tty.read(len(echo)) == echo
            t1 = time.time()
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

The echo time then continuously decreases until about the third second where it's all back to normal.

    1.99 sec close to open,   52.2 ms to echo
    2.00 sec close to open,   43.3 ms to echo
    2.01 sec close to open,   32.8 ms to echo
    2.02 sec close to open,   22.5 ms to echo
    2.03 sec close to open,   12.2 ms to echo
    2.04 sec close to open,    3.2 ms to echo
    2.05 sec close to open,    1.2 ms to echo
    2.06 sec close to open,    1.2 ms to echo

Now it requires a good deal of coffee to kill the time until it gets to the third second where the mess starts again.

    3.04 sec close to open,    1.2 ms to echo
    3.05 sec close to open,    1.1 ms to echo
    3.06 sec close to open,    1.1 ms to echo
    3.07 sec close to open, 1020.3 ms to echo
    3.08 sec close to open, 1009.7 ms to echo
    3.09 sec close to open, 1000.1 ms to echo

And this goes on. There is one good second followed by one bad second (actually some milliseconds more) and then again. Running the same experiment with a Linux PC and of course the same adapter produces just a boring sequence of short echo times - as expected. The three different adapters shown below tested on Raspberry Pi 2 and 3 exhibit the same behaviour.

    ID 10c4:ea60 Cygnal Integrated Products, Inc. CP210x UART Bridge / myAVR mySmartUSB light
    ID 067b:2303 Prolific Technology, Inc. PL2303 Serial Port
    ID 0403:6001 Future Technology Devices International, Ltd FT232 USB-Serial (UART) IC

With [libftdi](http://www.intra2net.com/en/developer/libftdi/) there is an alternative way to talk to the FT232 adapter and [pylibftdi](https://pypi.python.org/pypi/pylibftdi) provides a Python module for it. With libftdi the read() call returns immediately with whatever is yet in the receive buffer, thus there needs to be some delay between write and read(). Running the script below shows just a constant delay time for all the 500 iterations.

    import pylibftdi
    import time

    echo = "echo"

    for count in range(500):
        wait = float(count) / 100
        time.sleep(wait)
        with pylibftdi.Device() as dev:
            dev.bitrate = 115200
            t0 = time.time()
            assert dev.write(echo) == len(echo)
            time.sleep(0.01)
            assert dev.read(len(echo)) == echo
            t1 = time.time()
        print("{:.2f} sec close to open, {:6.1f} ms to echo".format(wait, (t1-t0)*1000))

Looking at the USB traffic while the libftdi script is running shows that there is exactly one URB submitted on the bulk output and one submitted on bulk input to get the rx data.

    pi@mico ~ $ sudo su
    root@mico:/home/pi# modprobe usbmon
    root@mico:/home/pi# lsusb
    Bus 001 Device 010: ID 0403:6001 Future Technology Devices International, Ltd FT232 USB-Serial (UART) IC
    ...
    root@mico:/home/pi# cat /sys/kernel/debug/usb/usbmon/1u | egrep "B.:1:010:"
    ...
    b19e5700 2377186216 S Bo:1:010:2 -115 4 = 6563686f
    b19e5700 2377186414 C Bo:1:010:2 0 4 >
    b19e5700 2377196701 S Bi:1:010:1 -115 4096 <
    b19e5700 2377196910 C Bi:1:010:1 0 6 = 01606563 686f
    ...

