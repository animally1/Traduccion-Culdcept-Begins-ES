# Instalación en Steam Deck y Linux

**Traducción al castellano de Culdcept BEGINS**  
Versión del parche: **1.2** (17-12-2026)  
Compatible con: **Culdcept BEGINS 1.2.0 (Steam, versión de Windows ejecutada con Proton)**

## Antes de empezar

- Necesitas tener el juego original instalado.
- Esta traducción es gratuita, no oficial y no incluye archivos del juego.
- No modifica el comportamiento del juego.

## Instalación en Steam Deck

> **Importante:** el instalador debe abrirse desde la terminal (Konsole). Sigue estos pasos.

1. Instala el juego desde Steam, ábrelo una vez y ciérralo. Cierra también cualquier descarga o actualización de Steam.
2. Cambia al **Modo Escritorio**: botón Steam → Energía → Cambiar a escritorio.
3. Descarga `Traduccion_Culdcept_BEGINS_ES_Linux.tar.gz` y extráelo (clic derecho → **Extraer aquí**). Se creará una carpeta con el instalador dentro.
4. Entra en esa carpeta, haz clic derecho el archivo Traduccion_Culdcept_BEGINS_ES_Linux, y elige **Abrir en terminal / konsole**.

      4.1. Como alternativa, puedes hacer clic derecho en un espacio vacío y elige **«Abrir terminal aquí»**. También puedes pulsar `F4` dentro de la carpeta. Se abrirá Konsole.
      4.2. En la terminal, escribe el siguiente comando y pulsa Enter:
         ```bash
         ./Traduccion_Culdcept_BEGINS_ES_Linux
         ```
         **Truco:** escribe `./Tra` y pulsa `Tab` para que el nombre se complete automáticamente. Para escribir en la Deck, puedes abrir el teclado en pantalla con `Steam + X`.
5. Se abrirá la ventana del instalador. Sigue los mensajes del Profesor Guntz y elige **«Instalar el mod»**.
6. El programa busca el juego automáticamente. Si no lo encuentra, pulsa **«Examinar…»** y elige la carpeta donde está instalado (la que se llama `Culdcept BEGINS`). Si lo tienes en la tarjeta SD, suele estar en una ruta parecida a:

   ```text
   /run/media/.../steamapps/common/Culdcept BEGINS
   ```
7. Pulsa **«Instalar»** y espera al mensaje **«¡Mod instalado correctamente!»**. En Steam Deck tarda algo más que en un PC; no cierres la ventana ni la terminal.
8. Cierra el instalador, vuelve al **Modo Juego** y abre el juego desde Steam.
9. Si el icono de «Cargando» se muestra en castellano, ¡todo debería estar bien!

Mientras el instalador está abierto, la terminal puede mostrar avisos que empiezan por `Fontconfig warning`. Son normales y no afectan a nada.

La música de fondo se puede silenciar con el altavoz de abajo a la izquierda; el volumen se cambia con la barra que hay a su lado.

## Si aparece «Permission denied»

En la misma terminal, escribe este comando, pulsa Enter y vuelve al paso 4.2:

```bash
chmod +x Traduccion_Culdcept_BEGINS_ES_Linux
```

## Otros sistemas Linux

También debería funcionar en otras distribuciones con Steam (incluidos Steam en Flatpak o Snap) con la versión de Windows del juego ejecutada mediante Proton, pero solo se ha probado en Steam Deck donde no ha dado problemas.

El instalador se abre del mismo modo, desde una terminal. No hace falta instalar Python ni ningún otro componente, ni utilizar `sudo`.

## Idioma del juego

> **Importante:** el castellano se muestra cuando el juego está configurado en **inglés**, que es el idioma con el que arranca por defecto. Si eliges japonés, chino o coreano desde el menú del juego, verás ese idioma.

## Cómo desinstalarla

Abre de nuevo el programa y elige **«Desinstalar el mod»**. El juego vuelve a su estado original. También puedes usar **«Verificar integridad de los archivos»** en Steam.

## Actualizaciones de Steam

Si el juego se actualiza, Steam puede restaurar los archivos originales y el juego volverá a verse en inglés. Si la actualización cambia la versión, el programa se negará a instalar (para no estropear nada) hasta que haya una nueva versión de la traducción.

## Recomendaciones

- No instales ni desinstales con el juego abierto.
- Juega sin conexión a ser posible. En las pruebas no ha habido problema jugando con conexión, pero no se puede garantizar que esto sea así siempre.

## Avisos

- Los rótulos **DRAW, LOSE, WIN, GAME SET** y **BATTLE / START!** se han dejado en inglés.
- El modo en línea funciona con normalidad: solo tú verás el juego en castellano.

## Comprobación del ejecutable

SHA-256 del ejecutable `Traduccion_Culdcept_BEGINS_ES_Linux`:

```text
667808849c8f77004fe7593a8f0f467763279c2bcacc9a7fd80f64b8a43f2686
```

Este hash corresponde al **ejecutable**, no al paquete comprimido `.tar.gz`.

## Si algo falla

El programa no cambia nada si detecta una versión distinta o archivos modificados. Si tienes problemas, desinstala la traducción y verifica la integridad de los archivos en Steam.

Si encuentras algún fallo en la traducción (gramática, sentido, textos extraños, etc.) o en el instalador, comunícalo indicando en qué pantalla aparece y qué texto muestra, o copia el mensaje de error:

- BlueSky: <https://bsky.app/profile/animally.bsky.social>
- Ko-fi: <https://ko-fi.com/danimally>

## Autoría y apoyo

Traducción e instalador desarrollados íntegramente por **nmaly / danimally**.

Es totalmente gratuita. Si te ha sido de utilidad, puedes dejar un pequeño donativo, sin ninguna obligación, en [Ko-fi](https://ko-fi.com/danimally).

---

Proyecto de aficionados, sin ánimo de lucro y sin afiliación con los desarrolladores ni con la editora del juego. Culdcept y Culdcept BEGINS, sus nombres, personajes e imágenes pertenecen a sus propietarios. Este parche solo funciona con una copia legítima del juego.
