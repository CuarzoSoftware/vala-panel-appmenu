project(
  'appmenu-glib-translator',
  'c',
version : '26.12',
meson_version : '>=1.2.0',
license : 'LGPL-3.0-or-later',
default_options : ['c_std=gnu11', 'buildtype=debugoptimized', 'warning_level=1']
)

gnome = import('gnome')
pkgconfig = import('pkgconfig')

glib_ver = '>=2.56.0'
giounix = dependency('gio-unix-2.0', version: glib_ver)
gdkpixbuf = dependency('gdk-pixbuf-2.0', required: false)

common_sources = files(
    'definitions.h',
)

common_headers = files('definitions.h')
translator_enums_gen = gnome.mkenums_simple(
  'translator-enums',
  sources: common_headers
)
translator_dbus = gnome.gdbus_codegen(
    'dbusmenu-interface',
    sources: 'com.canonical.dbusmenu.xml',
    interface_prefix: 'com.canonical',
    autocleanup: 'all',
    namespace: 'DBusMenu'
)

subdir('importer')
subdir('exporter')
subdir('parser')

translator_name = meson.project_name()
translator_public = [imp_public, exp_public, parser_public]
translator_inc = [include_directories('.'), imp_inc, exp_inc, parser_inc]

translator_lib = static_library(translator_name,
    common_sources, translator_enums_gen, translator_dbus, imp_sources, exp_sources, parser_sources,
    dependencies: [giounix, gdkpixbuf],
    include_directories: translator_inc,
    pic : true
)

translator_dep = declare_dependency(
        include_directories: translator_inc,
        dependencies: [giounix, gdkpixbuf],
        link_with: translator_lib
)

if get_option('tests')
    subdir('tests')
endif

if get_option('docs')
    subdir('docs')
endif