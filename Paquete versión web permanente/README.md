# REPERTORIO MARIACHI GUADALAJARA — Paquete independiente

Esta es la app del Libro de Canciones del Mariachi Guadalajara, lista para
publicarla gratis por tu cuenta y usarla **sin internet y sin depender de
Muse**. Funciona igual que la versión del enlace: buscador de 751 canciones
en 6 libros (A-D, E, L, P-Z, Misa Violines, Misa Trompetas), visor de
partituras, pedal Bluetooth, setlists por evento, modo Escenario, favoritos
y panel "Libros sin internet". Además trae las 3 variantes con menú
desplegable "Instrumento" (Violines, Trompetas y Armonías: al cambiar de
variante cambian juntos la foto y el título de la portada y los libros que
usa; la titulación de Trompetas y Armonías se genera sola desde los PDF o
la carpeta que se elija para cada variante) y "Compartir partitura" y
"Recibir partitura" para mandar y recibir partituras por AirDrop.

## Qué hay en este paquete

- `index.html` — la app completa (esta misma página ES la app).
- `sw.js` — el service worker: guarda la app en el equipo para que abra
  sin internet. Vive en la raíz para que cubra toda la app.
- `manifest.json` — nombre, icono y modo a pantalla completa.
- `assets/` — lector de PDF (pdf.js), fuentes, imágenes de portada (violín,
  trompeta plateada y vihuela de las 3 variantes) e iconos de la trompeta.

## Qué NO viene en el paquete

Los **PDF de los libros no vienen incluidos** (son muy pesados). Siguen en
tu Google Drive y cada iPad los guarda dentro de la app desde el panel
"Libros sin internet" (ver paso 4). Sin los PDF guardados, la app abre y
busca, pero al tocar una canción te pedirá guardar su libro primero.

## 1. Publicarla gratis en GitHub Pages

1. Entra a [github.com](https://github.com) y crea una cuenta gratis (si no
   tienes). No necesitas instalar nada.
2. Arriba a la derecha, pulsa **+ → New repository**.
3. Nombre del repositorio: por ejemplo `repertorio-mariachi`.
   Déjalo en **Public** y pulsa **Create repository**.
4. En la página del repositorio pulsa **Add file → Upload files** y sube
   **todos los archivos de este paquete tal cual** (la carpeta `assets`
   incluida, con su estructura). Pulsa **Commit changes**.
5. Ve a **Settings → Pages** (en el menú de la izquierda).
6. En **Build and deployment → Source** elige **Deploy from a branch**,
   Branch: **main**, carpeta: **/(root)**. Pulsa **Save**.
7. Espera 1 o 2 minutos y recarga la página de Settings → Pages: ahí
   aparecerá tu dirección, algo así:

   `https://TU-USUARIO.github.io/repertorio-mariachi/`

   Esa es la dirección de tu app, tuya y gratis, para siempre mientras
   GitHub Pages sea gratuito.

> Si cambias el nombre del repositorio, cambia también la dirección.
> Cada vez que actualices archivos de la app, súbelos de nuevo al
> repositorio y la app se actualizará sola en los iPads al abrirla con
> internet (puede tardar un día en verse el cambio por la caché; para
> forzarlo, borra la caché del navegador o cambia el nombre de la caché
> `mg-app-ind-v2` en `sw.js` e `index.html`).

## 2. Ponerla en la pantalla de inicio del iPad

1. En el iPad, abre tu dirección en **Safari** con internet.
2. Espera a que cargue la portada (la primera vez guarda la app en el
   equipo; también puedes tocar el botón "Guardar la app en este equipo"
   dentro del panel "Libros sin internet").
3. Toca **Compartir → Agregar a Inicio**. Ponle el nombre
   **REPERTORIO MARIACHI GUADALAJARA** (el icono de la trompeta ya viene
   en el paquete).
4. Desde ese icono la app abre **a pantalla completa y sin internet**,
   sin la app de Muse y sin iniciar sesión. Repite esto en cada iPad.

## 3. Probar que funciona sin internet

1. Con internet, abre la app desde el icono y espera a la portada.
2. Activa el **modo avión** del iPad.
3. Cierra la app y vuélvela a abrir desde el icono: debe abrir igual y
   mostrar el aviso "Sin internet — estás usando lo guardado en este
   equipo".

## 4. Guardar los libros para usarlos sin internet (en cada iPad)

1. Con internet, abre la app y toca **"Guardar mis libros para usar sin
   internet"** (o el panel "Libros sin internet").
2. Elige **"Elegir carpeta con los libros"** o **"Elegir los PDF sueltos"**
   y selecciona tus PDF (los de Drive: LIBRO VERSION 1, Libro E, Libro L,
   Libro P-Z y LIBRO_MISA_VIOLINES).
3. Espera a que diga que cada libro quedó guardado. Eso se guarda **en ese
   iPad**; hay que repetirlo en cada iPad, y los PDF no se comparten entre
   iPads por la app: cada uno guarda los suyos.
4. Para Trompetas y Armonías: cambia a esa variante en el menú
   "Instrumento" y toca **"Elegir los libros de esta variante"** para
   elegir sus PDF o su carpeta; la app genera sola el índice y los títulos
   de esa variante desde esos archivos.
5. Ya sin internet, las canciones se abren desde los PDF guardados.

## 5. Si algo no funciona

- **La página no carga sin internet:** abre la app una vez con internet
  desde el icono de inicio (no desde un enlace viejo) y espera a la
  portada antes de quitar el internet.
- **Una canción dice que su libro no está guardado:** guarda ese libro
  en el panel "Libros sin internet" (paso 4).
- **La app se ve vieja tras una actualización:** abre con internet, espera
  unos segundos y recarga; el service worker actualiza la copia guardada.

## Uso personal

App de uso personal del Mariachi Guadalajara. No es para venderla ni
subirla a la tienda.
