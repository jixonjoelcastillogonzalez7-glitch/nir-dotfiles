# Niri Dotfiles

Configuración personal de Niri + Waybar en Arch Linux.

## Contenido

- niri/config.kdl — configuración de Niri.
- waybar/config — módulos y comportamiento de Waybar.
- waybar/style.css — apariencia de Waybar.
- packages.txt — paquetes necesarios para esta configuración.

## Dependencias

Los paquetes utilizados están listados en packages.txt.

Para instalarlos en Arch:

    sudo pacman -S --needed - < packages.txt

## Restaurar configuración

Desde la carpeta del repositorio:

    cd ~/niri-dotfiles

    mkdir -p ~/.config/niri ~/.config/waybar

    cp niri/config.kdl ~/.config/niri/
    cp waybar/config ~/.config/waybar/
    cp waybar/style.css ~/.config/waybar/

Después reinicia Niri o vuelve a iniciar tu sesión.

## Notas

El fondo de pantalla utilizado actualmente está fuera del repositorio y la configuración de Niri contiene una ruta local hacia él.

Esta configuración está hecha para:

- Arch Linux
- Niri
- Waybar
- PipeWire / WirePlumber

## Paquetes

Los paquetes necesarios están en packages.txt.

La lista incluye herramientas utilizadas por los atajos, Waybar, audio, Bluetooth, brillo, red y bloqueo de pantalla.
