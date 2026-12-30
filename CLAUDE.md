# Web de Potencia tu Comunicación: notas para retomar

Sitio de Mara Benítez (Potencia tu Comunicación): capacitaciones, charlas, talleres y mentorías
en comunicación interna, liderazgo e Inteligencia Emocional Corporativa (Método Géminis).
Hablarle a Mara en español rioplatense (voseo), claro y sin tecnicismos.

## Cómo está armado y cómo se publica
- Página única: `index.html` (HTML + CSS + un poco de JS, sin frameworks). Imágenes en `images/`.
- Hosting: **GitHub Pages** desde la rama `main` del repo `editorContent/potencia-web`.
  Dominio `potenciatucomunicacion.com` (archivo `CNAME`), registrado en Namecheap.
  Lo que se sube a `main` queda online en ~1 minuto.
- Forma de trabajo acordada: cambios en la rama `mejoras-web-2027`, mostrar capturas
  (computadora 1366px y celular 390px, con Playwright) y **publicar en `main` solo con el OK de Mara**.
- El mail de contacto de la web es **hola@potenciatucomunicacion.com** (Private Email de Namecheap).
- Commits con autor `editorContent <editorContent@users.noreply.github.com>`.

## Estilo (le gusta y hay que mantenerlo: elegante, cálido, profesional)
- Paleta: chocolate `#5A4032`, fondo oscuro `#5E4D44`, terracota `#9B7B6B`, arena `#D9C8B8`,
  crema `#F4EEE8`, taupe `#A89282`, texto `#2B2623`.
- Tipografías: títulos Playfair Display, texto Montserrat.
- Botón principal sobre fondo oscuro: relleno crema (`.btn.claro-lleno`); sobre fondo claro: `.btn.lleno` chocolate.
- Antetítulos chicos en mayúsculas espaciadas (`.antetitulo`).
- Logo solo en el menú y en el pie (se sacó el logo repetido de cada sección).
- Logos de clientes: todos en **un solo color chocolate** con fondo transparente (`images/logos/`).
  Se recolorean con Python/PIL: el color pasa a `#5A4032` y la opacidad sale de la luminosidad del logo original.

## Secciones (en orden)
1. Menú fijo con botón «Agendá una reunión»; en celular, menú hamburguesa.
2. Hero: «Equipos que se comunican mejor, *rinden mejor.*» + botón a la agenda.
3. Qué hacemos.
4. Servicios (Capacitaciones, Charlas y Talleres, Mentorías), cada uno con link a la agenda.
5. Cómo implementamos (3 pasos) + «Quiero un diagnóstico para mi equipo».
6. **Capacitaciones 2027 · Próximamente**: 5 capacitaciones con seguimiento
   (Comunicación y Liderazgo / y Gestión de Conflictos / y Rotación de Equipos / y Estrés Laboral /
   Inteligencia Emocional Corporativa). Botón «Reservá un lugar para tu equipo» → formulario.
7. Números (5 países, +200 personas, +3.200 colaboradores, +13.600 seguidores).
8. Recomendaciones: 3 tarjetas (Jose Fornett, Lucas, Fidel Zambrano De Armas) con link a la captura original.
9. Clientes (10 logos) + Alianzas (Humand Partner Program, Doppler, Cámara Empresarial de Maldonado).
10. Programas online: Pack Liderazgo y Plan 41 Días = «Próximamente · Versión 2027 actualizada»;
    «Entrená tu mente, eliminá excusas» = USD 5. Los botones llevan al formulario con el motivo elegido.
11. Fundadora: «Hola, soy Mara» (foto nueva `images/mara.jpg`, 4:5, más chica, con marco fino;
    sin repetir el nombre debajo del título).
    Bio con su formación y bloque «Formación»: Licenciada en Comunicación (UCA), Posgrado en Inteligencia
    Emocional Corporativa (Universidad de Salamanca), Coach Empresarial (Universidad de Salamanca). Se sacó lo de Diario Business News.
12. Cierre: «¿Tu equipo tiene rotación, conflictos o líderes desbordados?» + agenda.
13. Contacto: mail escrito con botón «Copiar mail», botones (agenda, Instagram, LinkedIn) y **formulario**.
14. Pie con links y ©.

## Formulario de contacto
- Servicio: **Web3Forms** (`https://api.web3forms.com/submit`), Access Key en el campo oculto
  `access_key` del formulario. La clave no es secreta. Plan gratis: 250 consultas por mes.
  Formulario creado en el panel de Web3Forms con el nombre «Contacto web Potencia».
- Envía en segundo plano: muestra «¡Gracias!…» sin salir de la página. Asunto del mail:
  «Nueva consulta web: [motivo]». Si no responde en 15 s, muestra error con el mail escrito.
- Antispam: campo trampa `botcheck`. Si llega spam, sumar hCaptcha de Web3Forms.
- **Probado por Mara el 21/12/2026: funciona.** (Antes se probó FormSubmit y se descartó por lento e inestable.)
- Los links `mailto:` copian la dirección y muestran un aviso, porque en muchos teléfonos no abren nada.

## Decisiones de Mara
- **Sin precios** en la web por ahora (que pregunten). La única excepción es el programa de 7 días a USD 5.
- WhatsApp: **no** usar su número personal. El botón está oculto hasta tener el número nuevo de WhatsApp Business.
- Logo de Point: queda **afuera** (solo había una foto del cartel).
- Textos nuevos revisados y aprobados por Mara.

## Pendientes
1. **WhatsApp Business** (número nuevo): agregar botón en Contacto y botón flotante.
   Hay un comentario TODO en la sección Contacto con el formato `https://wa.me/NUMERO`.
2. **Link de pago del programa de 7 días** (Mercado Pago, Hotmart, etc.) para la compra automática.
   Hay un TODO en la tarjeta del programa.
3. **Lanzamiento de las 5 capacitaciones 2027**: descripción, fechas y precios de cada una.
4. Ideas sugeridas sin hacer: explicar en una línea qué es el Método Géminis;
   sumar cifras de resultados (empresas, talleres dictados).
