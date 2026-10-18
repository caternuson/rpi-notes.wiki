# On the Pi Side

Check out [RPi Docs Here](https://www.raspberrypi.com/documentation/computers/remote-access.html#enable-the-vnc-server-on-the-command-line).

```
sudo raspi-config
```
**Interface Options -> VNC -> Enable = YES**

# On the Client Side
* Use [https://tigervnc.org/](TigerVNC) on Ubuntu.
* Go to [https://github.com/TigerVNC/tigervnc/releases](github) which then links to [https://sourceforge.net/projects/tigervnc/](sourceforge) for binaries.
* Download tar ball. (ex: `tigervnc-1.15.0.x86_64.tar.gz`)
* Look for `vncview` under `usr/bin/`.
* Run `vncviewer`
* Enter pi address
* Accept new cert
* Login with pi info
Should now see Pi Desktop.
