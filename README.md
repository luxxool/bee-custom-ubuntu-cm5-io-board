# Create a custom Ubuntu livecd for arm64

Ce script Bash prépare un système Ubuntu ARM64 (aarch64) dans un environnement de construction isolé, un chroot est utilisé pour fabriquer une image de système live ou installable. Il configure le système, installe des paquets, puis y ajoute des éléments propres à certains ordinateurs portables.
Enfin, il nettoie l’environnement avant d’en sortir.

### Travail en Cours

Scripts to create a custom Ubuntu livecd iso image for use in testing experimental kernels with arm64 devices.

Before running this you need a compatible kernel and device tree.

### Example usage

```
./custom.sh /path/to/custom/linux-image.deb
```

or

```
./custom.sh /path/to/custom/linux-image.deb jammy
```

The custom.sh script will automatically create an arm64 livecd image for the release specified (or kinetic if not).
The output is at `~/kinetic-custom/ubuntu-kinetic-arm64-custom.iso` or the same location matching the specified release.
