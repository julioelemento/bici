# Bici display

Convierte un móvil Android viejo en la pantalla de tu Sportstech DFX70: velocidad, distancia, calorías, tiempo, potencia y cadencia. El móvil se conecta directamente a la bici por Bluetooth, sin la app de Sportstech y sin el PC.

## Archivos

- `index.html`: la app entera (pantalla y lectura de la bici).
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`: permiten instalarla como app.
- `sw.js`: la guarda en el móvil para que abra sin internet.

## Paso 1: publicar la página (solo una vez)

Web Bluetooth solo funciona en direcciones https, así que la carpeta tiene que estar en internet. Con GitHub Pages es gratis:

1. Crea una cuenta en github.com.
2. Pulsa **New repository**, llámalo `bici` y márcalo **Public**.
3. Pulsa **Add file → Upload files** y sube **todos los archivos de esta carpeta** (los 5, sin la carpeta). Confirma con **Commit changes**.
4. Ve a **Settings → Pages**, en *Branch* elige `main` y carpeta `/ (root)`, y guarda.
5. En uno o dos minutos aparece la dirección: `https://TU-USUARIO.github.io/bici/`.

La página es pública, pero solo contiene la app: no guarda ni envía datos tuyos. Alternativa sin cuenta de GitHub: arrastrar la carpeta a https://app.netlify.com/drop.

## Paso 2: instalarla en el móvil

1. Abre la dirección en **Chrome** (Android).
2. Menú ⋮ → **Instalar app** o **Añadir a pantalla de inicio**.
3. Se abrirá a pantalla completa y en horizontal, como una app más.

## Paso 3: usarla cada día

1. Cierra del todo la app de Sportstech y apaga el Bluetooth de otros aparatos cercanos (la bici solo admite una conexión).
2. Empieza a **pedalear**: la bici solo se deja ver cuando detecta movimiento.
3. Abre la app y pulsa **Conectar bici**. Elige `DFX70-xxxx` en la lista.
4. Pulsa **Pantalla completa**. Un toque sobre los datos muestra u oculta la barra de botones.

Si la conexión se corta, la app intenta reconectar sola. **Reiniciar** pone a cero distancia, tiempo y calorías. **Demo** enseña la pantalla con datos inventados.

## Conexión automática

La primera vez, pulsa **Conectar bici** y elige tu bici a mano. Chrome recuerda esa elección y, a partir de entonces, la app se conecta sola cada vez que la abres: espera a que la bici se despierte y conecta en cuanto empiezas a pedalear. Si la conexión se corta, también vuelve a conectar sola.

- Si pasados unos 60 segundos no encuentra la bici, lo avisa en la barra de estado y sigue buscando. Pulsa **Conectar bici** para elegirla a mano.
- La bici solo admite un móvil a la vez. Si otro móvil (o la app de Sportstech) está conectado, la bici no se anuncia a nadie: hay que desconectarla de ese otro aparato.
- **Hay que activar dos flags en Chrome** (según la documentación que he encontrado, están ocultos por defecto; si tu versión ya los trae activos, no hará falta). Escribe `chrome://flags` en la barra de direcciones de Chrome, busca y pon en **Enabled**: **Use the new permissions backend for Web Bluetooth** (`#enable-web-bluetooth-new-permissions-backend`) y **Experimental Web Platform features** (`#enable-experimental-web-platform-features`). Pulsa **Relaunch** y, después, elige la bici a mano una vez más: el permiso que diste antes de activar los flags no se guarda.
- Si los flags no están activos, la app lo avisa en la barra de estado y solo se podrá conectar con el botón **Conectar bici** cada vez que abras la app.
- Si borras los datos de Chrome o los permisos del sitio, hay que volver a elegir la bici una vez.

## Ver los datos en el PC (sin Bluetooth en el PC)

El móvil sigue siendo el único aparato conectado a la bici y envía los datos por internet al PC, que solo los muestra. Los datos van directamente de un navegador al otro (WebRTC, con la librería PeerJS); el servicio gratuito de PeerJS solo ayuda a que los dos aparatos se encuentren al empezar.

**Configurarlo (una sola vez):**
1. En el **móvil**, pulsa **Compartir**. Verás un código de 8 caracteres, por ejemplo `K7QM-2XPA`. Pulsa **Empezar a compartir**.
2. En el **PC**, abre la misma dirección de la página en Chrome o Edge, pulsa **Compartir**, escribe el código en la parte de «Este aparato solo muestra los datos» y pulsa **Ver datos**.
3. En el móvil, conecta la bici como siempre y pedalea. Los datos aparecen en el PC.

**Después:** el móvil recuerda que está compartiendo y el PC recuerda el código. Al abrir la página en cada aparato, se conectan solos. El botón **Compartir** indica cuántos aparatos están viendo los datos. Para dejarlo, pulsa **Compartir → Dejar de compartir** (móvil) o **Dejar de ver** (PC).

- En el PC puedes cambiar entre **Sesión, Hoy y Total** con el botón **Ver**. Los totales son los del móvil.
- Hace falta internet en los dos aparatos. Sin internet, el móvil sigue funcionando solo.
- La librería PeerJS se descarga de internet solo cuando usas Compartir; la app normal no depende de ella.
- Cualquiera que conozca el código podría ver tus datos de la bici (velocidad, distancia, potencia) mientras compartes. El código se genera al azar y no hay datos personales, pero no lo publiques.
- Si el PC no conecta nunca, puede ser un problema de red (algunos routers o redes de empresa bloquean este tipo de conexión) o del servicio gratuito de PeerJS, que no tiene garantías. En ese caso se necesitaría un servidor de apoyo propio.

## Totales: sesión, hoy y total

La bici solo envía la distancia de su sesión actual (se reinicia cuando ella quiere) y no envía calorías. Por eso la app guarda los totales en el móvil y los va sumando entre sesiones:

- **Sesión:** desde que abres la app (o pulsas Reiniciar).
- **Hoy:** todo lo de hoy, aunque cierres y abras la app. Se pone a cero al cambiar de día.
- **Total:** la suma de todos los días.

El botón **Ver** cambia entre las tres vistas y la etiqueta indica cuál estás viendo. **Reiniciar** pone a cero la vista actual (en Hoy y Total pide confirmación). El modo Demo nunca se guarda.

Los totales viven en Chrome de ese móvil: si borras los datos de Chrome o de la app, se pierden, y no se comparten con otros dispositivos. Si pedaleas con la app cerrada, esa distancia no se cuenta, salvo que la abras en menos de 30 minutos y la bici no haya reiniciado su contador.

## Notas

- **Calorías:** la bici no las envía en este paquete. Se estiman con la potencia (aprox. 1 kcal por cada kJ de trabajo), así que pueden diferir algo de las de la pantalla de la bici.
- **Pantalla siempre encendida:** la app pide al móvil que no se apague mientras está conectada.
- **Actualizar la app:** sube el archivo nuevo a GitHub con el mismo nombre. El móvil lo coge la siguiente vez que abra la app con internet.
- **iPhone:** Safari no admite Web Bluetooth. Haría falta otro navegador compatible (por ejemplo Bluefy).
- **PC:** para ver los datos no necesita Bluetooth (mira la sección «Ver los datos en el PC»). Si algún día quieres conectar la bici directamente al PC, sí hace falta un Bluetooth que funcione bien con ella.
