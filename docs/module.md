# Modules

1. `on_try_connect_bluetooth`, `on_try_connect_wifi`, or `on_try_connect_usb` is fired depending on transport
2. `on_idle_tick` runs at a set interval until the device is disconnected. Module is then cleaned up and stopped.

