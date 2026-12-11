# Reloj Pixel

Reloj Pixel es un temporizador de escritorio para Windows con un personaje flotante, avisos en español y una cuenta final configurable. Aquí se distribuye el instalador para Windows 11 x64; no requiere instalar .NET por separado.

## Descargar e instalar

1. Abre la [última versión en GitHub](https://github.com/rodolfolguin/reloj-pixel/releases/latest).
2. En **Assets**, descarga `RelojPixel-Setup-…-win-x64.exe` y `SHA256SUMS.txt`. Si quieres comprobar la integridad, ejecuta `Get-FileHash -Algorithm SHA256 .\RelojPixel-Setup-*-win-x64.exe` en PowerShell desde la carpeta de descarga y compara el hash del archivo que vas a abrir con el publicado.
3. El instalador se ejecuta para tu usuario y no requiere elevación. No tiene firma digital: Windows SmartScreen puede advertirte. No desactives ni eludas las protecciones de Windows. El checksum comprueba integridad, no identidad del editor.
4. Abre Reloj Pixel y configura la **Clave admin** en **Configuración general**. Luego inicia el reloj en **Administración**. Para probarlo por primera vez, deja seleccionado **Sólo avisar**.

## Así se ve Reloj Pixel

![Panel de Administración en modo oscuro, con tiempo y acción al terminar](assets/administracion.png)

| Predefinidos | Cuenta final |
| :---: | :---: |
| ![Perfiles Juego, Estudio y Uso libre](assets/predefinidos.png) | ![Últimos segundos y botones para dar una prórroga](assets/cuenta-final.png) |
| Elige o edita la duración de cada perfil. | El tiempo queda al centro y las prórrogas a un clic. |

## Mascota de ejemplo: Bip

![Bip en sus tres estados: Stand by cian, Aviso ámbar y Alerta coral](assets/bip.png)

[Descargar Bip (.pet)](https://github.com/rodolfolguin/reloj-pixel/releases/download/v0.1.5/bip.pet) · [Ver archivo en el repositorio](assets/bip.pet)

1. Guarda el archivo como `bip.pet` (si el navegador lo abre como texto, usa **Guardar enlace como**).
2. En Reloj Pixel, entra a **Personajes → Importar .pet** y elige el archivo.
3. Selecciona **Bip**. Verás su pose cian en reposo, la ámbar en un recordatorio y la coral en la cuenta final.

Bip es un ejemplo original de `.pet` v2 con tres imágenes PNG transparentes. No requiere conexión después de importarlo.

## Qué puedes hacer

- Guardar duraciones en Predefinidos y elegir un personaje integrado, o importar un `.pet` propio.
- Personalizar avisos por minutos y porcentaje, probar los sonidos y ajustar la cuenta final entre 5 y 300 segundos (60 por defecto).
- Ocultar el personaje sin pausar el reloj. **Mostrar avatar** lo recupera desde el panel o la bandeja.
- Consultar la versión y **Buscar actualizaciones** en **Acerca de**. Al iniciar, la app hace una consulta breve al repositorio oficial en GitHub; si no hay conexión, no interrumpe. El temporizador y los ajustes funcionan sin Internet. No hay telemetría ni descarga o instalación automática. Si hay una versión nueva, el enlace de la app abre su página en el navegador para que tú decidas.

## Clave y bloqueo: qué hacen y qué no

La **Clave admin** es local a Reloj Pixel. Autoriza acciones como pausar, cambiar el tiempo, prorrogar o finalizar una sesión. No es el PIN ni la contraseña de Windows, ni impide que alguien con acceso a la misma cuenta, al Administrador de tareas o al equipo cierre el programa. No es un control parental.

**Sólo avisar** es el modo predeterminado y no bloquea Windows. Si eliges y confirmas el otro modo antes de iniciar, la app puede solicitar el bloqueo de Windows cuando el tiempo se agote naturalmente; una solicitud no confirma que el bloqueo se haya aplicado. Para volver a entrar, se usan las credenciales normales de Windows. Finalizar manualmente no solicita bloqueo.

## Autor y plataformas

Rodolfo Olguín · [@rodolfolguin](https://github.com/rodolfolguin)

macOS está en desarrollo y no tiene una descarga disponible en este repositorio.
