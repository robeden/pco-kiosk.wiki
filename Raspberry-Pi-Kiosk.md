# Purpose

This document describes the setup for running a kiosk powered by a [Raspberry Pi](http://www.raspberrypi.org/). It's a great little Linux-powered device which can be mounted to a monitor and hung on a wall.

# System Settings

## Rotate the display

Assuming you want to hang the display in portrait mode (recommended), you'll need to rotate the display. Edit `/boot/config.txt` and add the following line:

```
display_rotate=1
```

For more information see [RPiconfig](http://elinux.org/RPiconfig).


## Web browser

Follow instructions from this blog post: http://blogs.wcode.org/2013/09/howto-boot-your-raspberry-pi-into-a-fullscreen-browser-kiosk/

My /boot/xinitrc file looks as follows:

    #!/bin/sh
    while true; do
    
            # Clean up previously running apps, gracefully at first then harshly
            killall -TERM chromium 2>/dev/null;
            killall -TERM matchbox-window-manager 2>/dev/null;
            sleep 2;
            killall -9 chromium 2>/dev/null;
            killall -9 matchbox-window-manager 2>/dev/null;
    
            # Clean out existing profile information
            rm -rf /home/pi/.cache;
            rm -rf /home/pi/.config;
            rm -rf /home/pi/.pki;
    
            # Generate the bare minimum to keep Chromium happy!
            mkdir -p /home/pi/.config/chromium/Default
            sqlite3 /home/pi/.config/chromium/Default/Web\ Data "CREATE TABLE meta(key LONGVARCHAR NOT NULL UNIQUE PRIMARY KEY, value LONGVARCHAR); INSERT INTO meta VALUES('version','46'); CREATE TABLE keywords (foo INTEGER);";
    
            # Disable DPMS / Screen blanking
            xset -dpms
            xset s off
    
            # Reset the framebuffer's colour-depth
            fbset -depth $( cat /sys/module/*fb*/parameters/fbdepth );
    
            # Hide the cursor (move it to the bottom-right, comment out if you want mouse interaction)
            xwit -root -warp $( cat /sys/module/*fb*/parameters/fbwidth ) $( cat /sys/module/*fb*/parameters/fbheight )
    
            # Start the window manager (remove "-use_cursor no" if you actually want mouse interaction)
            matchbox-window-manager -use_titlebar no -use_cursor no &
    
            # Start the browser (See http://peter.sh/experiments/chromium-command-line-switches/)
            chromium --app=http://localhost:8888/
    done;


## inittab

The PCO Kiosk process is started via `/etc/inittab` (to ensure it stays running). Add this line: 

    pco:2345:respawn:/usr/pco-kiosk/run.sh


## Install

Create a `/usr/pco-kiosk` directory owned by root. In that directory, create the following `run.sh` script:

    #!/bin/sh
    
    # Set the working dir to the enclosing directory
    cd ${0%/*}
    
    java -cp "pco-kiosk.jar:dependencies/*" net.stratfordpark.pco.Main \
        <consumer_key> <consumer_secret> <access_key> <access_secret> 2>&1 | logger

You will need to replace `<consumer_key>`, `<consumer_secret>`, `<access_key>`, `<access_secret>` with OAuth keys obtained from PCO. See the [API documentation](http://get.planningcenteronline.com/api) for more information.

Set the file permission mode to `700` for `run.sh`. (WARNING: This file contains your API keys, so treat it as sensitive information.)

Next place the main `pco-kiosk.jar` file in `usr/pco-kiosk` and dependency jar files in a a sub-directory called `dependencies`.

Here is a directory listing showing ownership and file permissions of the relevant files:

    root@raspberrypi:/usr# ls -l | grep pco
    drwxr-xr-x   4 root root   4096 Apr 25 05:21 pco-kiosk
    
    root@raspberrypi:/usr# ls -l pco-kiosk/
    drwxr-xr-x 2 root root   4096 Sep  7  2014 dependencies
    -rw-r----- 1 root root 218680 Apr 25 05:17 pco-kiosk.jar
    -rwx------ 1 root root    277 Sep  7  2014 run.sh
    
    root@raspberrypi:/usr# ls -l pco-kiosk/dependencies/
    -rw-r--r-- 1 root root 206853 Sep  7  2014 gson-2.3.jar
    -rw-r--r-- 1 root root 200387 Sep  7  2014 javax.servlet-3.0.0.v201112011016.jar
    -rw-r--r-- 1 root root 103109 Sep  7  2014 jetty-http-9.0.2.v20130417.jar
    -rw-r--r-- 1 root root  83197 Sep  7  2014 jetty-io-9.0.2.v20130417.jar
    -rw-r--r-- 1 root root  91181 Sep  7  2014 jetty-security-9.0.2.v20130417.jar
    -rw-r--r-- 1 root root 335700 Sep  7  2014 jetty-server-9.0.2.v20130417.jar
    -rw-r--r-- 1 root root 103768 Sep  7  2014 jetty-servlet-9.0.2.v20130417.jar
    -rw-r--r-- 1 root root 330590 Sep  7  2014 jetty-util-9.0.2.v20130417.jar
    -rw-r--r-- 1 root root 111527 Sep  7  2014 jetty-webapp-9.0.2.v20130417.jar
    -rw-r--r-- 1 root root  41727 Sep  7  2014 jetty-xml-9.0.2.v20130417.jar
    -rw-r--r-- 1 root root  90799 Sep  7  2014 scribe-1.3.5.jar
    -rw-r--r-- 1 root root  26083 Sep  7  2014 slf4j-api-1.7.2.jar
    -rw-r--r-- 1 root root  52332 Sep  7  2014 spark-core-1.1.1.jar


## Wifi Connection Restarting

One common problem is dropping off the wifi due to intermittent connection problems. When this happens, the Pi won't reconnect by default. To fix this we'll use a script from [Alex Bain](http://alexba.in/blog/2015/01/14/automatically-reconnecting-wifi-on-a-raspberrypi/):

    #!/bin/bash
    
    # The IP for the server you wish to ping (8.8.8.8 is a public Google DNS server)
    SERVER=8.8.8.8
    
    # Only send two pings, sending output to /dev/null
    ping -c2 ${SERVER} > /dev/null
    
    # If the return code from ping ($?) is not 0 (meaning there was an error)
    if [ $? != 0 ]
    then
        # Restart the wireless interface
        ifdown --force wlan0
        ifup wlan0
    fi

Feel free to change the server as appropriate for your environment. Place the script in `/usr/local/bin/wifi_restart.sh`, change the ownership to `root` and make the script executable. Finally, add this line to `/etc/crontab`:

    */5 *   * * *   root    /usr/local/bin/wifi_rebooter.sh