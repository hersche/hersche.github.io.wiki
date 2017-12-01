# Quectel EC25-E
Seems to be one of the default CAT4-LTE-modems (150Mbit down, 50Mbit up) shipped with ZBT WG3526.
There is openwrt for it, but no support for this modem. The stock-rom seems to work via Serial-interface, while "my" method using Qmi.

## Modify the source
Basicly, you have to backport some stuff to make it working.

Source: https://lists.freedesktop.org/archives/libqmi-devel/2017-January/002064.html