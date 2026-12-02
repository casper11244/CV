# Saúl Arzola Huerta — Portafolio

Sitio estático desarrollado con HTML5, CSS3 y JavaScript vanilla.

## Ejecutar localmente

Abre `index.html` en tu navegador. Para una experiencia más cómoda, puedes usar la extensión **Live Server** de Visual Studio Code.

## Publicar en Render

1. Sube el contenido de este repositorio a GitHub.
2. En Render selecciona **New + → Static Site**.
3. Conecta el repositorio `saul-arzola-portfolio`.
4. Configura:
   - **Build Command:** dejar vacío.
   - **Publish Directory:** `.`
5. Pulsa **Create Static Site**.

Cada `git push` a la rama conectada puede desplegar automáticamente una nueva versión.

## Fotografía

La portada tiene un espacio visual reservado para la fotografía. Cuando tengas la imagen:
1. Guarda una versión optimizada como `assets/images/saul-arzola.jpg`.
2. En `index.html`, sustituye el contenido de `.photo-placeholder` por:
   ```html
   <img src="assets/images/saul-arzola.jpg" alt="Fotografía profesional de Saúl Arzola Huerta">
   ```
3. Agrega a `css/styles.css`:
   ```css
   .photo-placeholder img {
     width: 100%;
     height: 100%;
     object-fit: cover;
     object-position: center;
   }
   ```

## Sobre la administración de fotografía

Esta primera entrega es un sitio estático. No incluye un panel de administración ni autenticación. No se debe colocar una contraseña en JavaScript del navegador: cualquier visitante podría inspeccionar el código. Para permitir que Saúl cambie la foto desde una sección privada en el sitio publicado, la siguiente fase debe integrar autenticación real y almacenamiento seguro (por ejemplo, Supabase Auth + Storage con políticas RLS).

## Personalización pendiente

- Añadir correo profesional y otros datos de contacto solo cuando se decida publicarlos.
- Revisar y enlazar repositorios específicos de GitHub para cada proyecto.
- Añadir capturas reales de los proyectos.
- Confirmar detalles técnicos de Moodle y del sistema de streaming.
- Añadir foto profesional cuando esté disponible.
- Revisar el texto y los niveles de dominio técnico antes de enviar a reclutadores.

## Nota de contenido

Los proyectos y habilidades se describen según la información proporcionada por Saúl. Los niveles técnicos no se presentan como avanzados cuando no se han confirmado. La experiencia laboral no incluye fechas de calendario porque todavía no se han proporcionado.
