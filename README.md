# MotoStock Front

Página web del proyecto final MotoStock, desarrollada con HTML, CSS y JavaScript. Incluye registro e inicio de sesión, catálogo de repuestos, inventario administrativo y solicitudes de descuento de KM Verde. Los datos se consultan y actualizan mediante `fetch` a la API REST.

[API de MotoStock en GitHub](https://github.com/juandiazmaza-sys/motostock-api)

## Cómo ejecutar la página

1. Instala Node.js 22 o posterior.
2. Configura MySQL e inicia el back-end siguiendo el [README de la API](https://github.com/juandiazmaza-sys/motostock-api#readme). Puedes comprobar su conexión con MySQL en `http://localhost:3000/api/salud`.
3. Descarga o clona este repositorio. Abre otra terminal en la carpeta del front-end que contiene `package.json`.
4. Inicia el servidor de la página:

   ```powershell
   npm start
   ```

5. Deja las dos terminales abiertas y entra desde Chrome u otro navegador a [http://localhost:5500](http://localhost:5500).

El servidor de la página usa los módulos incluidos en Node.js. Abre el sitio desde la dirección HTTP para que el navegador cargue correctamente los módulos de JavaScript.

## Conexión con la API

La dirección del back-end se configura en `js/config.js`:

```javascript
export const API_URL = 'http://localhost:3000/api';
```

Si usas otro equipo o puerto, actualiza `API_URL`. Agrega también la dirección desde la que abres el front-end a `FRONT_ORIGINS` en el `.env` de la API y reinicia el back-end.

## Pantallas

| Archivo | Función |
| --- | --- |
| `index.html` | Registro e inicio de sesión |
| `cliente.html` | Catálogo de repuestos, búsqueda, filtros, detalle y carrito temporal |
| `app.html` | Administración del inventario y CRUD de repuestos |
| `km-verde.html` | Envío y consulta de solicitudes del cliente, y validación por el administrador |

## Cómo probar el proyecto

### Como cliente

1. Abre la página y selecciona **Crear cuenta**.
2. Registra tus datos e inicia sesión. Se abrirá el catálogo.
3. Busca un repuesto, consulta su detalle y agrégalo al carrito. Puedes cambiar la cantidad o quitarlo. El carrito se mantiene en memoria mientras la página está abierta.
4. Entra a **KM Verde**, selecciona el repuesto nuevo, describe la pieza usada e indica si la llevarás o enviarás al taller.
5. Envía la solicitud y revisa su estado en **Mis solicitudes**.

### Como administrador

1. Registra una segunda cuenta para conservar una cuenta de cliente con la que puedas probar el flujo completo.
2. En la carpeta del **back-end**, asigna el rol administrador al correo de esa segunda cuenta:

   ```powershell
   npm run admin -- tu-correo@ejemplo.com
   ```

3. Inicia sesión con la cuenta de administrador. Se abrirá `app.html`.
4. En **Inventario** puedes probar los seis endpoints del CRUD:

   | Acción en la página | Petición |
   | --- | --- |
   | Ver el inventario | `GET /repuestos` |
   | Pulsar **Ver** en un repuesto | `GET /repuestos/:id` |
   | Registrar un repuesto | `POST /repuestos` |
   | Editar un repuesto completo | `PUT /repuestos/:id` |
   | Cambiar sus existencias con **Stock** | `PATCH /repuestos/:id` |
   | Eliminarlo con confirmación | `DELETE /repuestos/:id` |

5. En **Validaciones KM Verde**, abre una solicitud pendiente. Registra la condición de la pieza, el resultado de la inspección y el descuento.
6. Vuelve a la cuenta del cliente. Si la solicitud fue aprobada, pulsa **Ver descuento y restante** para consultar el saldo calculado por la API.

Por ejemplo, un repuesto nuevo de **$85.000 COP** con un descuento aprobado de **$15.000 COP** deja **$70.000 COP por pagar**. Este flujo genera una cotización. El carrito es temporal y no procesa pagos.

## Organización del front-end

```text
index.html
app.html
cliente.html
km-verde.html
css/
  site.css
assets/
  img/
js/
  config.js
  sesion.js
  pages/
    auth.page.js
    repuestos.page.js
    cliente.page.js
    kmverde.page.js
    ui.js
  services/
    http.service.js
    auth.service.js
    repuestos.service.js
    kmverde.service.js
test/
server.js
```

- `js/config.js` contiene la URL de la API.
- `js/sesion.js` guarda, consulta y elimina el token JWT. El token es el único dato que la aplicación guarda en `localStorage`.
- `js/services/` reúne las peticiones de autenticación, repuestos y KM Verde. `http.service.js` utiliza `fetch` y agrega `Authorization: Bearer` con el token en las peticiones protegidas.
- `js/pages/` maneja los eventos y actualiza el DOM. Cuando la API devuelve errores de validación, cada mensaje aparece debajo de su campo.
- `server.js` sirve los archivos del front-end en el puerto 5500 por defecto.

## Pruebas

Desde la carpeta del front-end, instala las dependencias de prueba y ejecuta:

```powershell
npm ci
npm test
```

Las pruebas comprueban las peticiones a los seis endpoints del CRUD, el envío del token, el manejo de respuestas y los mensajes de error en el formulario. Estas pruebas del front-end simulan las respuestas de la API y pueden ejecutarse sin MySQL.