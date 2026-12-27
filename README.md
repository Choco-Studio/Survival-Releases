# Survival para Windows

Canal oficial de descargas de Choco Studio para Windows 10 y 11 de 64 bits.

## Instalar y jugar

1. **[Descarga el instalador de la última versión estable](https://github.com/Choco-Studio/Survival-Releases/releases/latest/download/Survival-Windows-x64.exe)** desde la [página de versiones](https://github.com/Choco-Studio/Survival-Releases/releases).
2. Cierra el juego, abre el instalador y sigue el asistente en tu cuenta de Windows.
3. En el menú Inicio abre **Jugar nivel 1** o **Probar Smiler**. Este último acceso inicia la prueba con dos linternas. Puedes mirar con el ratón antes de moverte. Pulsa **L** para usar la linterna.

Si usabas el instalador EXE 0.1.0 o 0.1.1, instala la versión con actualizador una vez. Si jugabas desde un ZIP, utiliza los nuevos accesos del menú Inicio en adelante.

## Actualizaciones

La instalación mediante EXE a partir de la versión 0.1.3 comprueba si hay una versión estable más reciente al jugar. Descarga la actualización en segundo plano y la instala al cerrar el juego. No necesitas una cuenta de GitHub. Sin conexión puedes seguir jugando.

En Inicio, **Actualizaciones automáticas** permite activar o desactivar esta función. **Buscar actualizaciones de Survival** comprueba si hay otra versión disponible. Tenéis que instalar el juego en cada equipo una vez. Si se publica una actualización durante una partida, esperad a que termine la instalación antes de volver a jugar.

El actualizador verifica la firma del manifiesto y comprueba el tamaño y el SHA-256 del instalador antes de abrirlo. Los archivos `.json` y `.sig` son para el actualizador. Para instalar por primera vez solo necesitas el archivo `.exe`. La firma del manifiesto es independiente de la firma de editor que muestra Windows.

Se distribuyen versiones estables del juego. Los cambios de código y las versiones preliminares quedan fuera de la actualización automática.

## Si no arranca

Usa los accesos del menú Inicio para que se aplique la configuración gráfica incluida. Si DirectX 12 falla y tu tarjeta admite Vulkan, prueba **Probar Smiler con Vulkan**. En **Diagnostico de Survival** puedes consultar el registro local del último arranque.
