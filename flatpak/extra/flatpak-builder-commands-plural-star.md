## Flatpak Builder

### Plural Star
> \* = version/patch number; update as needed

`flatpak-builder --force-clean --user --install-deps-from=flathub --repo=repo --install builddir io.byhanyou.pluralstardesktop.yaml`

`flatpak build-bundle repo pluralstardesktop.1.19.[*].flatpak app/io.byhanyou.pluralstardesktop/x86_64/master --runtime-repo=https://dl.flathub.org/repo/flathub.flatpakrepo`
