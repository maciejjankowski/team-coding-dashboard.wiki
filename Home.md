Welcome to the team-coding-dashboard wiki!

# Kiosk mode chromium:
`/etc/xdg/lxsession/LXDE-pi/autostart`
````
@lxpanel --profile LXDE-pi
@pcmanfm --desktop --profile LXDE-pi
#@xscreensaver -no-splash
point-rpi
@chromium-browser --noerrdialogs --disable-infobars --chrome --kiosk --ignore-certificate-errors --disable-res
tore-session-state --app=https://docs.google.com/presentation/d/e/.../pub?start=true&loop=true&delayms=5000&

@unclutter -idle 0
@xset s off
@xset -dpms
@xset s noblank
````



## Chromium clean startup
````
sed -i 's/"exited_cleanly":false/"exited_cleanly":true/' ~/.config/chromium/Default/Preferences
sed -i ‘s/”exit_type”: “Crashed”/”exit_type”: “Normal”/’ ~/.config/chromium/Default/Preferences
````

## disable screen blanking
* https://raspberrypi.stackexchange.com/questions/752/how-do-i-prevent-the-screen-from-going-blank
* https://unix.stackexchange.com/questions/8056/disable-screen-blanking-on-text-console