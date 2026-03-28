# TELTONIKA-CALYX-EBD050-Raspberry-Pi-5G-Hat


**Raspberry Pi:**

sudo modprobe usbserial

sudo modprobe option

echo "1d12 0101" | sudo tee /sys/bus/usb-serial/drivers/option1/new_id

sudo apt update && sudo apt install microcom -y

sudo microcom -p /dev/ttyUSB2
{
AT+CPIN?

AT+CGDCONT?

AT+COPS=0

AT+QCFG="usbnet",1

AT+CFUN=1,1

AT+CGPADDR=1
}

ip link

sudo ip link set usb0 up

sudo apt update && sudo apt install isc-dhcp-client

sudo dhclient -v usb0

ip addr show usb0

ping google.com -I usb0

sudo nano /etc/resolv.conf

nameserver 1.1.1.1
nameserver 8.8.8.8

sudo chattr +i /etc/resolv.conf


**Windows:**

AT+QCFG="usbnet",2

AT+CFUN=1,1
