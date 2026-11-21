# Plantilla de temas para 2FA

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · **[Español](README.md)** · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

Esta plantilla para [2FA](https://github.com/wuzf/2fa) 2.0.0 o posterior permite crear un tema v2 (`themeApiVersion: 2`, `kind: "app"`, SDK API 1) para toda la interfaz. Puedes instalarla directamente. Incluye listas de cuentas agrupadas o planas, búsqueda, ordenación, filtro por servicio, copia del código actual y del siguiente, cuenta atrás, contadores HOTP y gestión de errores, menús por cuenta, página **Gestionar**, avisos de estado, versión y enlaces del proyecto. Admite 15 idiomas, modos claro y oscuro y navegación por teclado. El diseño sencillo facilita la personalización.

## 1. Requisitos

- [Node.js](https://nodejs.org/) 20 o posterior
- [git](https://git-scm.com/)

## 2. Crear tu repositorio

En GitHub, elige **Use this template → Create a new repository** o clona la plantilla.

```sh
git clone https://github.com/wuzf/2fa-theme-template my-2fa-theme
cd my-2fa-theme
```

En `LICENSE`, sustituye el nombre del titular en `Copyright (c) 2026 2FA Theme Contributors` por el tuyo.

## 3. Instalar dependencias

```sh
npm ci
```

## 4. Abrir el entorno de desarrollo

```sh
npm run dev
```

Abre <http://127.0.0.1:4201>. Si el puerto está ocupado, usa `PORT=4300 npm run dev`. El entorno simula cuentas y reloj. Solo registra las llamadas, sin copiar ni guardar datos. Los textos de la aplicación anfitriona están en inglés. Tras ajustar el diseño, compruébalo en una instancia real (paso 10).

Los enlaces superiores activan el modo oscuro, el chino y la vista compacta. También simulan carga, lista vacía, fallo de lectura, sesión cerrada, inicio de sesión sin confirmar, cambios pendientes sin conexión, cuentas ocultas y HOTP pendiente de verificación. Puedes añadir `?state=offline&scheme=dark&lang=zh-CN` a la URL.

## 5. Estructura y primeros cambios

| Ruta                    | Función                                                                                                               |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `theme.config.js`       | **Empieza aquí.** Manifiesto con ID, nombre, versión, autor, descripción, estilos y ajustes.                          |
| `src/theme.js`          | Páginas, tarjetas de cuenta, mensajes y eventos. Busca `Customise:`.                                                  |
| `src/menu.js`           | Grupos, funciones de la aplicación y orden de la página **Gestionar**.                                                |
| `src/i18n.js`           | Textos del tema en 15 idiomas, claves de la aplicación y textos alternativos en inglés.                               |
| `src/hostAppearance.js` | Colores, esquinas y fuentes de los diálogos, menús y avisos de la aplicación. Mantenlos en sintonía con `tokens.css`. |
| `src/styles/tokens.css` | Variables de color, tipografía y espaciado para los modos claro y oscuro.                                             |
| `src/styles/theme.css`  | Diseño y componentes.                                                                                                 |
| `dev/`                  | Entorno de desarrollo excluido del paquete.                                                                           |
| `scripts/`              | Scripts de compilación, servidor de desarrollo, validación y pruebas.                                                 |
| `tests/`                | Pruebas.                                                                                                              |

1. Cambia `id`, `name`, `author`, `description` en `theme.config.js` e inicia `version` en `0.1.0`. El `id` identifica la serie y debe conservarse después de publicar.
2. En `src/theme.js`, cambia `#/theme/my-2fa-theme/` por `#/theme/<id>/` y actualiza `name` en `package.json`.
3. Usa los mismos colores en ambos archivos (`src/styles/tokens.css` + `src/hostAppearance.js`). Una prueba los compara.
4. Si cambias el prefijo `tpl-`, hazlo a la vez en JS, CSS y pruebas.

## 6. Reglas de validación y funcionamiento

- **No calcules los códigos.** Muestra solo `otp.current` / `otp.next` de la instantánea. Para copiar, llama a `sdk.otp.readCopyTarget()` → `sdk.otp.copy()` en el mismo clic, sin `await` entre ambas llamadas. Devuelve el ticket intacto, sin almacenarlo, clonarlo ni crear uno propio.
- Usa `sdk.host.open()` para abrir los diálogos de alta, edición, eliminación, importación, exportación, ajustes, inicio y cierre de sesión. No llames directamente a `/api/`.
- **No reintentes HOTP automáticamente.** Si el resultado es incierto o requiere verificación, muestra el estado y deja que el usuario pulse **Comprobar el contador** (`sdk.otp.reconcile()`).
- Incluye todas las dependencias. No cargues CDN, fuentes, imágenes, CSS ni JS remotos. Solo se admiten JS, CSS, JSON, PNG, JPEG, WebP, GIF, WOFF2 y TXT bajo `licenses/`. Excluye HTML, SVG y mapas de código fuente.
- Todos los archivos del paquete son públicos. No incluyas claves, tokens ni datos personales.
- Limita los estilos a `.tpl-theme` para proteger los diálogos. Usa `:hover` solo en `@media (hover: hover)` y añade `:active` con el mismo selector en `@media (hover: none)`. Conserva `[hidden] { display: none !important }` y un `:focus-visible` perceptible.
- Traduce los textos propios a los 15 idiomas. Obtén los nombres de las funciones de la aplicación con `sdk.i18n.t(key)`.
- En v2 cada ajuste tiene una sola etiqueta fija. Combina chino e inglés como en `"信息密度 / Density"`.
- Utiliza solo `#/theme/<id>/...`. No registres un Service Worker ni borres cachés. Para recargar, usa `sdk.lifecycle.requestReload()` en lugar de `location.reload()`.
- Muestra el acceso correspondiente cuando la sesión esté cerrada o sin confirmar. No simules el estado real con datos de ejemplo.

## 7. Pruebas

```sh
npm test
```

`npm test` ejecuta los archivos de `tests/` en serie, cada uno en un proceso limitado a 512 MB y 180 segundos. Evita `node --test tests/`. Si falla una comparación del DOM, Node imprime todo el grafo de objetos de happy-dom y puede agotar la memoria. Filtra por nombre con los mismos límites mediante este comando.

```sh
npm test -- menu-order
```

Para ejecutar un solo archivo, conserva el límite de memoria.

```sh
node --max-old-space-size=512 --test tests/menu-order.test.js
```

Compara elementos del DOM con `assert.ok(a === b)` y evita `assert.equal(a, b)`. Sin `HOST_ROOT` se omiten las pruebas que requieren el proyecto principal (paso 9). Comprueba el formato con `npm run format:check` y corrígelo con `npm run format`.

## 8. Generar el paquete

```sh
npm run build
```

El paquete, la suma de comprobación y el manifiesto se generan en `dist/2fa-theme.zip`, `dist/2fa-theme.zip.sha256`, `dist/2fa-theme.json`, respectivamente. La lista de archivos, los tamaños y los hashes SHA-256 se calculan a partir de los bytes reales. Las mismas fuentes producen el mismo ZIP. Se incluye todo `src/`. Coloca fuentes e imágenes en `assets/` y sus licencias en `licenses/`. Se incluye `LICENSE` como `licenses/LICENSE.txt`.

## 9. Validar con el proyecto principal

Clona 2FA junto a la plantilla e instala sus dependencias.

```sh
git clone https://github.com/wuzf/2fa ../2fa
npm ci --prefix ../2fa
```

Comprueba el paquete con el importador de 2FA y ejecuta las pruebas con el script real de la aplicación.

```sh
HOST_ROOT=../2fa npm run test:host
HOST_ROOT=../2fa npm test
```

Windows PowerShell

```powershell
$env:HOST_ROOT = '../2fa'
npm run test:host
npm test
```

Si todo va bien, `test:host` muestra el ID del tema y `packageId` (hash del contenido).

## 10. Probar en tu instancia

Abre **Apariencia y temas → Importar tema** en tu instancia, elige `dist/2fa-theme.zip` e instala el tema. Revisa la vista previa con datos de ejemplo (válida cinco minutos), pulsa **Aplicar apariencia** y comprueba lo siguiente.

- Anchos de 320 / 390 / 768 / 1440, modos claro y oscuro, nombres largos y varios idiomas.
- Listas agrupadas y planas, todas las opciones de ordenación, búsqueda y filtro por servicio.
- Copia de los códigos actual y siguiente, copia de HOTP y verificación del contador.
- Menús de cuenta, todas las entradas de **Gestionar**, teclado y recuperación del foco al cerrar un diálogo.
- Guardar cambios, aviso de sincronización pendiente sin conexión, cerrar sesión y volver a entrar.
- Si algo falla, `https://your-domain/?safeMode=1` desactiva temporalmente el tema.

## 11. Publicación

- **Catálogo propio.** En un repositorio público de GitHub, coloca `catalog.json` en la raíz de `main` y el paquete en `themes/<id>/2fa-theme.zip`. Puedes generar el índice con `npm run catalog` del catálogo oficial. Para instalar el tema, añade `owner/repository` en **Apariencia y temas → Catálogos de temas**.
- **Catálogo oficial de la comunidad.** Sigue `CONTRIBUTING.md` de [wuzf/2fa-theme-mytheme](https://github.com/wuzf/2fa-theme-mytheme) y envía una PR con `2fa-theme.zip`, `theme.json`, `LICENSE` en `themes/<id>/`.

## 12. Actualizar el tema

Mantén `id`, incrementa `version` en `theme.config.js` (SemVer, `0.1.0` → `0.2.0`), vuelve a compilar e importa el paquete o actualízalo en el catálogo. El mismo ID reemplaza la versión instalada. Conserva `key` y el tipo de cada ajuste para mantener las preferencias. Añadir `capabilities` detiene las actualizaciones automáticas del tema.

## 13. Referencias

- [THEME_APP_SDK.md](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) explica el montaje, el formato, la instantánea y los métodos del SDK, los accesos a la aplicación y las comprobaciones previas a la publicación.
- [THEMES.md](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) cubre la instalación, los catálogos, las actualizaciones automáticas y el modo seguro.

## Licencia

La plantilla se distribuye bajo la licencia [MIT](../../LICENSE). Escribe tu nombre en `LICENSE` y guarda las licencias de fuentes, imágenes y otros recursos de terceros en `licenses/`.
