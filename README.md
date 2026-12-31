![GhostMusic](banner.jpg)

# GhostMusic

Musica gratis y sin anuncios, hecha en El Salvador.

**Ultima version: 1.8.1**

## Descargar

| Equipo | Descarga |
|---|---|
| Android | [**GhostMusic-arm64.apk**](https://github.com/GhostMusicApp/GhostMusic/releases/latest/download/GhostMusic-arm64.apk) |
| PC (Windows 10/11) | [**GhostMusic-Setup.exe**](https://github.com/GhostMusicApp/GhostMusic/releases/latest/download/GhostMusic-Setup.exe) |
| Linux (un archivo) | [**GhostMusic-x86_64.AppImage**](https://github.com/GhostMusicApp/GhostMusic/releases/latest/download/GhostMusic-x86_64.AppImage) |
| Linux (instalador) | [**GhostMusic-linux-x64.tar.gz**](https://github.com/GhostMusicApp/GhostMusic/releases/latest/download/GhostMusic-linux-x64.tar.gz) |

O entra a [Releases](https://github.com/GhostMusicApp/GhostMusic/releases) para ver todas las versiones.

## Como instalar

**Android:** abre el APK en tu celular. Si Android te pregunta, permite **instalar apps de origen desconocido**.

**PC:** abre GhostMusic-Setup.exe y sigue los pasos.

**Linux:** al AppImage dale permiso de ejecucion y abrelo (necesita mpv). O descomprime el .tar.gz y corre `./install.sh`.

## Arch Linux: instalar compilando

Para Arch y sus derivadas (CachyOS, Omarchy, EndeavourOS, Manjaro...). Copiá todo este bloque, pegalo en la terminal y dale Enter. Instala lo que falte, compila GhostMusic en tu equipo y te lo deja en el menú con su ícono. Te va a pedir tu contraseña para instalar los paquetes.

<details>
<summary><b>Ver el instalador</b></summary>

```bash
mkdir -p "$HOME/.local/bin"
cat << 'EOF' > "$HOME/.local/bin/install-ghostmusic"
#!/usr/bin/env bash
set -euo pipefail

REPO_URL="https://github.com/marroquinadonay81-source/ghostmusic-ios-build.git"
BUILD_DIR="/tmp/ghostmusic-build"
INSTALL_DIR="$HOME/.local/opt/ghostmusic"
DESKTOP_FILE="$HOME/.local/share/applications/ghostmusic.desktop"

echo "==> Verificando dependencias del sistema en Arch Linux..."
pacman_pkgs=(git base-devel clang cmake ninja gtk3 mpv libsecret jsoncpp
  sqlite libayatana-appindicator libnotify desktop-file-utils)
missing_pkgs=()
for pkg in "${pacman_pkgs[@]}"; do
  if ! pacman -Qi "$pkg" >/dev/null 2>&1; then
    missing_pkgs+=("$pkg")
  fi
done
if [ "${#missing_pkgs[@]}" -gt 0 ]; then
  echo "==> Instalando paquetes faltantes: ${missing_pkgs[*]}"
  sudo pacman -S --needed "${missing_pkgs[@]}"
fi

# Flutter: si tu Arch no lo trae en sus repositorios, se saca del AUR.
if ! command -v flutter >/dev/null 2>&1; then
  if pacman -Si flutter >/dev/null 2>&1; then
    sudo pacman -S --needed flutter
  elif command -v yay >/dev/null 2>&1; then
    yay -S --needed flutter-bin
  elif command -v paru >/dev/null 2>&1; then
    paru -S --needed flutter-bin
  else
    echo "Falta Flutter. Instalalo desde https://docs.flutter.dev/install y volve a correr esto."
    exit 1
  fi
  hash -r
fi

echo "==> Clonando repositorio..."
rm -rf "$BUILD_DIR"
git clone --depth 1 "$REPO_URL" "$BUILD_DIR"
cd "$BUILD_DIR"

echo "==> Compilando GhostMusic (la primera vez tarda unos minutos)..."
[ -d linux ] || flutter create --platforms=linux --project-name ghost_music .
flutter pub get
flutter build linux --release

echo "==> Instalando en $INSTALL_DIR..."
pkill -x ghost_music 2>/dev/null || true
mkdir -p "$INSTALL_DIR"
rm -rf "${INSTALL_DIR:?}"/*
cp -a "$BUILD_DIR/build/linux/x64/release/bundle/"* "$INSTALL_DIR/"

echo "==> Instalando iconos..."
ICON_SRC="$INSTALL_DIR/data/flutter_assets/assets/icons/4.0x/ghost_icon.png"
if [ ! -f "$ICON_SRC" ]; then
  ICON_SRC="$INSTALL_DIR/data/flutter_assets/assets/icons/ghost_icon.png"
fi
if [ -f "$ICON_SRC" ]; then
  for size in 32x32 48x48 64x64 128x128 256x256 512x512; do
    mkdir -p "$HOME/.local/share/icons/hicolor/${size}/apps"
    cp "$ICON_SRC" "$HOME/.local/share/icons/hicolor/${size}/apps/ghostmusic.png"
  done
  gtk-update-icon-cache -f -t "$HOME/.local/share/icons/hicolor" 2>/dev/null || true
fi

echo "==> Creando el acceso directo..."
mkdir -p "$HOME/.local/share/applications"
cat << DESKTOP_EOF > "$DESKTOP_FILE"
[Desktop Entry]
Name=GhostMusic
Comment=Reproductor de musica nativo
Path=${INSTALL_DIR}
Exec=env LD_PRELOAD=/usr/lib/libgcc_s.so.1 ${INSTALL_DIR}/ghost_music
Icon=ghostmusic
Type=Application
Categories=AudioVideo;Music;Player;
StartupWMClass=ghost_music
Terminal=false
DESKTOP_EOF
update-desktop-database "$HOME/.local/share/applications" 2>/dev/null || true

cd "$HOME"
rm -rf "$BUILD_DIR"
echo "==> Listo, GhostMusic ya esta en tu menu."
EOF
chmod +x "$HOME/.local/bin/install-ghostmusic"
"$HOME/.local/bin/install-ghostmusic"
```

</details>

### Actualizar

Pegá este bloque una sola vez. Cuando salga otra versión, abrí la terminal y escribí `update-ghostmusic`.

<details>
<summary><b>Ver el actualizador</b></summary>

```bash
mkdir -p "$HOME/.local/bin"
cat << 'EOF' > "$HOME/.local/bin/update-ghostmusic"
#!/usr/bin/env bash
set -euo pipefail

rm -rf /tmp/ghostmusic-build
git clone --depth 1 https://github.com/marroquinadonay81-source/ghostmusic-ios-build.git /tmp/ghostmusic-build
cd /tmp/ghostmusic-build
[ -d linux ] || flutter create --platforms=linux --project-name ghost_music .
flutter pub get
flutter build linux --release

pkill -x ghost_music 2>/dev/null || true
mkdir -p "$HOME/.local/opt/ghostmusic"
rm -rf "$HOME/.local/opt/ghostmusic"/*
cp -a /tmp/ghostmusic-build/build/linux/x64/release/bundle/* "$HOME/.local/opt/ghostmusic/"

ICON_SRC="$HOME/.local/opt/ghostmusic/data/flutter_assets/assets/icons/4.0x/ghost_icon.png"
[ -f "$ICON_SRC" ] || ICON_SRC="$HOME/.local/opt/ghostmusic/data/flutter_assets/assets/icons/ghost_icon.png"
if [ -f "$ICON_SRC" ]; then
  for size in 32x32 48x48 64x64 128x128 256x256 512x512; do
    mkdir -p "$HOME/.local/share/icons/hicolor/${size}/apps"
    cp "$ICON_SRC" "$HOME/.local/share/icons/hicolor/${size}/apps/ghostmusic.png"
  done
fi

gtk-update-icon-cache -f -t "$HOME/.local/share/icons/hicolor" 2>/dev/null || true
update-desktop-database "$HOME/.local/share/applications" 2>/dev/null || true

cd "$HOME"
rm -rf /tmp/ghostmusic-build
echo "GhostMusic actualizado correctamente."
EOF
chmod +x "$HOME/.local/bin/update-ghostmusic"
"$HOME/.local/bin/update-ghostmusic"
```

</details>

> Si la terminal no reconoce `update-ghostmusic`, correlo así: `~/.local/bin/update-ghostmusic`

¿No querés compilar? Bajá el AppImage o el .tar.gz, que ya vienen listos.

**Contribución de: R0dro0** 🐧


> Cuando sale una version nueva, GhostMusic te avisa al abrirla y se actualiza sola (Android, PC y Linux).
> Si ya la tienes instalada, instala encima y no pierdes tu biblioteca.

## Apoya GhostMusic

GhostMusic es gratis y sin anuncios. Si te gusta y quieres apoyar para que siga creciendo:

[**Invitame un cafe en Ko-fi**](https://ko-fi.com/ghostmusic)

---

En este repositorio se publica la app para descargar.