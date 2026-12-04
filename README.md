# Pecuaria · web offline sincronizada con GitHub

App web para gestionar gallinas, vacas y ovejas. Funciona sin internet y
sincroniza los datos y las fotos con un repositorio privado de GitHub.

## Cómo funciona

- Todo se guarda primero en el teléfono (IndexedDB), así que se puede
  registrar todo sin señal.
- Al haber internet, la app sincroniza sola: al abrirla, 2–3 segundos
  después de cada cambio, al recuperar la señal y cada 3 minutos. También
  puedes tocar el indicador de estado en la parte de arriba.
- Datos: `datos.json` en el repo de datos. Fotos: carpeta `fotos/`.
- Cada registro guarda la hora de su último cambio. Si dos teléfonos
  cambian cosas distintas, se conservan ambos cambios. Si cambian el mismo
  registro, gana el cambio más reciente. Los borrados no "reviven".

## Instalación (una sola vez)

### 1. Repositorio de la app: `AppPecuaria` (público, con GitHub Pages)
1. Ya contiene todos los archivos de la web (`index.html`, `sw.js`,
   `manifest.webmanifest`, íconos y `favicon`).
2. Settings → Pages → Branch: `main` / carpeta `/ (root)` → Save.
3. La app queda en `https://andygu444.github.io/AppPecuaria/`.

Este repo es público y no contiene datos ni contraseñas.
**Nunca uses `AppPecuaria` como repositorio de datos**: cualquiera podría verlos.

### 2. Repositorio de datos (privado)
1. Crea otro repo **privado**, por ejemplo `pecuaria-datos`.
2. Márcalo con "Add a README file" para que tenga la rama `main`.
3. No subas nada más: la app crea `datos.json` y `fotos/` por su cuenta.

### 3. Token de acceso (fine-grained)
1. GitHub → Settings → Developer settings → Personal access tokens →
   **Fine-grained tokens** → Generate new token.
2. Repository access: **Only select repositories** → `pecuaria-datos`.
3. Permissions → Repository permissions → **Contents: Read and write**.
4. Elige una fecha de vencimiento y copia el token.

### 4. En cada teléfono
1. Abre `https://andygu444.github.io/AppPecuaria/`.
2. Instálala:
   - Android/Chrome: menú ⋮ → "Instalar aplicación".
   - iPhone/Safari: Compartir → "Agregar a inicio".
3. Elige el usuario → **Más → Conectar con GitHub** → llena usuario,
   `pecuaria-datos`, `main`, el token y un nombre para el teléfono.
4. Primer teléfono: si el repo está vacío, elige **Empezar vacío** (datos
   reales) o **Subir los datos actuales** (los de ejemplo).
   Los demás teléfonos: **Descargar**.

## Facturas
- Al registrar una venta se abre su factura: número consecutivo, fecha y hora,
  datos del cliente, método y estado del pago, monto en letras y sellos
  PAGADO / ANULADA.
- Los datos del negocio se configuran en **Más → Perfil de facturación**
  (nombre, cédula, teléfono, correo, dirección, SINPE Móvil, IVA y mensaje).
- **Enviar imagen** o **Enviar PDF**: en el teléfono abre el menú de compartir
  (elige WhatsApp y el chat del cliente). En PC descarga el archivo y abre el
  chat del cliente en WhatsApp Web para adjuntarlo.
- WhatsApp no permite que una página envíe mensajes sola; el envío siempre
  requiere un toque final en WhatsApp.
- Es un comprobante de venta interno; no sustituye la factura electrónica de
  Hacienda si el negocio está obligado a emitirla.

## Etiquetas para huevos
- En **Más → Gestión → Etiquetas para huevos** (o desde el panel de Gallinas).
- Fecha de empaque: hoy por defecto. Mejor antes de: se calcula con los días
  de vida útil (15 por defecto). Las dos se pueden cambiar.
- Todo es editable: nombre de la granja, títulos, tipo, cantidad, grado,
  leyenda, rótulos, línea extra, ícono (gallina, logo o imagen propia) y colores.
- Hoja: Carta, A4 u Oficio; de 1 a 30 etiquetas por hoja o filas × columnas a
  gusto; tamaño automático o fijo en cm; márgenes, espacio, bordes de corte y
  cantidad de hojas.
- **Imprimir** envía directo a la impresora a tamaño real. También se puede
  guardar en **PDF** (todas las hojas) o como **imagen**.
- Al imprimir, usa escala **100 %** (o "Tamaño real") y sin márgenes extra del
  navegador para que las medidas en cm sean exactas.
- La plantilla se guarda y se sincroniza con los demás dispositivos.

## Conteo diario, guía de salud y plan de ponedoras

> La guía de salud tiene ahora 22 enfermedades de gallinas, 22 de vacas y 19 de ovejas.
- **Conteo diario** (Más → Gestión, Inicio o el panel de Vacas/Ovejas): cuántos
  animales hay hoy en cada potrero contra los asignados; marca faltantes,
  guarda historial y permite mover animales de potrero. Si faltan animales,
  aparece una alerta en Inicio.
- **Guía de salud animal**: enfermedades comunes de gallinas, vacas y ovejas
  con síntomas, tratamiento y prevención; buscador y opción de guardarlas en
  las notas de enfermedades. Es información general: el veterinario define
  el producto y la dosis.
- **Plan de manejo de ponedoras**: de la pollita al descarte, semana a semana
  (vacunas, alimento, luz, metas de producción, descarte) y cómo reconocer una
  gallina vieja o que no pone. Con la fecha de nacimiento del lote, cada
  galpón muestra su semana y lo que le toca; Inicio avisa de vacunas y de
  postura por debajo de 70 %.

## Gestión de trabajadores

En **Más → Gestión → Gestión de trabajadores** cada trabajador tiene su propia sección, con su precio por hora.

- **⏱️ Horas**: día, horas y precio por hora. El monto se calcula solo (ej.: 5 h × ₡1 250 = ₡6 250) y se suma a lo que se le debe.
- **💵 Pago**: monto, forma de pago y nota. Se resta del saldo.
- **➖ Rebajo**: lo que se le da en especie o se le presta (ej.: botas nuevas ₡8 000). Se resta del saldo.
- **Saldo**: trabajado − pagado − rebajado. Puede quedar **negativo** cuando se le paga por adelantado: eso queda a favor de la finca y se rebaja de lo que trabaje después.
- **Vista por mes**: lo que venía del mes anterior (deuda o adelanto), lo trabajado, lo pagado, los rebajos, el saldo final y la lista de movimientos (se pueden editar o borrar).
- **Recordatorio**: los últimos 3 días del mes aparece en Inicio «Fin de mes: hay que pagarle ₡X a Juan». Si al empezar el mes quedó algo sin pagar, el aviso sigue los primeros 5 días.
- **Comprobante**: del mes completo o de un pago (botón 🧾), con el detalle, las notas, líneas de firma y «Hecho por RF». Se envía por WhatsApp como imagen o PDF, igual que las facturas.
- Lo ven los roles con permiso de **Reportes** (Administrador, Gerente y Contador).

## Íconos

La app trae **dos juegos de íconos guardados**, incrustados para que funcionen sin internet:

- **Lucide** (línea fina, licencia ISC, lucide.dev) — el que se usa ahora.
- **Phosphor duotone** (dos tonos, licencia MIT, phosphoricons.com) — guardado como opción 1.

Para cambiar de juego, en `index.html` busca `const SET_ICONOS = 'lucide';` y cámbialo por `'phosphor'` (o al revés). La gallina, la oveja y la vaca de Lucide están dibujadas a mano en el estilo de cada juego.

## Inicio por secciones

- **Pendientes y alertas** es un bloque desplegable. Cerrado muestra cuántas hay por sección y cuántas son urgentes; abierto las agrupa en Vacunas y tratamientos, Gallinas, Vacas, Ovejas, Inventario y Trabajadores (cada sección también se puede plegar).
- **Acciones rápidas** por secciones (Gallinas, Vacas, Ovejas, Trabajadores). Las que requieren atención llevan el signo ⚠ y una nota: «Falta hoy» si no se han registrado los huevos o el conteo del día, «Dosis vencida», «por entregar» o «Hay que pagar». Al registrarlo, el aviso se quita solo.

## Pollos de engorde

Nueva especie en **Animales → Pollos de engorde**, con lotes (galpones), bajas, pesajes, alimento, plan semanal, vacunas, enfermedades, inventario y etiquetas.

- **Lotes:** fecha de llegada de los pollitos (día 1), cuántos llegaron y días hasta la salida (42 por defecto; lo usual son 35 a 45). La app muestra el día del lote, cuántos días faltan para salir, los pollos vivos, la mortalidad y el peso esperado.
- **Alimento:** se anotan las compras y los conteos de sacos (46 kg por defecto). Con una tabla de consumo por edad y los pollos vivos, la app calcula cuánto comen hoy, para cuántos días alcanza, la fecha límite para comprar y cuántos sacos faltan para terminar los lotes.
- **Pesajes:** peso promedio de una muestra comparado con la meta de la edad.
- **Plan y vacunas:** referencia de Marek (incubadora), Newcastle + Bronquitis (días 7–10), Gumboro (días 14–18) y refuerzo opcional; temperatura y alimento de cada semana. «Marcar aplicada» la registra en Vacunas y tratamientos.
- **Avisos en Inicio:** vacuna que toca o atrasada, alimento para pocos días, mortalidad alta y salida próxima.
- **Etiquetas:** pendiente del diseño de la etiqueta del pollo empacado.

## Ventas divididas

La pestaña **Ventas** tiene tres partes: **Huevos** (pedidos de cartones de las gallinas ponedoras), **Pollos** (ventas de pollos de engorde) y **Clientes**. Una venta de pollos se cobra por kilo o por pollo, sale del lote elegido (no deja vender más pollos de los que hay) y genera la misma factura para WhatsApp, con la numeración compartida. Cuando se venden todos los pollos de un lote, el lote queda como vendido con su peso promedio. Los reportes suman las dos clases de ventas.

## Borrar datos y datos de prueba

En **Más → Sesión**:
- **Agregar datos de prueba**: agrega lotes de pollos, bajas, pesajes, alimento, vacunas, ventas y gastos de ejemplo sin borrar nada (quedan marcados como «de prueba»).
- **Borrar datos** (solo Administrador): se elige qué borrar (huevos, ventas, galpones, lotes de pollos, vacas, ovejas, inventario, gastos, trabajadores…) y si son todos los registros, solo los de un rango de fechas o solo los de prueba. Para confirmar hay que escribir **ELIMINAR**. Si el dispositivo está conectado a GitHub, el borrado llega también a los demás dispositivos.

## Registro rápido de huevos por galpón

En la lista de galpones, cada galpón tiene un botón naranja con un huevo (🥚+) junto a «huevos hoy». Al tocarlo se abre el registro de huevos con ese galpón y la fecha de hoy ya puestos; solo se escribe la cantidad.

## Inventario

Pestaña propia en la barra (Inicio · Animales · Ventas · **Inventario** · Reportes · Más). Muestra el inventario de gallinas, vacas y ovejas en secciones desplegables, con buscador y aviso de lo que está bajo el mínimo. Con **+** se agrega un producto y se elige para qué animales es; se guarda automáticamente en esa sección.

## Actualizar la app
Sube el nuevo `index.html` y cambia `VERSION` en `sw.js`
(por ejemplo `pecuaria-v2`). Así los teléfonos descargan la versión nueva.

## Seguridad
- El token queda guardado en el navegador de cada teléfono. Si pierdes un
  teléfono, borra ese token en GitHub (Settings → Developer settings) y
  crea uno nuevo para los demás.
- El token solo tiene acceso al repo de datos, nunca a tus otros repos.
- No hay contraseñas por usuario: los roles organizan las pantallas, pero
  quien tenga un teléfono conectado puede ver y editar todo.

## Límites
- Pensado para una persona registrando por día desde varios dispositivos.
- Las fotos se reducen a 1024 px (~100–200 KB). GitHub recomienda repos
  de menos de 1 GB, lo que equivale a varios miles de fotos.
- El historial de commits del repo de datos sirve como respaldo: cada
  sincronización queda registrada con el nombre del dispositivo.
