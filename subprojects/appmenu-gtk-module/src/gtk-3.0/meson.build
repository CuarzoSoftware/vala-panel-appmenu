gtk3_module = shared_module(
    module_name, module_sources, x11_sources, gtk_shell_sources, kwin_sources,
    dependencies: [gtk3_parser_dep, wayland_dep, importer_dep],
    include_directories: appmenu_inc,
    install: true,
    install_dir: module_dir / gtk3.get_variable(pkgconfig: 'gtk_binary_version') / 'modules'
)
