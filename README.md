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
- **PC:** la misma página funciona en Chrome o Edge. Si Windows no conecta, el adaptador USB Bluetooth que vas a comprar debería resolverlo.
