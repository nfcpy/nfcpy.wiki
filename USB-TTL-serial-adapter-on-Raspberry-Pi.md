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

With [libftdi](http://www.intra2net.com/en/developer/libftdi/) there is an alternative way to talk to the FT232 adapter and [pylibftdi](https://pypi.python.org/pypi/pylibftdi) provides a Python module for it. With libftdi the read() call returns immediately with whatever is yet in the receive buffer, thus there needs to be some delay between write() and read(). Running the script below shows just a constant delay time for all the 500 iterations.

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
    root@mico:/home/pi# lsusb # find device number
    Bus 001 Device 010: ID 0403:6001 Future Technology Devices International, Ltd FT232 USB-Serial (UART) IC
    ...
    root@mico:/home/pi# cat /sys/kernel/debug/usb/usbmon/1u | egrep "B.:1:010:" # same device number as above
    ...
    b19e5700 2377186216 S Bo:1:010:2 -115 4 = 6563686f
    b19e5700 2377186414 C Bo:1:010:2 0 4 >
    b19e5700 2377196701 S Bi:1:010:1 -115 4096 <
    b19e5700 2377196910 C Bi:1:010:1 0 6 = 01606563 686f
    ...

When using "/dev/ttyUSB0" (reconnect adapter to get the device node) this looks different. There is a steady stream of URB submissions and callbacks that starts right after the port is opened. Just open and immediate close produces a couple of URB submissions and callbacks on the bulk input.

    python -c 'import serial; serial.Serial("/dev/ttyUSB0").close()'

    b67b7700 1282204702 S Bi:1:013:1 -115 512 <
    b67b7580 1282204720 S Bi:1:013:1 -115 512 <
    b67b7700 1282204937 C Bi:1:013:1 0 2 = 0160
    b67b7700 1282204957 S Bi:1:013:1 -115 512 <
    b67b7580 1282205056 C Bi:1:013:1 0 2 = 0160
    b67b7580 1282205062 S Bi:1:013:1 -115 512 <
    b67b7700 1282206438 C Bi:1:013:1 0 2 = 0160
    b67b7700 1282206447 S Bi:1:013:1 -115 512 <
    b67b7580 1282207807 C Bi:1:013:1 0 2 = 0160
    b67b7580 1282207814 S Bi:1:013:1 -115 512 <
    b67b7700 1282207945 C Bi:1:013:1 0 2 = 0160
    b67b7700 1282207961 S Bi:1:013:1 -115 512 <
    b67b7580 1282209317 C Bi:1:013:1 0 2 = 0160
    b67b7580 1282209332 S Bi:1:013:1 -115 512 <
    b67b7700 1282210462 C Bi:1:013:1 -2 0
    b67b7580 1282210481 C Bi:1:013:1 -2 0

Apparently there are two URBs initially submitted for rx data and then the FT232 responds with its status word, then the URB is submitted back and this goes on forever. For the PL2303 adapter it looks different, there's only the two initial URB submissions and then two callbacks that return the URBs without data at close time.

    b18a2380 2042865683 S Bi:1:014:3 -115 256 <
    b18a2e00 2042865695 S Bi:1:014:3 -115 256 <
    b18a2380 2043126348 C Bi:1:014:3 -2 0
    b18a2e00 2043126356 C Bi:1:014:3 -2 0

Knowing there's always a good second and a bad second, the following command should print "echo" if the response is within 100 milliseconds and print an empty line if not.

    python -c 'import serial; tty=serial.Serial("/dev/ttyUSB0", timeout=0.1); print(tty.read(tty.write("echo"))); tty.close()'

The USB traffic for a successful attempt shows how the "echo" string is send (line 3) and returned as 4 separate bytes. The The time between send complete (line 4) and the first byte received is 1983 microseconds (2802085019 - 2802083036) and we're running the port at 9600 baud.

    b18a2380 2802081170 S Bi:1:014:3 -115 256 <
    b18a2e00 2802081180 S Bi:1:014:3 -115 256 <
    b18a2a80 2802082848 S Bo:1:014:2 -115 4 = 6563686f
    b18a2a80 2802083036 C Bo:1:014:2 0 4 >
    b18a2380 2802085019 C Bi:1:014:3 0 1 = 65
    b18a2380 2802085034 S Bi:1:014:3 -115 256 <
    b18a2e00 2802085156 C Bi:1:014:3 0 1 = 63
    b18a2e00 2802085166 S Bi:1:014:3 -115 256 <
    b18a2380 2802086516 C Bi:1:014:3 0 1 = 68
    b18a2380 2802086530 S Bi:1:014:3 -115 256 <
    b18a2e00 2802087894 C Bi:1:014:3 0 1 = 6f
    b18a2e00 2802087905 S Bi:1:014:3 -115 256 <
    b18a2380 2802346336 C Bi:1:014:3 -2 0
    b18a2e00 2802346343 C Bi:1:014:3 -2 0

Hitting the bad second the USB traffic shows that there really nothing received before time out and thus it is not the fault of the usbserial driver.

    b18a2380 3528757154 S Bi:1:014:3 -115 256 <
    b18a2e00 3528757161 S Bi:1:014:3 -115 256 <
    b18a2a80 3528758839 S Bo:1:014:2 -115 4 = 6563686f
    b18a2a80 3528759016 C Bo:1:014:2 0 4 >
    b18a2380 3529116331 C Bi:1:014:3 -2 0
    b18a2e00 3529116339 C Bi:1:014:3 -2 0

With a large time out value we should be able to capture a trace where the echo comes after some hundred milliseconds. The timeit module measures the execution time of the open-write-read-close sequence and will be about a second or more on a bad attempt. Good times on a non-overclocked Raspi 2 should be less than 300 ms.

    $ python -m timeit -n1 -r 1 'import serial; tty=serial.Serial("/dev/ttyUSB0", timeout=2); print(tty.read(tty.write("echo"))); tty.close()'
    echo
    1 loops, best of 1: 1.01 sec per loop

Where it took 1.01 sec the USB traffic was a single bulk out submission (line 3) and a single bulk callback (line 5). From the write completion (bulk out callback on line 4) to the bulk in callback it took 738348 microseconds.

    b18a2380 69223328 S Bi:1:014:3 -115 256 <
    b18a2e00 69223335 S Bi:1:014:3 -115 256 <
    b18a2a80 69225002 S Bo:1:014:2 -115 4 = 6563686f
    b18a2a80 69225177 C Bo:1:014:2 0 4 >
    b18a2380 69963525 C Bi:1:014:3 0 4 = 6563686f
    b18a2380 69963555 S Bi:1:014:3 -115 256 <
    b18a2380 70216363 C Bi:1:014:3 -2 0
    b18a2e00 70216373 C Bi:1:014:3 -2 0

**Conclusion**

The usbserial driver submits two URBs when the device is opened. The USB core dispatches those URBs to the Host Controller Driver (HCD), on a Raspberry Pi this is "dwc_otg" for the DesignWare USB OTG Controller (an IP core within the Broadcom BCM270x SOC). When I/O is done, HCD invokes a callback to notify the core and the requesting driver.  The usbmon hooks reside in the core of USB stack, in the submission and callback paths. We observed that on good attempts the callbacks are invoked immediately when some data is available (returning fewer bytes than requested) and the usbserial driver assembles those until the requested amount or time out. On bad attempts there is a significant delay between the write operation and data received on bulk input, but all data is returned at once. An FTDI chip with TX/RX LEDs (showing USB in/out operations) and further test scripts it could be observed that there is indeed  initial TX and RX activity before the time when data is returned on bad attempts. The only single possibility left seems that either the "dwc_otg" driver or the DesignWare USB IP core is responsible.