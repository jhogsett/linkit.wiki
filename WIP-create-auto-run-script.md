Get it to auto run on power up
https://seeed.cc/how-to-make-a-python-script-auto-run-t-5933.html#!
https://wiki.openwrt.org/doc/techref/initscripts
Start and stop, higher number means later start up
See /etc/rc.d 
Created this script in /etc/init.d/circleci
#!/bin/sh /etc/rc.common
 
SCRIPT_NAME="CircleCI Status"
SCRIPT_PATH="/root/circleci4.py"
LOG_FILE="/tmp/circieci.log"
START=50
STOP=50
 
start() {       
        echo "Starting $SCRIPT_NAME"
        $SCRIPT_PATH >> $LOG_FILE 2>&1 &
}                
 
stop() {         
        echo "Stopping $SCRIPT_NAME"
    killall `basename $SCRIPT_PATH`
}
Copied circleci4.py to /root
Put #!/usr/bin/python at the top
Tested with
/etc/init.d/circleci start
Enabled with
# /etc/init.d/circleci enable
Next, try booting up
Worked
I set START=99 so it would start last
Worked
