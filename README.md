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

- Si pasados unos 60 segundos no encuentra la bici, lo indica en el botón de la bici y sigue buscando. Pulsa **Conectar bici** para elegirla a mano.
- La bici solo admite un móvil a la vez. Si otro móvil (o la app de Sportstech) está conectado, la bici no se anuncia a nadie: hay que desconectarla de ese otro aparato.
- **Hay que activar dos flags en Chrome** (según la documentación que he encontrado, están ocultos por defecto; si tu versión ya los trae activos, no hará falta). Escribe `chrome://flags` en la barra de direcciones de Chrome, busca y pon en **Enabled**: **Use the new permissions backend for Web Bluetooth** (`#enable-web-bluetooth-new-permissions-backend`) y **Experimental Web Platform features** (`#enable-experimental-web-platform-features`). Pulsa **Relaunch** y, después, elige la bici a mano una vez más: el permiso que diste antes de activar los flags no se guarda.
- Si los flags no están activos, la app lo avisa y solo se podrá conectar con el botón **Conectar bici** cada vez que abras la app.
- Si borras los datos de Chrome o los permisos del sitio, hay que volver a elegir la bici una vez.

## Pantalla

- **Izquierda:** velocidad. **Derecha:** distancia, calorías, tiempo (siempre de **hoy**), potencia y cadencia.
- **Calorías:** el anillo se llena hasta 30 kcal y la app dice cuántas faltan. Al llegar a 30 aparece **¡Conseguido!** (con una vibración) y sigue contando hacia 60, 90… en bloques de 30. Debajo queda marcado el último bloque conseguido.
- **Resumen que rota:** esta semana, este mes, total acumulado y mejor día. Cambia solo cada 5 s; un toque lo pasa a mano.
- **Semana:** L M X J V S D. Check verde = objetivo de 30 kcal cumplido (con 60 o más se muestra el número de bloques); arco = parcial.
- **Botón de la bici (abajo a la izquierda):** gris = sin conectar, ámbar = buscando/conectando, verde = conectada, rojo = desconectada o no la encuentra. Los avisos desaparecen solos al conectar.
- **⋯ Más:** elegir la bici a mano, desconectar, datos de prueba, borrar hoy, borrar todo.

## Datos guardados

La bici solo envía la distancia de su sesión actual y no envía calorías, así que la app guarda en el móvil lo de cada día y el total, y lo va sumando entre sesiones. Se guardan en Chrome de ese móvil: si borras los datos de Chrome se pierden. Si pedaleas con la app cerrada, esa distancia no se cuenta, salvo que la abras en menos de 30 minutos y la bici no haya reiniciado su contador. Los datos de prueba nunca se guardan.

## Notas

- **Calorías:** la bici no las envía en este paquete, así que se calculan igual que ella: unos 0,031 kcal por paso (los pasos salen de la cadencia), solo mientras pedaleas. A 55 pasos por minuto son unas 100 kcal por hora. Es una estimación para pedalear sentado. La rueda de dificultad no se transmite por Bluetooth y no influye en los números.
- **Pantalla siempre encendida:** la app pide al móvil que no se apague mientras está conectada.
- **Actualizar la app:** sube el archivo nuevo a GitHub con el mismo nombre. El móvil lo coge la siguiente vez que abra la app con internet.
- **iPhone:** Safari no admite Web Bluetooth. Haría falta otro navegador compatible (por ejemplo Bluefy).
