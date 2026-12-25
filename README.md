# cz-appmenu

Shows the menus of GTK 3 and GTK 4 apps in the global menu bar of the [Cuarzo](https://github.com/CuarzoSoftware/Cuarzo) desktop.

It's a fork of [vala-panel-appmenu](https://gitlab.com/vala-panel-project/vala-panel-appmenu), by Konstantin Pugin, which keeps only its `appmenu-gtk-module` (originally `unity-gtk-module`, by Ryan Lortie and William Hua) and the `appmenu-glib-translator` library it uses. The panel applets, the registrar and the Java support aren't here: see the original project for them.

## How it works

It's a module that GTK loads into each app. It exports the app's menu bar with D-Bus (`com.canonical.dbusmenu`), hides it from the window, and tells the compositor where to find it (`org_kde_kwin_appmenu_manager`). [Heaven](https://github.com/CuarzoSoftware/Heaven) reads it and shows it in the bar.

Everything is installed in a folder of its own, `<prefix>/lib/cz-appmenu`, so it doesn't conflict with the distro's `appmenu-gtk-module` nor affect other desktops. `cuarzo-session` enables it, with:

```sh
GTK_PATH=<prefix>/lib/cz-appmenu   # where GTK looks for modules
GTK_MODULES=cz-appmenu             # only GTK 3 needs it
```

Settings (e.g. apps to leave out) are read from `<prefix>/lib/cz-appmenu/default.conf`, and can be changed in `/etc/xdg/cz-appmenu/default.conf` or `~/.config/cz-appmenu/default.conf`.

Other apps don't use this module: Qt apps have [QtCuarzo](https://github.com/CuarzoSoftware/QtCuarzo), Chrome needs nothing, and Electron and Firefox need libdbusmenu, which the `cz-appmenu` packages install.

## Build

Needs Meson 1.3, GLib, Wayland, wayland-protocols, and GTK 3.22 and/or GTK 4.18. It's built for the versions of GTK found.

```sh
meson setup build
meson compile -C build
sudo meson install -C build
```

## Branches

- `main`: what Cuarzo uses.
- `upstream-fixes`: the original project plus fixes meant for it, one per commit, without anything of Cuarzo.

## License

LGPL 3 or later, as the original project.
