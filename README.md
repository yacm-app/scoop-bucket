# Scoop bucket for YACM

[YACM](https://yacm.app/) (Yet Another Connection Manager) is a free and open
source connection manager for SSH, telnet and serial consoles.

```powershell
scoop bucket add yacm https://github.com/yacm-app/scoop-bucket
scoop install yacm/yacm
```

Update with `scoop update yacm`. The manifest installs the Windows zip (x64 or
ARM64) from the [GitHub releases](https://github.com/yacm-app/yacm/releases)
and adds YACM to the Start menu. YACM keeps its sessions, vault and settings
in `%AppData%\YACM`, so updates and `scoop uninstall yacm` leave them alone.

A workflow moves the manifest to each new release within three hours, after
checking the zips against their build provenance.

Problems with YACM itself: [issues](https://github.com/yacm-app/yacm/issues).
