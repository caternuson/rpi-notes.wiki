# On the Pi Side

Check out [RPi Docs Here](https://www.raspberrypi.com/documentation/computers/remote-access.html#enable-the-vnc-server-on-the-command-line).

```
sudo raspi-config
```
**Interface Options -> VNC -> Enable = YES**

# On the Client Side
* Use [TigerVNC](https://tigervnc.org/) on Ubuntu.
* Go to [github](https://github.com/TigerVNC/tigervnc/releases) which then links to [sourceforge](https://sourceforge.net/projects/tigervnc/) for binaries.
* Download tar ball. (ex: `tigervnc-1.15.0.x86_64.tar.gz`)
* Look for `vncview` under `usr/bin/`.
* Run `vncviewer`
* Enter pi address
* Accept new cert
* Login with pi info
* Should now see Pi Desktop.
