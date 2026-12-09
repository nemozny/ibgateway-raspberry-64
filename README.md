# ibgateway-raspberry-64
Running Interactive Brokers Gateway on Raspberry 4B + Debian 64-bit or Raspberry 5 + Raspberry Pi OS 64-bit

&nbsp;

Read this and other Raspberry Pi guides here
* [How to get Argon One v2 fan control working on Raspberry 4B and Debian 64](https://nemozny.github.io/argonone-debian-64/)
* [Running Interactive Brokers gateway on Raspberry 4B and Debian 64-bit](https://nemozny.github.io/ibgateway-raspberry-64/)
* [Share your Raspberry Debian 64-bit physical desktop remotely with x11vnc](https://nemozny.github.io/vnc-share-physical-monitor/)

&nbsp;

### Contents
* [Install OS](#install-os)
* [Agentic installation](#agentic-installation)
* [Download ibgateway/tws](#download-ibgatewaytws)
* [Bellsoft Liberica JDK](#bellsoft-liberica-jdk)
* [Run the Gateway/TWS installer](#run-the-gatewaytws-installer)
* [Running TWS / Gateway in GUI](#running-tws--gateway-in-gui)
* [Desktop session (LXDE on X11) with RealVNC](#desktop-session-lxde-on-x11-with-realvnc)
* [Starting the gateway with ibg-controller](#starting-the-gateway-with-ibg-controller)
* [Start the gateway from a script or cron](#start-the-gateway-from-a-script-or-cron)
* [Credits](#credits)

&nbsp;

### Credits
This thread helped me immensely - https://groups.io/g/twsapi/topic/install_tws_or_ib_gateway_on/25165590

&nbsp;

### Install OS
* Raspberry 4B - tested on Debian 64-bit from https://raspi.debian.net/tested-images/
* Raspberry 5 - tested on regular RPI OS 64-bit

&nbsp;

### Agentic installation
In December 2026 I did not follow this guide by hand. After installing the OS I gave [GitHub Copilot CLI](https://github.com/features/copilot/cli) a link to this guide (plus my config repo) and it handled all the installations and setup itself: packages, Java, the IB Gateway/TWS installers, ibg-controller, the desktop/VNC setup and the shortcuts. I only supplied the credentials and checked the results. The sections below were updated with what it found along the way.

&nbsp;

### Download ibgateway/tws
There is a new [download portal](https://www.interactivebrokers.com/en/trading/download-tws.php?p=offline-latest).

Direct links:
```
$ wget https://download2.interactivebrokers.com/installers/ibgateway/latest-standalone/ibgateway-latest-standalone-linux-x64.sh
$ wget https://download2.interactivebrokers.com/installers/tws/latest-standalone/tws-latest-standalone-linux-x64.sh
```

#### December 2026: native ARM Gateway
IBKR also publishes a **native ARM build of the Gateway** (with its own bundled ARM JRE), so for the Gateway you no longer need the x64 installer, Bellsoft JDK or the Java 17 workaround:
```
$ wget https://download2.interactivebrokers.com/installers/ibgateway/latest-standalone/ibgateway-latest-standalone-linux-arm.sh
$ chmod +x ibgateway-latest-standalone-linux-arm.sh
$ env -u DISPLAY ./ibgateway-latest-standalone-linux-arm.sh -q -dir ~/Jts-ibg/ibgateway/1053
```
* Use the **`latest`** channel. The `stable` channel was an older version (10.50) when I tried.
* `env -u DISPLAY` is required if you are in an SSH session with X11 forwarding, otherwise the installer crashes with `GraphicsEnvironment` errors.
* I install it into a separate folder (`~/Jts-ibg`) so it does not mix with the x64 TWS in `~/Jts`.
* There is **no ARM installer for TWS** (the URL returns 404), so TWS still needs the x64 installer + Bellsoft JDK below.

&nbsp;
&nbsp;

### Bellsoft Liberica JDK
Download [Bellsoft Liberica JDK](https://bell-sw.com/pages/downloads/), which bundles all Java modules that IB gateway needed.

* Select version "JDK 25 LTS"
* Linux
* Under Linux select ARM
* Dropdown "Package" select "Full JDK"
* Download .DEB installer

#### 2026
In 2026 for TWS/IBGateway versions 10.50+ you need Liberica JDK 25 - for me it was [bellsoft-jdk25.0.4.1+1-linux-aarch64-full.deb](https://download.bell-sw.com/java/25.0.4.1+1/bellsoft-jdk25.0.4.1+1-linux-aarch64-full.deb).  
See "Invalid twsInfo" error below.  
#### 2025
In 2025 I have downloaded JDK 17 LTS / 64-bit / Linux / ARM / Package: Full JDK - for me it was [bellsoft-jdk17.0.14+10-linux-aarch64-full.deb](https://download.bell-sw.com/java/17.0.14+10/bellsoft-jdk17.0.14+10-linux-aarch64-full.deb).  
#### 2023
In 2023 I have downloaded JDK 11 LTS / 64-bit / Linux / ARM / Package: Full JDK - for me it was [bellsoft-jdk11.0.20+8-linux-aarch64-full.deb](https://download.bell-sw.com/java/11.0.20+8/bellsoft-jdk11.0.20+8-linux-aarch64-full.deb).  

Do not forget to switch to "Full JDK"!

![bellsoft](https://github.com/user-attachments/assets/c011b324-ec14-4ed0-8825-1eb728142b13)


Install the JDK:
```
$ sudo dpkg -i bellsoft-jdk25.0.4.1+1-linux-aarch64-full.deb
Selecting previously unselected package bellsoft-java25-full.
(Reading database ... 226787 files and directories currently installed.)
Preparing to unpack bellsoft-jdk25.0.4.1+1-linux-aarch64-full.deb ...
Unpacking bellsoft-java25-full (25.0.4.1+1) ...
Setting up bellsoft-java25-full (25.0.4.1+1) ...
update-alternatives: using /usr/lib/jvm/bellsoft-java25-full-aarch64/bin/jar to provide /usr/bin/jar (jar) in auto mode
... omitted ...
update-alternatives: using /usr/lib/jvm/bellsoft-java25-full-aarch64/bin/serialver to provide /usr/bin/serialver (serialver) in auto mode
```

After a successful installation you can find your new JDK in /usr/lib/jvm/bellsoft-java25-full-aarch64/bin.

&nbsp;

#### October 2025
Back in 2023 I had to run the installer using Oracle JDK and then run the actual gateway/TWS using Bellsoft Java. That was no longer necessary in 2025, you can use Bellsoft for both. If you run into problems with the installer, you can try using Oracle JDK (ie. app_java_home="/opt/jdk1.8.0_441"). Download from [https://www.oracle.com/java/technologies/downloads/#java25](https://www.oracle.com/java/technologies/downloads/).

&nbsp;
&nbsp;

### Run the Gateway/TWS installer
#### October 2026
Installer was stubbornly using the bundled JRE, not the one I provided with Bellsoft Java. I needed to explicitly disable the bundled JRE using "INSTALL4J_DISABLE_BUNDLED_JRE=true".  
Then it was trying to run the GUI installer, although I was in CLI. Disable GUI with "-c".  

Run the installer like this:
```
$ INSTALL4J_DISABLE_BUNDLED_JRE=true  app_java_home="/usr/lib/jvm/bellsoft-java25-full-aarch64" sh ./tws-latest-standalone-linux-x64.sh -c
```
...while passing your Bellsoft JDK folder as the "app_java_home" parameter, disabling the bundled JRE and enabling the command line mode.

You might need to change "sh" to "bash", based on your circumstances.

The same applies to the TWS installer.

&nbsp;
&nbsp;

### Running TWS / Gateway in GUI
Installers create desktop shortcuts by default. To start the app using the shortcut, prepend
```
env app_java_home="/usr/lib/jvm/bellsoft-java25-full-aarch64"
```
to the shortcut command. For example the full command will look like this
```
env app_java_home="/usr/lib/jvm/bellsoft-java25-full-aarch64" "/home/nemozny/Jts/1053/tws" -J-DjtsConfigDir="/home/nemozny/Jts" %U
```

#### December 2026: TWS 10.53
TWS has no ARM build and ibg-controller could not drive it (the launcher insists on the exact JVM version and the input agent never came up), so I start TWS by hand from the desktop shortcut. Edit the `Exec` line of `~/Desktop/Trader Workstation 10.53.desktop` to:
```
Exec=env app_java_home=/usr/lib/jvm/bellsoft-java25-full-aarch64 "/home/nemozny/Jts/1053/tws" -J-DjtsConfigDir="/home/nemozny/Jts" %U
```
Plain launcher + Bellsoft JDK 25 starts TWS on the ARM Pi. Java 17 passed via `INSTALL4J_JAVA_HOME_OVERRIDE` is rejected by the launcher.

&nbsp;
&nbsp;

### Desktop session (LXDE on X11) with RealVNC
Both apps are GUI programs, so the primary setup is a real desktop session that you can watch over RealVNC Viewer (port 5900). Raspberry Pi OS (Debian 13) defaults to labwc/Wayland + wayvnc, which does not fit: use the X11 session (LXDE-like) and the RealVNC server:
```
$ sudo raspi-config nonint do_wayland W1          # X11 session (rpd-x = openbox + lxsession)
$ sudo raspi-config nonint do_boot_behaviour B4   # boot to desktop with autologin
$ sudo raspi-config nonint do_vnc 0               # this enables wayvnc, so then:
$ sudo systemctl disable wayvnc && sudo systemctl enable vncserver-x11-serviced
$ sudo raspi-config nonint do_vnc_resolution 1920x1080   # resolution without a monitor
$ sudo reboot
```
See [vnc-share-physical-monitor](https://github.com/nemozny/vnc-share-physical-monitor) for details. Everything below runs on this desktop (`DISPLAY=:0`).

### Starting the gateway with ibg-controller
#### October 2026
IBC Project was retired last month by its owner. For now I am using the latest released version, but for the future I may need to investigate https://github.com/code-hustler-ft3d/ibg-controller or some docker image.

#### December 2026: ibg-controller instead of IBC (Gateway only, no Docker)
[ibg-controller](https://github.com/code-hustler-ft3d/ibg-controller) is the maintained replacement for IBC. It is documented for Docker, but it is just a Python script plus a small Java agent, so it runs fine directly on the Pi. It works with the native ARM Gateway above. It supports Gateway; TWS is listed as "code in place, untested" and did **not** work for me (see TWS below).
```
$ sudo apt install x11-utils                      # xdpyinfo; python3 is already there
$ git clone https://github.com/code-hustler-ft3d/ibg-controller ~/ibg-controller
$ cd ~/ibg-controller && make                   # builds the agent jar, needs a JDK (Bellsoft is fine)
```
Credentials and settings go to an env file, e.g. `~/.config/ibg-controller.env` (`chmod 600`):
```
TRADING_MODE=paper
TWS_MAJOR_VRSN=1053
TWS_PATH=/home/<user>/Jts-ibg
TWS_USERID=...
TWS_PASSWORD=...
TWS_SERVER_PAPER=cdc1.ibllc.com     # your account's region: ndc1 / cdc1 / zdc1 / hdc1 .ibllc.com
EXISTING_SESSION_DETECTED_ACTION=primary
TIME_ZONE=Europe/Berlin
CONTROLLER_HEALTH_SERVER_PORT=8080
CONTROLLER_HEALTH_SERVER_HOST=127.0.0.1
#TWOFACTOR_CODE=                    # base32 TOTP secret, for unattended 2FA
IBG_DISPLAY=:0                      # run on the LXDE desktop; remove for the headless variant below
```
The Docker image's `run.sh` just starts a virtual display, a window manager and the controller. On the desktop you only need the controller, so the launcher is short (`~/bin/ibg.sh`, `chmod +x`):
```
#!/bin/bash
set -Eeo pipefail
set -a; . "$HOME/.config/ibg-controller.env"; set +a
export DISPLAY="${IBG_DISPLAY:-:0}" TWS_PATH="${TWS_PATH:-$HOME/Jts}"
export XAUTHORITY="${XAUTHORITY:-$HOME/.Xauthority}"
export GATEWAY_INPUT_AGENT_JAR="$HOME/ibg-controller/dist/gateway-input-agent.jar"
export GATEWAY_INPUT_AGENT_SOCKET="/tmp/ibg-input-${TRADING_MODE}.sock"
export CONTROLLER_READY_FILE="/tmp/ibg-ready-${TRADING_MODE}"
rm -f "$CONTROLLER_READY_FILE"
xdpyinfo >/dev/null 2>&1 || { echo "Display $DISPLAY not reachable" >&2; exit 1; }
exec python3 "$HOME/ibg-controller/dist/gateway_controller.py"
```
* The Gateway window appears on the LXDE desktop (visible over VNC); the desktop already has a window manager.
* The API is on `127.0.0.1:4002` (paper) / `4001` (live). Ctrl+C logs out cleanly.
* Wrong credentials make the controller stop in `HALTED` state without retrying (to avoid locking the account). Fix the env file and start again.
* Use a wrong `TWS_SERVER_*` and the login fails as well - see the ibg-controller `docs/BOOTSTRAP.md` for finding the right region.
* Only one 2FA method may be enabled on the IBKR account for unattended login.

<details>
<summary>Optional: headless variant (Xvfb + matchbox, no desktop)</summary>

Without a desktop session the Gateway can run on an invisible virtual display. Install `sudo apt install xvfb matchbox-window-manager`, remove `IBG_DISPLAY` from the env file and replace the `xdpyinfo` line of the launcher with:
```
export DISPLAY=:1
rm -f /tmp/.X1-lock
Xvfb "$DISPLAY" -ac -screen 0 1024x768x16 &
trap 'kill $(jobs -p) 2>/dev/null' EXIT
for _ in $(seq 20); do [ -S /tmp/.X11-unix/X1 ] && break; sleep 0.5; done
matchbox-window-manager -use_titlebar no >/dev/null 2>&1 &
sleep 1
```
(and drop the `exec` before `python3`, so the trap can clean up Xvfb on exit). The window manager is needed so the Gateway dialogs get focus and the input agent can drive them.

</details>

The older IBC way (optional, still works for the x64 Gateway/TWS) is collapsed below.

<details>
<summary>Optional: IBC setup (older way)</summary>

I was not able to start gateway headless without [IBC](https://github.com/IbcAlpha/IBC), because IBC passes additional arguments to gateway Java executable, so it is possible to use the Bellsoft JDK instead of the bundled JRE.

Download, install and configure your [IBC](https://github.com/IbcAlpha/IBC).

...
IBC configuration is out of scope
...

After you have set up your IBC, do not forget to make all scripts executable. I made that mistake several times.
```
$ cd ibc
$ chmod +x *.sh
$ chmod +x scripts/*.sh
```

Edit ibc/gatewaystart.sh or twsstart.sh and at the head of the file there are some basic configuration parameters:
```
TWS_MAJOR_VRSN=1053
IBC_INI=~/ibc/config.ini
TRADING_MODE=
TWOFA_TIMEOUT_ACTION=exit
IBC_PATH=/opt/ibc
TWS_PATH=~/Jts
TWS_SETTINGS_PATH=
LOG_PATH=~/ibc/logs
TWSUSERID=
TWSPASSWORD=
FIXUSERID=
FIXPASSWORD=
JAVA_PATH=
HIDE=
```

Update TWS_MAJOR_VRSN=1053 for 10.53 version (current).

BTW, you can use these values / scripts to run several gateways in parallel, with different configurations, IB logins and on different ports. Just create config-paper.ini with corresponding gatewaystart-paper.sh and config-live.ini with gatewaystart-live.sh.

The single most important argument is the **JAVA_PATH** configuration variable.


Edit your ibc/gatewaystart.sh script and change JAVA_PATH to
```
JAVA_PATH=/usr/lib/jvm/bellsoft-java25-full-aarch64/bin
```
or whichever version you have used.

&nbsp;
&nbsp;

### Running the gateway

```
$ cd ibc
$ ./gatewaystart.sh
```
IBC should fire up your gateway after a short delay.

&nbsp;

### October 2026: "Invalid twsInfo" error
After updating to IBC 3.24.2 + tws/gateway 10.51 + Bellsoft JDK 25 I am experiencing the "Invalid twsInfo" after authenticating to TWS/gateway. The application loads configuration and shortly before displaying the GUI it shows the error and crashes.

To fix this you need to install the app using Bellsoft JDK 25, but **run the application using Bellsoft JDK 17**. Do not ask me why.  
Change JAVA_PATH to "java17" - JAVA_PATH=/usr/lib/jvm/bellsoft-**java17**-full-aarch64/bin in your gatewaystart.sh. And in your desktop shortcut.

</details>

&nbsp;
&nbsp;

### Start the gateway from a script or cron
In my python scripts I am starting the gateway before any actual processing starts. However the gateway/TWS can only run in GUI, it cannot run headless, in shell. For graphical environment you can use whatever GNOME / KDE came with your desktop. On server without a physical screen you can replace X server with "xvfb" - Virtual Framebuffer 'fake' X server. There are plenty of HOWTO's over the internet.

In any case, if you execute your scripts from a remote shell, not from shell on your physical/virtual screen, you need to pass the DISPLAY variable to project the application on the X display. You also need to avoid the modern Wayland, since Wayland is a communication protocol and not a server like X11, so AFAIK you can NOT do the above with Wayland. Wayland does not provide the DISPLAY variable and WAYLAND_DISPLAY does not work.

For further reading see [https://github.com/nemozny/vnc-share-physical-monitor](https://github.com/nemozny/vnc-share-physical-monitor).

<details>
<summary>Optional: IBC scripts on DISPLAY :0</summary>

Update your IBC scripts (twsstart.sh and gatewaystart.sh), at the very end of the script you can see:
```
if [[ "$1" == "-inline" ]]; then
    exec "${IBC_PATH}/scripts/displaybannerandlaunch.sh"
else
    title="IBC ($APP $TWS_MAJOR_VRSN)"
    xterm $iconic -T "$title" -e "${IBC_PATH}/scripts/displaybannerandlaunch.sh" &
fi
```
First make sure you actually have "xterm". Change xterm for whatever GUI console app you had installed. It happened to me I had "lxterminal" and no "xterm" on a fresh install.

Add "DISPLAY=:0" to the second to last line:
```
    DISPLAY=:0 xterm $iconic -T "$title" -e "${IBC_PATH}/scripts/displaybannerandlaunch.sh" &
fi
```
This will run the app in your X session.

You can then kill the app by running a shell command "pkill java".

</details>
