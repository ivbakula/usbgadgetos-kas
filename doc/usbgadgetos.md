# USB-GADGET-OS

## DESCRIPTION
     USB-Gadget-OS is custom Yocto Poky based Linux distribution designed
     for single board computers (SBCs) equipped with dual role USB ports.
     It uses the systemd init system.

     The image implements fully integrated solution for custom USB gadget gamepad
     passthrough system, providing following functionality:

           - Detection of USB gamepad devices, supporting both hotplug and
             coldplug events.

           - Continuous acquisition of input events and state data from
             connected gamepads via USB HID interface.

           - Transformation of raw input events into simplified and
             normalized gamepad state representation. Supported controls:

                    - Throttle  (R2 / RT)
                    - Brake     (L2 / LT)
                    - Steering  (left analog stick)

             All values are scaled to the range [0, 4095].

           - Periodic transmission of current gamepad state to a host
             system using a custom (proprietary) USB protocol via FunctionFS.

             Updates are sent every 16.67 ms (60 Hz), ensuring low latency
             and up-to-date state delivery.

## SUPPORTED HARDWARE
     Following SBC platforms are currently supported:

           - MangoPi MQ-Pro
           - Raspberry Pi 4 (64-bit only)
           - Raspberry Pi 3 (32-bit and 64-bit)
           - Raspberry Pi Zero 2 W (64-bit only)

## LIMITATIONS
     Only Xbox controllers are currently supported.

     The solution has been tested only on MangoPi MQ-Pro and Raspberry
     Pi 4 platforms.

     Raspberry Pi 3 is untested due to lack of available hardware.

     Raspberry Pi Zero 2 W is untested and may be unsuitable for this use
     case due to having only one usable USB port (second USB port is for PS only).

## ARCHITECTURE
     The solution is composed of set of cooperating components responsible
     for USB gadget configuration, device detection, and gamepad event
     processing.

     The main component is *gadget service*, accompanied by several
     supporting components:

           - setup-usb-gadget
           - finalize-usb-gadget
           - udev rules and helper scripts


## GADGET SERVICE
     Gadget service is core component of the system. It runs as a systemd service
	 unit.

     Its main responsibilities include:

           1. Listening for gamepad attach and detach events by polling
              UNIX domain socket. Event propagation is handled via udev
              (see UDEV section).

           2. Configuring USB interface and endpoint descriptors using
              FunctionFS (FFS).

           3. Receiving input events from connected gamepad by polling
              corresponding evdev file descriptor.

           4. Reporting latest gamepad state to host system by
              writing to appropriate FunctionFS endpoint (epX).

           5. State updates are transmitted every 16.67 ms (60 Hz). Timing
              is implemented using timerfd to ensure accurate scheduling.


## SETUP-USB-GADGET
     setup-usb-gadget is one-shot systemd unit executed once during system
     startup.

     Its responsibilities include:

           1. Configuring USB device and configuration descriptors via
              Linux ConfigFS interface.

           2. Mounting FunctionFS and binding it to the USB configuration
              created in ConfigFS.


## FINALIZE-USB-GADGET
     finalize-usb-gadget is one-shot systemd unit executed once during
     system startup.

     Its responsibilities include:

           1. Enabling USB Device Controller (UDC).

           2. Retriggering udev events to ensure proper handling of coldplug
              devices.


## UDEV
     Device detection and event propagation are handled exclusively via
     udev, which acts as *single source of truth* for both hotplug and
     coldplug events.

     System includes:

           - 99-gadget.rules
           - hotplug.sh

     99-gadget.rules filter relevant input device events and when matching
     event is received, hotplug.sh script is invoked (by UDEV daemon).

     hotplug.sh script performs following actions:

           1. Creates a symbolic link to the appropriate evdev device node
              (e.g. /dev/input/event<N>) under /run/gadget/.

           2. Notifies gadget service that gamepad is available and
              corresponding device node can be polled for input events.

## ENUMERATION AND HOTPLUG
     All services, including one-shot configuration units and main
     gadget.service, are started after udev has completed its initial
     enumeration of connected devices.

     While it is possible to implement device enumeration directly in
     gadget.service using libudev API, this approach is intentionally
     avoided for following reasons:

           1. Redundancy

              Udev daemon already provides device filtering and event
              handling via rules. Reimplementing this logic in C would be
              at least redundant if not unnecessarily complex and error-prone.

           2. Multiple sources of truth

              Implementing separate enumeration logic would introduce
              second, independent view of connected devices. This would lead
              to inconsistencies between boot-time enumeration and runtime
              hotplug handling.

     Instead, udev is treated as single source of truth for both
     coldplug and hotplug events.

     To ensure that already-connected devices are not missed, the system
     explicitly retriggers udev events using:

           udevadm trigger

     This operation is performed after gadget.service has been fully initialized,
     and is executed by finalize-usb-gadget.service.

     This guarantees that all relevant devices are re-announced and processed
     through the standard udev pipeline.


## EVENT FLOW

```{=markdown}
+----------------------+  +-------------------------------+  +--------------+  +------------+  +---------------------------+
| gadget.service       |  | finalize-usb-gadget.service   |  | udev.service |  | hotplug.sh |  | /run/gadget/gadget.sock   |
+----------------------+  +-------------------------------+  +--------------+  +------------+  +---------------------------+
           |                               |                         |                |                         |
           |  poll() (waiting)             |                         |                |                         |
           |--------------------------------------------------------------------------------------------------->|
           |                               |                         |                |                         |
           |                               |------------------------>|                |                         |
           |                               |     udevadm trigger     |                |                         |
           |                               |                         |                |                         |
           |                               |                         |---+ r          |                         |
           |                               |                         |   | u          |                         |
           |                               |                         |   | l          |                         |
           |                               |                         |   | e          |                         |
           |                               |                         |   | s          |                         |
           |                               |                         |<--+            |                         |
           |                               |                         |--------------->|                         |
           |                               |                         |   action=add   |                         |
           |                               |                         |                |                         |
           |                               |                         |                |------------------------>|
           |                               |                         |                | notify via UNIX socket  |
           |<---------------------------------------------------------------------------------------------------|
           |  poll() returns (POLLIN)      |                         |                |                         |
           |  process attach event         |                         |                |                         |
           |                               |                         |                |                         |
```
```{=latex}
\begin{center}
\includegraphics[width=\textwidth]{include/coldplug-flow.png}
\end{center}
```
     Flow summary:

           1. gadget.service blocks on poll() waiting for socket activity.

           2. finalize-usb-gadget.service executes "udevadm trigger",
              causing udev to re-emit events for already connected devices.

           3. udev applies filtering rules (99-gadget.rules) and invokes
              hotplug.sh for matching device events.

           4. hotplug.sh notifies gadget.service via UNIX domain socket.

           5. gadget.service wakes up (poll() returns) and processes
              device attach event.

     This mechanism ensures unified handling of both coldplug and hotplug
     events, without duplicating enumeration logic in user space.

## HOTPLUG EVENT FLOW

```{=markdown}
+----------------------+  +--------------+  +------------+  +---------------------------+  +----------------------+
| gadget.service       |  | udev.service |  | hotplug.sh |  | /run/gadget/gadget.sock  |  | /run/gadget/evdev    |
+----------------------+  +--------------+  +------------+  +---------------------------+  +----------------------+
           |                     |                |                         |                         |
           |  poll() (waiting)   |                |                         |                         |
           |----------------------------------------------------------------------------------------->|
           | gamepad  ---------> |                |                         |                         |
           | connected           |---+ r          |                         |                         |
           |                     |   | u          |                         |                         |
           |                     |   | l          |                         |                         |
           |                     |   | e          |                         |                         |
           |                     |<--+ s          |                         |                         |
           |                     |--------------->|                         |                         |
           |                     |  hotplug.sh    |                         |                         |
           |                     |  add/remove    |                         |                         |
           |                     |                |                         |                         |
           |                     |                |------------------------>|                         |
           |                     |                | notify via UNIX socket  |                         |
           |                     |                |                         |                         |
           |                     |                |-------------------------------------------------->|
           |                     |                | update symlink          |                         |
           |                     |                | (ln -s / unlink)        |                         |
           |<-----------------------------------------------------------------------------------------|
           |  poll() returns (POLLIN)                                                                 |
           |  process attach/detach event                                                             |
           |                     |                |                         |                         |
```
```{=latex}
\begin{center}
\includegraphics[width=\textwidth]{include/hotplug-flow.png}
\end{center}
```
     Flow summary:

           1. gadget.service blocks on poll() waiting for socket activity.

           2. udev detects device add/remove events and applies
              99-gadget.rules.

           3. hotplug.sh is invoked with corresponding action.

           4. hotplug.sh:
                 - updates the /run/gadget/evdev symlink
                 - notifies gadget.service via UNIX socket

           5. gadget.service wakes up and processes the event.


## HOTPLUG HANDLING NOTES
     The hotplug.sh script enforces that at most one gamepad device is
     active at any given time.

     This is achieved by tracking the state of symbolic link:

           /run/gadget/evdev

     Behavior:

           - If no device is currently active:
                 The script creates a symlink to the detected device node
                 and notifies gadget.service.

           - If a device is already active:
                 The script detects existing symlink and exits without
                 notifying gadget.service.

     Potential issue:

           In scenarios involving multiple devices, a race condition may
           occur. If a second gamepad is disconnected, the script may
           incorrectly remove active symlink and notify gadget.service.

           This behavior requires further validation and possible fixes.


## OTHER IMPLEMENTATIONS
     An alternative design approach is to integrate device enumeration and
     event handling directly into gadget.service using libudev API.

     In such a design:

           - udev is not used externally via rules and scripts
           - gadget.service becomes responsible for both enumeration and
             hotplug handling

     This approach was partially implemented but ultimately not adopted for
     the following reasons:

           - It duplicates functionality already provided by udev daemon
           - It introduces additional complexity in device filtering logic

     The current design leverages udev as the authoritative mechanism for
     device management, resulting in a simpler and more consistent system.

     The alternative implementation is available upon request.
