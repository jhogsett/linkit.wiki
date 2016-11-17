Installed Mac FTDI drivers for the 3.3V USB serial cable
http://www.prolific.com.tw/US/ShowProduct.aspx?p_id=229&pcid=41
Tested with screen
cd /dev
ls tty.u*
screen /dev/tty.usbserial 57600
Press enter to activate console
Otherwise it spits out log data
^D to disconnect
NOTE: I connected the green TX pin of the FTDI cable to the RX pin on the Grove Linkit breakout board, and the RX pin of the FTDI cable to the TX pin on the Grove (otherwise it didn’t work)
