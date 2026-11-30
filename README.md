# Jaime Burgos-García · Página académica

Página personal del Dr. Jaime Burgos-García, Profesor Titular de la Facultad de Ciencias Físico Matemáticas de la Universidad Autónoma de Coahuila. Reúne su investigación en mecánica celeste y en aprendizaje automático científico, sus publicaciones, docencia, tesis dirigidas, gestión académica, pláticas y una galería de fotos.

La página es bilingüe (español / inglés) y es un sitio estático: un solo `index.html` más una carpeta de imágenes. No necesita compilación ni dependencias.

*Personal academic website of Dr. Jaime Burgos-García (Universidad Autónoma de Coahuila). Bilingual (Spanish / English) static site: one `index.html` plus an image folder, with no build step.*

## Estructura

```
.
├── index.html      # toda la página: contenido, estilos y scripts
├── img/
│   ├── retrato.jpg         # foto de perfil
│   └── *.jpg               # fotos de la galería
└── README.md
```

## Publicar con GitHub Pages

1. Sube `index.html` y la carpeta `img/` a la raíz de la rama `main`.
2. En el repositorio, entra a **Settings → Pages**.
3. En *Source* elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
4. En uno o dos minutos la página queda en línea:
   - si el repositorio se llama `<usuario>.github.io`, en `https://<usuario>.github.io`;
   - si tiene otro nombre, en `https://<usuario>.github.io/<repositorio>`.

Para usar un dominio propio, agrégalo en la misma pantalla (**Custom domain**) y configura el DNS como indica la [documentación de GitHub Pages](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site).

## Ver la página en local

Abre `index.html` directamente en el navegador, o levanta un servidor sencillo desde la carpeta del repositorio:

```bash
python -m http.server 8000
# luego abre http://localhost:8000
```

## Cómo editar el contenido

Todo está en `index.html`.

### Textos bilingües

Cada texto aparece dos veces, una por idioma. Edita ambas versiones:

```html
<span class="es">Texto en español</span><span class="en">English text</span>
```

El botón **ES / EN** del menú muestra uno u otro. La página abre en el idioma del navegador del visitante y recuerda su elección.

### Listas (publicaciones, tesis, pláticas, etc.)

Las listas largas son arreglos al final del archivo, dentro de `<script>`. Para agregar un elemento basta con añadir una línea al arreglo correspondiente:

| Arreglo | Sección | Formato de cada línea |
|---|---|---|
| `lines` | Dinámica y mecánica celeste | `[ícono, título, descripción]` |
| `R` | Artículos de investigación | `[año, 'autores', 'título', 'revista, volumen, páginas', etiqueta, 'DOI']` |
| `N` | Artículos nacionales y de divulgación | igual que `R` |
| `T` | Tesis dirigidas | `[año, 'estudiante', 'título', codirección (1/0), aprendizaje automático (1/0)]` |
| `S` | Servicio y distinciones | `['año', texto]` |
| `K` | Pláticas (las 6 primeras se muestran; el resto queda en "Ver todas") | `['año', 'título', 'evento']` |
| `E` | Eventos organizados | `['año', texto]` |
| `G` | Galería | `['archivo-sin-extensión', tamaño, pie de foto, 'encuadre']` |

Los textos que cambian de idioma dentro de los arreglos usan la función `L('español', 'english')`. La etiqueta (`'en revisión'`, `'divulgación'`) y el DOI son opcionales: deja `''` si no aplican.

Ejemplo, nuevo artículo:

```js
[2027,'J. Burgos-García, A. Coautor','Título del artículo','Nombre completo de la revista 12, 1–20','','10.xxxx/xxxxx'],
```

### Fotos

- **Perfil:** reemplaza `img/retrato.jpg` por otra imagen vertical en proporción 4:5 (por ejemplo, 440 × 550 px).
- **Galería:** copia la foto a `img/` (JPG de hasta unos 1200 px de lado largo) y agrega una línea al arreglo `G`. El segundo campo define el tamaño de la tarjeta: `''` normal, `'w'` ancha, `'t'` alta. El último campo (`'50% 40%'`) ajusta qué parte de la foto se ve en la miniatura.

Antes de subir una foto, revisa que no aparezcan correos, contraseñas, pantallas con datos personales u otra información privada.

### Animación de la portada

La ilustración de la portada (marco rotatorio Sol–Júpiter con una órbita de herradura y una órbita de renacuajo alrededor de L₄, con Héctor y Skamandrios) se dibuja en el bloque `/* hero: co-orbital motion ... */` del script. Es una ilustración cualitativa, no una integración numérica.

## Tecnología

HTML, CSS y JavaScript sin librerías. La tipografía [Hanken Grotesk](https://fonts.google.com/specimen/Hanken+Grotesk) se carga desde Google Fonts. La página se adapta a celular y respeta el modo oscuro del sistema y la preferencia de reducir movimiento.

## Contacto

Dr. Jaime Burgos-García · jburgos@uadec.edu.mx
[ORCID](https://orcid.org/0000-0002-0379-9327) · [Google Scholar](https://scholar.google.com/citations?user=s17IBvsAAAAJ)

---

© Jaime Burgos-García. Textos y fotografías: todos los derechos reservados.
