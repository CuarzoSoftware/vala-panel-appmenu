project(
    'cz-appmenu',
    'c',
    version : '26.12',
    meson_version : '>=1.3.0',
    license : 'LGPL-3.0-or-later'
)

# Built for the GTK versions whose development files are found
if not dependency('gtk+-3.0', version : '>=3.22.0', required : false).found() and not dependency('gtk4', version : '>=4.18.0', required : false).found()
    warning('GTK 3 and GTK 4 not found: cz-appmenu will not be built')
    subdir_done()
endif

subproject('appmenu-gtk-module')
