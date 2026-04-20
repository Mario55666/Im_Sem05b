# El Destino del Mensaje Fotográfico
### Actividad interactiva · Semiótica de la Imagen · UTP 2026-I

> **Autor:** Mario Quiroz M. · `c12139@utp.edu.pe`  
> **Curso:** Semiótica de la Imagen  
> **Institución:** Universidad Tecnológica del Perú (UTP)  
> **Período:** 2026-I  
> **Versión:** 1.0 · Abril 2026  
> **Diseño instruccional:** d3magindesign  

---

## Descripción

**El Destino del Mensaje Fotográfico** es una actividad interactiva de aprendizaje diseñada como aplicación web progresiva (PWA) de un solo archivo HTML autocontenido. A través del análisis semiótico de la fotografía histórica del asesinato de Lee Harvey Oswald por Jack Ruby (Dallas, 24 de noviembre de 1963), los estudiantes exploran el concepto de **Destino** en semiótica: el punto final del recorrido del mensaje, donde el significado se construye según el conocimiento previo, los valores y las teorías del receptor.

La actividad integra siete pantallas secuenciales, preguntas abiertas y cerradas, un cuadro semiótico de la verdad y el cuadrado semiótico de Greimas interactivo, junto con exportación de resultados en PDF y CSV.

---

## Fundamento teórico

El interactivo se apoya en tres pilares teóricos:

- **Roland Barthes** — La fotografía como mensaje con niveles denotativo y connotativo; la lectura de la imagen como acto histórico condicionado por el saber del espectador.
- **Algirdas Julien Greimas** — El cuadrado semiótico como estructura de relaciones (contrariedad, contradicción y complementariedad) que organiza el sentido.
- **Tema 12 · Destino del mensaje** — El mensaje puede alterarse durante su recorrido por ambigüedades, errores de transmisión o por la valoración del receptor; el significado no es unívoco ni cerrado.

---

## Estructura pedagógica

| Pantalla | Contenido | Tipo de pregunta |
|----------|-----------|-----------------|
| **1** | Registro del equipo y objetivo | Formulario de texto |
| **2** | Impacto visual inicial — lectura emocional directa | Abierta |
| **3** | Dos lecturas opuestas: versión oficial vs. teoría conspiratoria | 2 cerradas (Q1, Q2) |
| **4** | El problema del Destino en semiótica + cuadro semiótico de la verdad | 1 cerrada (Q3) |
| **5** | Reflexión contemporánea — fake news y sesgos digitales | Abierta |
| **6** | Cuadrado semiótico de Greimas (SVG interactivo) + 10 preguntas | 6 cerradas + 4 abiertas |
| **7** | Cierre, síntesis del recorrido y acciones de exportación | — |

### Preguntas cerradas

Las preguntas cerradas de selección única incluyen retroalimentación inmediata. Si el estudiante responde de forma incorrecta, puede **intentar de nuevo** sin límite de intentos; el sistema registra la cantidad de intentos necesarios para llegar a la respuesta correcta, dato que se incluye en el reporte final.

### Cuadrado semiótico de Greimas (Pantalla 6)

El diagrama SVG es completamente interactivo: al tocar cada vértice (`es`, `parece`, `no es`, `no parece`) o cada valor veridictorio (`VERDAD`, `MENTIRA`, `SECRETO`, `FALSEDAD`), se activa un panel informativo con la definición, el ejemplo aplicado al caso Oswald y el resaltado visual de las relaciones involucradas.

---

## Características técnicas

- **Un solo archivo HTML** — sin dependencias externas de datos; imágenes embebidas en base64.
- **PWA (Progressive Web App)** — Service Worker con caché offline, instalable en escritorio y móvil.
- **Accesibilidad WCAG AA** — navegación completa por teclado, `aria-live`, `aria-label`, contraste verificado, `prefers-reduced-motion`.
- **Responsive** — optimizado para dispositivos desde 375 px (móvil) hasta 1280 px+ (escritorio).
- **Sin almacenamiento persistente** — las respuestas se gestionan en memoria (`state` en JavaScript); no se usa `localStorage` ni `sessionStorage`.
- **Exportación dual** — reporte en PDF (impresión del navegador) y archivo CSV compatible con Excel (UTF-8 BOM).
- **Envío al docente** — botón que genera un `mailto:` con el resumen de respuestas e indicadores.

---

## Cómo usar el archivo

### Opción A — Apertura directa (sin PWA offline)

Abrir `destino-mf-pwa-final.html` con doble clic desde el explorador de archivos. El interactivo funciona completamente, pero el Service Worker no se registra (requiere HTTPS o localhost).

### Opción B — Servidor local (PWA completa)

Requiere Python instalado. Desde la carpeta donde está el archivo:

```bash
python -m http.server 8000
```

Abrir en el navegador: `http://localhost:8000`

El Service Worker se registra, el modo offline queda activo y el archivo puede instalarse como app.

### Opción C — Publicación en línea (recomendado para clase)

Subir el archivo a cualquiera de estas plataformas gratuitas:

| Plataforma | Pasos | URL resultante |
|------------|-------|----------------|
| **Netlify Drop** | Arrastrar el HTML a [app.netlify.com/drop](https://app.netlify.com/drop) | `https://nombre-aleatorio.netlify.app` |
| **GitHub Pages** | Subir al repositorio → Settings → Pages → Deploy from branch | `https://usuario.github.io/repo/` |
| **Google Drive** | Subir el archivo → Compartir → "Cualquier persona con el enlace puede ver" | Enlace directo al archivo |

### Instalación como app (PWA)

- **Escritorio (Chrome / Edge):** buscar el ícono **⊕** en la barra de URL → "Instalar".
- **Android (Chrome):** menú ⋮ → "Añadir a pantalla de inicio".
- **iOS (Safari):** botón compartir → "Añadir a pantalla de inicio".

---

## Navegadores compatibles

| Navegador | Versión mínima | PWA | Notas |
|-----------|---------------|-----|-------|
| Chrome | 90+ | ✅ | Recomendado |
| Edge | 90+ | ✅ | Recomendado |
| Safari | 15.4+ | ✅ | iOS requiere Safari para instalar |
| Firefox | 90+ | ⚠️ | Funciona; instalación PWA limitada |
| Samsung Internet | 14+ | ✅ | — |

---

## Flujo de datos y privacidad

Todas las respuestas se almacenan **exclusivamente en memoria del navegador** durante la sesión activa. Al cerrar o recargar la pestaña, los datos se eliminan. No se envían datos a ningún servidor externo. El botón **Enviar al docente** abre el cliente de correo local del dispositivo con un resumen pre-redactado; el envío efectivo depende del estudiante.

---

## Acciones de la pantalla final

| Botón | Función |
|-------|---------|
| **Enviar al docente** | Abre `mailto:c12139@utp.edu.pe` con el reporte completo en el cuerpo del correo |
| **Descargar PDF** | Activa `window.print()` para guardar o imprimir el reporte con estilos optimizados |
| **Descargar CSV** | Genera y descarga un archivo `.csv` con todas las respuestas e indicadores |
| **Reiniciar** | Borra todas las respuestas en memoria y regresa a la Pantalla 1 (pide confirmación) |

---

## Indicadores del reporte

El CSV y el reporte PDF incluyen los siguientes indicadores de desempeño por equipo:

- Nombre del equipo y sección
- Respuestas completas a las 9 preguntas cerradas con resultado (correcto / incorrecto)
- **Número de intentos** por cada pregunta cerrada (Q1, Q2, Q3, G1–G6)
- Texto completo de las 5 respuestas abiertas
- Total de preguntas cerradas correctas (sobre 9)
- Total de preguntas Greimas respondidas (sobre 10)
- Fecha y hora de exportación

---

## Créditos y licencia

Diseño instruccional, desarrollo front-end y diseño de experiencia de usuario: **Mario Quiroz M.** — d3magindesign  
Uso exclusivo para fines académicos en el marco del curso **Semiótica de la Imagen**, Universidad Tecnológica del Perú, 2026-I.  
Prohibida la redistribución comercial sin autorización expresa del autor.

---

*Semiótica de la Imagen · UTP 2026-I · d3magindesign*
