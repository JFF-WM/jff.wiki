## Screen Sharing

JFF does not capture the screen itself. Screen capture is handled through the XDG Desktop Portal: applications request a screen cast via the portal frontend, which delegates the request to the compositor-specific backend.

For JFF, this backend is [`xdg-desktop-portal-jff`](https://github.com/JFF-WM/xdg-desktop-portal-jff).

### Installation

Build and install the backend:

```bash
git clone https://github.com/killown/xdg-desktop-portal-jff
cd xdg-desktop-portal-jff

cargo build --release

sudo install -Dm755 target/release/jff-portal \
    /usr/libexec/xdg-desktop-portal-jff

sudo install -Dm644 resources/jff.portal \
    /usr/share/xdg-desktop-portal/portals/jff.portal

sudo install -Dm644 resources/org.freedesktop.impl.portal.desktop.jff.service \
    /usr/share/dbus-1/services/org.freedesktop.impl.portal.desktop.jff.service
```

### Configuration

Tell `xdg-desktop-portal` to use JFF's backend for screen casting by creating:

`~/.config/xdg-desktop-portal/jff-portals.conf`

```ini
[preferred]
org.freedesktop.impl.portal.ScreenCast=jff
```

Restart the portal frontend to apply the changes:

```bash
systemctl --user restart xdg-desktop-portal
```

### Screen Picker

The default screen picker uses [`fuzzel`](https://codeberg.org/dnkl/fuzzel) in dmenu mode.

You can use a different launcher, such as `wofi` or `rofi`, by creating `$XDG_CONFIG_HOME/jff/portal.conf`:

```toml
chooser = ["wofi", "--dmenu"]
```

Alternatively, set `JFF_PORTAL_CHOOSER` before starting the backend:

```bash
JFF_PORTAL_CHOOSER="wofi --dmenu"
```

The selected launcher is used to present the available screen-sharing targets.