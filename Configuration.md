# Config Path:

`%AppPath%/RustyStarX/RustyStar/config/config.toml`

# Detailed comments

```toml
# throttle all processes on startup
throttle_all_startup = true
# whether to enable SeDebugPrivilege, so part of system processes can be throttled
system_process = true
# define bypass list (ignored in blacklist_only mode of `listen_new_process`)
whitelist = [
    "RustyStar.exe",
    "explorer.exe",
    "dwm.exe",
    "csrss.exe",
    "svchost.exe",
    "Taskmgr.exe",
    "smss.exe",
    "ChsIME.exe",
    "ctfmon.exe",
    "WUDFRd.exe",
    "WUDFHost.exe",
    "msedge.exe",
    "ApplicationFrameHost.exe",
    "[System Process]",
    "System",
    "Registry",
    "wininit.exe",
    "services.exe",
    "lsass.exe",
    "SecurityHealthService.exe",
]

[listen_new_process]
# spawn new process listener
enabled = true
mode = "normal"
blacklist = []

[listen_foreground_events]
# spawn foreground window listener
enabled = true
```