### MS Teams (official app) on Linux
Edit /usr/bin/teams and modify the line:
```
nohup "$TEAMS_PATH" "$@" --disable-namespace-sandbox --disable-setuid-sandbox > "$TEAMS_LOGS/teams-startup.log" 2>&1 &
```
to include the new option --disable-seccomp-filter-sandbox:
```
nohup "$TEAMS_PATH" "$@" --disable-seccomp-filter-sandbox --disable-namespace-sandbox --disable-setuid-sandbox > "$TEAMS_LOGS/teams-startup.log" 2>&1 &
```
but screen sharing don't work with **wayland** in app
***
### Screen Share + Chromium-based Browsers + Wayland
enable `chrome://flags/#enable-webrtc-pipewire-capturer` flag in features