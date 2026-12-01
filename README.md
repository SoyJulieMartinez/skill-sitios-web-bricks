# Skill: Sitios web para WordPress + Bricks o Cloudflare

Skill para Claude creada por **Julie Martínez** ([@soyjuliemartinez](https://www.instagram.com/soyjuliemartinez)).

Con esta skill, Claude te arma sitios web, landings y one pages, y te los entrega listos para publicar de una de estas dos maneras:

- **WordPress + Bricks Builder** (si ya tenés hosting y dominio): te devuelve el código listo para **copiar y pegar** en un elemento **Code** de Bricks.
- **Cloudflare, gratis** (si todavía no compraste hosting ni dominio): te devuelve la carpeta del sitio lista para **arrastrar y publicar**.

Apenas le pidas un sitio, Claude te pregunta cuál de los dos caminos vas a usar. Si elegís Cloudflare, antes de diseñar te avisa qué se puede hacer y qué no.

## Qué hace

- Te pide el **brand kit** antes de empezar: cada sitio sale 100% personalizado, no genérico.
- **Landing o one page:** te da la página completa en un solo bloque.
- **Primero que nada, el hero:** en cada página revisa que el título principal y el texto de abajo digan de qué se trata y a quién le habla. Si vos le das los textos y no queda claro, te avisa y te propone otra versión.
- **Sitio con varias páginas:** te da por separado el header, el footer y el contenido de cada página. Cada uno se ve bien solo, así que podés revisarlos en la vista previa antes de pegarlos.
- Arma la página por **secciones de ancho completo**, con un **container de 1200 px** adentro y 1, 2 o 3 columnas.
- Usa tus textos **tal cual**. Si los escribe Claude, salen optimizados.
- Incluye todo lo de **SEO** (title, meta descripción, URL, palabras clave, títulos H1/H2/H3 bien ordenados) y **GEO** (para que ChatGPT, Gemini y Claude entiendan qué hace tu negocio y lo recomienden).
- Funciona bien en celular, tablet y compu.

## WordPress o Cloudflare: ¿cuál me conviene?

| | WordPress + Bricks | Cloudflare (gratis) |
|---|---|---|
| Costo | Hosting y dominio (pago anual) | Gratis |
| Tu dirección | tunegocio.com | tunegocio.tucuenta.workers.dev (o tunegocio.pages.dev) |
| Tipo de sitio | Cualquiera: one page, multipágina, blog | Ideal one page o landing; multipágina chico (4 o 5 páginas) |
| Editar textos | Desde el panel de WordPress | Le pedís el cambio a Claude y volvés a subir la carpeta |
| Tienda online | Sí, con WooCommerce | No: usá botones a WhatsApp, links de pago o Tiendanube |
| Blog | Sí, con editor | No hay editor: cada artículo es una página nueva |
| Formularios | Sí, con plugins | Por WhatsApp, email o formulario de Google |

Con Cloudflare podés arrancar hoy y, cuando compres un dominio, conectarlo al mismo sitio sin pagar hosting.

## Cómo publicar en Cloudflare

1. Creá una cuenta gratis en [cloudflare.com](https://www.cloudflare.com).
2. En el inicio, arrastrá la carpeta del sitio (o el `.zip`) que te dio Claude al recuadro **"Drop a folder, or a zip"** de "Enviar algo nuevo".
3. Ponele al proyecto el nombre de tu negocio, sin espacios, y publicá. En un minuto tenés tu sitio online.
4. **Para cambiar algo:** entrá al proyecto, tocá **Nueva implementación** y volvé a subir la carpeta completa.
5. **Opcional:** en la configuración de Workers & Pages podés cambiar el nombre de tu cuenta que aparece en la dirección por el de tu marca.
6. **Cuando compres tu dominio:** en el proyecto, andá a **Dominios** y conectá tu dominio personalizado.

> La página principal siempre tiene que llamarse `index.html`. Si no, el sitio no abre directo.

## Cómo instalarla en Claude

1. En esta página, hacé clic en el archivo **`sitios-web-wordpress-bricks.zip`**.
2. Tocá el botón de **descargar** (arriba a la derecha, el ícono de la flechita hacia abajo).
3. **No lo descomprimas.**
4. En Claude, andá a **Configuración → Capacidades** (o **Skills**) y subí ese ZIP.
5. Listo. Cuando le pidas a Claude un sitio web, una landing, una one page, un header o un footer, va a usar la skill.

> Si no ves la opción de skills, revisá que esté activada la ejecución de código en la misma pantalla de Configuración.

## Cómo usarla

Escribile a Claude algo como:

> Armame la landing de mi servicio de [tu servicio]. Te paso el brand kit y los textos.

Y pegá tu brand kit (colores, tipografías, logo) y tus textos.
