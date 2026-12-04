# Install on Raspberry Pi OS Lite

These steps were tested on Raspberry Pi OS Lite (Trixie) with Large Controls Player 0.9.64. They use labwc to put the player on the Pi's attached screen. Raspberry Pi Connect Lite can stay available as a browser-based terminal.

## Install the player and Wayland packages

Get the Debian installer from the [releases page](https://github.com/chrisdamonpoe-byte/Large-Controls-Player-Releases/releases) and copy it to your home directory on the Pi. In Pi Connect or SSH, run the following. Replace the example filename with the installer you copied.

```sh
cd ~
sudo apt update
sudo apt install labwc qt6-wayland ./largecontrols_0.9.63_all.deb
dpkg -s largecontrols | grep -E '^(Status|Version):'
```

Look for `Status: install ok installed`. If the player is already installed, install just `labwc` and `qt6-wayland`.

## Test the display and touch

Connect a keyboard and log in on the Pi's attached display. Run `tty` to check where you are. A numbered console such as `/dev/tty1` is local. A path such as `/dev/pts/0` is a remote shell.

Launch the player as your normal user at the local console:

```sh
labwc -S 'env QT_QPA_PLATFORM=wayland largecontrols --verbose' > "$HOME/largecontrols-launch.log" 2>&1
```

Tap **Settings** or move the volume slider to check touch. For an HDMI touchscreen with a separate USB touch connection, connect the USB data cable as well. If touch does not respond, install `libinput-tools` and run `sudo libinput list-devices`. Look for a device with `touch` under its capabilities.

## Start the player at boot

1. In the player, leave **Start at login** enabled.
2. Run `sudo raspi-config` and enable **console** auto-login under **System Options → Auto Login** for your regular Pi user. Finish without rebooting yet. Console auto-login opens the physical console without prompting for that user's password.
3. Paste the block below once as that same user. It assumes the standard Pi OS Lite Bash login setup, where Bash reads `~/.profile`. If you use a custom `~/.bash_profile` or `~/.bash_login`, put the inner configuration there or make sure it sources `~/.profile`.

```sh
cat >> ~/.profile <<'EOF'

# Start Large Controls Player on the Pi's physical boot console.
if [ "$(tty 2>/dev/null)" = /dev/tty1 ] &&
   [ -z "${WAYLAND_DISPLAY:-}" ] &&
   /usr/bin/python3 -B -c 'import sys; sys.path.insert(0, "/usr/lib/largecontrols"); import autostart; sys.exit(0 if autostart.is_enabled() else 1)'
then
    labwc -S 'env QT_QPA_PLATFORM=wayland largecontrols' > "$HOME/largecontrols-launch.log" 2>&1
fi
EOF
```

The console check keeps remote shells from starting a second player. If you use Pi Connect Lite, enable lingering for your current login so it stays reachable after reboot. Then reboot to test.

```sh
sudo loginctl enable-linger "$(id -un)"
sudo reboot
```

The player should open fullscreen on the Pi's display. Turn off **Start at login** in the player to skip the automatic launch on the next boot.

## Recover a blank screen

The labwc **Reconfigure** menu reloads labwc's settings. If you see that menu but the player never opens, read the launch log from Pi Connect:

```sh
tail -n 50 ~/largecontrols-launch.log
```

If the log shows a session or DRM error, check for a local console session with `loginctl --no-pager list-sessions`. To open a separate local console from Pi Connect:

```sh
sudo systemctl start getty@tty2.service
sudo chvt 2
```

Log in on the attached screen with a keyboard and retry the manual launch there. The uppercase `-S` option closes labwc when the player exits.

[Raspberry Pi console and auto-login documentation](https://www.raspberrypi.com/documentation/computers/configuration.html) · [Raspberry Pi Connect documentation](https://www.raspberrypi.com/documentation/services/connect.html) · [labwc command reference](https://manpages.debian.org/trixie/labwc/labwc.1.en.html)
