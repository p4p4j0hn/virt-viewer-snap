# Remote Viewer snap

Public snap packaging of the upstream
[virt-viewer](https://gitlab.com/virt-viewer/virt-viewer) project,
presented in the store as **Remote Viewer**. It provides the
`remote-viewer` and `virt-viewer` commands: graphical SPICE and VNC
console clients, including opening `.vv` connection files such as
the console files downloaded from Proxmox VE.

## Layout

- `snap/snapcraft.yaml` - core26, strict confinement, GNOME extension.
  The app is staged from the Ubuntu archive `virt-viewer` package,
  which pulls in spice-client-gtk, gtk-vnc, libvirt-glib and govirt.
- `snap/gui/remote-viewer.desktop` - desktop entry registering the
  `application/x-virt-viewer` MIME type (`.vv` files) and the
  `spice://` / `vnc://` scheme handlers.

## Plugs

- `network`, `home` - connect to consoles, open `.vv` files from
  Downloads.
- `audio-playback`, `audio-record` - SPICE audio channels.
- `raw-usb` - SPICE USB redirection. Not auto-connected; connect with
  `snap connect virt-viewer:raw-usb` if needed.
- `ssh-keys` (virt-viewer only) - libvirt SSH transports. Not
  auto-connected.

## Building

    snapcraft pack

Builds for amd64 and arm64. Publishing requires registering the
`virt-viewer` name in the Snap Store and a store login; releases go
to the stable channel.

## Notes

- Upstream is at 11.0 (2021) and moves slowly; the version in
  `snapcraft.yaml` tracks the Ubuntu archive package.
- Some distributions build virt-viewer without SPICE support. Ubuntu
  still ships it with SPICE; if that changes, build from upstream
  source instead of staging the archive package.
- A Flatpak (`org.virt_manager.virt-viewer`) already exists; this
  snap exists for Ubuntu users who prefer snaps and for `.vv` file
  association out of the box.
