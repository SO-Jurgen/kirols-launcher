# Kirols Launcher

Este repositorio alimenta el **Kirols Launcher**, el launcher para la comunidad de ElKiroLS.

- **Descargar el launcher:** [KirolsLauncher-win-Setup.exe](https://github.com/SO-Jurgen/kirols-launcher/releases/latest/download/KirolsLauncher-win-Setup.exe) (de la [última versión](https://github.com/SO-Jurgen/kirols-launcher/releases/latest)). Se instala una vez y después se actualiza solo.
- **Perfiles:** `perfiles.json` y sus archivos. Cada launcher los lee al abrirse, así que lo que cambies aquí les llega a todos sin instalar nada.

## Cómo editar los perfiles

Todo está en `perfiles.json`. Cada perfil va entre `{ }` dentro de `"perfiles"`:

```json
{
  "id": "ageofanarchy",
  "nombre": "Age of Anarchy",
  "tipo": "Servidor anárquico",
  "titulo": "AGE OF ANARCHY",
  "descripcion": "Alianzas, imperios y traiciones.",
  "color": "#7B5CF5",
  "logo": "ageofanarchy/logo.png",
  "banner": "fondos/noche.jpg",
  "fondo": "fondos/noche.jpg",
  "minecraft": "26.3",
  "servidor": "play.ejemplo.net",
  "proximamente": false,
  "fabric": "0.20.1",
  "mods": ["https://cdn.modrinth.com/data/.../fabric-api-0.169.0%2B26.3.jar", "archivos/mi-mod.jar"],
  "packs": ["archivos/Kirols - Pantalla de carga.zip"],
  "opciones": "archivos/default-options.txt"
}
```

| Campo | Qué es |
|---|---|
| `id` | Nombre interno, único: minúsculas, números, `-` y `_`. |
| `nombre` | El nombre del perfil (en avisos y en la barra lateral). |
| `tipo` | Lo que se ve encima del título, junto a la versión («SERVIDOR ANÁRQUICO · MINECRAFT 26.3»). |
| `titulo` | El título grande de la portada, en una línea (si es muy largo, se encoge). Sin este campo, el nombre en mayúsculas. |
| `descripcion` | El párrafo de debajo. |
| `color` | El color del botón JUGAR y los detalles, como `#7B5CF5` (el violeta de Kirols). Con un color oscuro, el texto de JUGAR sale blanco. |
| `logo` | Icono cuadrado de la barra lateral. |
| `banner` | El fondo de la portada, detrás del título (la izquierda se oscurece un poco para que se lea). `fondos/noche.jpg` es el de la página de ElKiroLS. |
| `fondo` | La imagen difuminada detrás de las demás páginas. |
| `minecraft` | La versión del juego. Tiene que ser la misma que la del servidor, y los mods, de esa versión. |
| `servidor` | IP (o IP:puerto): JUGAR entra directo al servidor. Con el mod `kirols-servidor` en la lista, el juego no tiene menú principal: si el servidor no responde o te echa, sale un botón para volver a entrar. `null` para abrir el menú normal. |
| `proximamente` | `true` muestra el perfil pero no deja jugar todavía. |
| `fabric` | Versión del loader de Fabric. Sin este campo el perfil es vanilla (sin mods). |
| `mods` | Enlaces de descarga de Modrinth (botón de descarga de la versión → copiar enlace) o archivos de este repositorio. |
| `packs` | Packs de recursos: se instalan y se activan la primera vez. |
| `opciones` | `options.txt` inicial para quien instala el perfil por primera vez. |

Las imágenes, mods y packs propios se suben a este repositorio y se escriben con su ruta (`ageofanarchy/logo.png`). Los enlaces de Modrinth se ponen tal cual.

Al final de `perfiles.json` está `"archivos"`: el SHA-1 y el tamaño de cada archivo, con los que el launcher comprueba que todo llegó bien. **No lo edites a mano**: lo escribe `tools/github/preparar.py`.

## Publicar cambios

Desde la carpeta `kirols` del proyecto:

```powershell
python -I tools/github/publicar.py perfiles
```

Revisa `perfiles.json` (y avisa con un mensaje claro si algo está mal), calcula `"archivos"` y lo sube. Los launchers lo ven la próxima vez que se abran, o en menos de 15 minutos si ya están abiertos; GitHub puede tardar hasta 5 minutos en servir la versión nueva.

Una versión nueva del launcher (código, diseño…) se publica con:

```powershell
python -I tools/github/publicar.py launcher
```

Cada launcher instalado la baja al abrirse: solo los archivos que cambiaron, normalmente unos cientos de KB.
