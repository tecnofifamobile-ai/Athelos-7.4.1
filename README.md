# Computer Applications 7.4.1 — Athelos Group

Extract the whole folder and open `index.html` in a browser. Keep `assets/` beside the HTML files. No server, account or installation is needed. This is a classroom project, not the corporate website. Nothing was deployed.

## Planning and content

- [Site map and seven wireframes](wireframes.md). A1 and A2 mark the animations.
- [Technology and AI questionnaire](questionnaire.pdf). The Contact page offers a local copy. Save the PDF before filling it in, or print it. There is no online submission. The separate email link opens a mail app.
- The English text is a short B2-level adaptation of the public [Home](https://athelosgroup.com/en/), [About](https://athelosgroup.com/en/about/), [Research](https://athelosgroup.com/en/research/), [Products](https://athelosgroup.com/en/products/), [Cognitia](https://athelosgroup.com/en/products/cognitia/), [Civic](https://athelosgroup.com/en/civic/), [Systems](https://athelosgroup.com/en/systems/) and [Contact](https://athelosgroup.com/en/contact/) pages. The examples about comparing tasks and reading forms illustrate the ideas. They are not reports of completed work. Cognitia is in development.

## Visual resources and tools

Files are stored locally in `assets/`. The photos illustrate topics, not Athelos staff, offices, users or equipment.

| File | Source and changes |
| --- | --- |
| `mark.svg` | [Athelos favicon](https://athelosgroup.com/favicon.svg), reused in the header and browser tab. |
| `geist.woff2` | [Geist Latin variable font](https://athelosgroup.com/_assets/geist-latin-wght-normal.BgDaEnEv.woff2), as used on the public site. [Font licence](assets/OFL.txt). |
| `research.svg`, `products.svg`, `civic.svg`, `systems.svg` | Online vector clip art from Lucide: [flask](https://github.com/lucide-icons/lucide/blob/main/icons/flask-conical.svg), [layers](https://github.com/lucide-icons/lucide/blob/main/icons/layers.svg), [landmark](https://github.com/lucide-icons/lucide/blob/main/icons/landmark.svg), [server](https://github.com/lucide-icons/lucide/blob/main/icons/server.svg). Edited SVG strokes from `currentColor` to `#0066ff` and from 2 to 1.6 units. [Licence](assets/lucide.txt). |
| `orbit.png`, `orbit.webp` | One original illustration, not two different graphics. Python and Pillow drew 132 elliptical outlines and reduced the image with a Lanczos filter. FFmpeg assembled 31 frames at 12 fps into an animated WebP with `libwebp_anim`, quality 77, one pass. |

## Rubric checklist

- [x] Seven linked pages. Each menu shows the current page. Home has a feature area and four cards. The other pages pair a photograph with an article.
- [x] Contrast: dark text on light backgrounds. Repetition: the same menu, typography and blue accents. Alignment: shared margins and columns. Proximity: each topic, icon and description sit together in one link.
- [x] More than seven distinct graphics, including online images and vector clip art. Image editing and animation tools are listed above.
- [x] A1: CSS text entrance. A2: short WebP animation on Home. Reduced motion uses a still image and disables the entrance.
- [x] Downloadable PDF, English text, site map and wireframes.
- [ ] Scanner: no original scan was supplied.
- [ ] Digital camera: no direct camera file was supplied. Downloaded photos count as online resources only.
- [ ] CD-ROM: no disc or files with a confirmed CD-ROM source were available.

If the teacher requires every source type, add a scan, an original camera photo and a permitted CD-ROM graphic. Record the creator, device or disc title, file name and edits before marking them complete.

## Checks

Chrome and Playwright: all seven pages at 320, 390, 768, 1024 and 1440 px, local images, navigation, active links, reduced motion and horizontal overflow. English spelling checked with pyspellchecker and manual review. No email was sent.

ReportLab created the one-page A4 PDF. PyMuPDF and Poppler were used to check the form and layout. Chrome may open the local PDF in its viewer instead of downloading it automatically. Use the viewer?s download button to save a copy.

# Fotografías de páginas interiores

Las seis fichas identifican fotos de libre uso según la [licencia de Unsplash](https://unsplash.com/license), no de dominio público. Las fotos son ilustrativas: no representan al equipo, al alumnado ni a la infraestructura de Athelos.

## Edición

En Pillow 13.0.0: se respetó la orientación EXIF, se convirtió a RGB y se aplicó un recorte centrado a 4:3 con remuestreo Lanczos a 1200 × 900 px. En las seis fotos se redujo la saturación un 6 %, se aumentó el contraste un 2 % y se enfrió levemente el color (rojo ×0,986 y azul ×1,008 + 1, limitado a 255). Exportación a JPEG progresivo optimizado, calidad 87. Se revisaron las seis exportaciones juntas en una hoja de contacto de 964 × 518 px generada en memoria.

### `assets/about.jpg`

- Autoría: Campaign Creators (`@campaign_creators`).
- Ficha: <https://unsplash.com/photos/woman-sitting-at-table-e6n7uoEnYbA>
- Descarga: <https://unsplash.com/photos/e6n7uoEnYbA/download?force=true&w=1800>
- URL final: <https://images.unsplash.com/photo-1538688423619-a81d3f23454b?ixlib=rb-4.1.0&q=85&fm=jpg&crop=entropy&cs=srgb&dl=campaign-creators-e6n7uoEnYbA-unsplash.jpg&w=1800>
- Alt: Four people around a table talking about work

### `assets/research.jpg`

- Autoría: Cht Gsml (`@karepesinde`).
- Ficha: <https://unsplash.com/photos/bar-and-pie-charts-on-a-document-q21XvpB7uQU>
- Descarga: <https://unsplash.com/photos/q21XvpB7uQU/download?force=true&w=1800>
- URL final: <https://images.unsplash.com/photo-1762427354251-f008b64dbc32?ixlib=rb-4.1.0&q=85&fm=jpg&crop=entropy&cs=srgb&dl=cht-gsml-q21XvpB7uQU-unsplash.jpg&w=1800>
- Alt: Bar and pie charts printed out on a sheet of paper

### `assets/products.jpg`

- Autoría: Yanhao Fang (`@alamanga`).
- Ficha: <https://unsplash.com/photos/a-person-studying-at-a-desk-with-books-QR-XQbUVC1s>
- Descarga: <https://unsplash.com/photos/QR-XQbUVC1s/download?force=true&w=1800>
- URL final: <https://images.unsplash.com/photo-1756032433560-56547efed550?ixlib=rb-4.1.0&q=85&fm=jpg&crop=entropy&cs=srgb&dl=yanhao-fang-QR-XQbUVC1s-unsplash.jpg&w=1800>
- Alt: A student writing at a desk in a library

### `assets/civic.jpg`

- Autoría: Kristijan Arsov (`@aarsoph`).
- Ficha: <https://unsplash.com/photos/a-large-building-with-a-statue-in-front-of-it-with-plaza-mayor-madrid-in-the-background-rH96m-z1TmI>
- Descarga: <https://unsplash.com/photos/rH96m-z1TmI/download?force=true&w=1800>
- URL final: <https://images.unsplash.com/photo-1658922184767-d5335cb2a9d2?ixlib=rb-4.1.0&q=85&fm=jpg&crop=entropy&cs=srgb&dl=kristijan-arsov-rH96m-z1TmI-unsplash.jpg&w=1800>
- Alt: People crossing a pedestrian area in Madrid

### `assets/systems.jpg`

- Autoría: imgix (`@imgix`).
- Ficha: <https://unsplash.com/photos/racks-in-server-klWUhr-wPJ8>
- Descarga: <https://unsplash.com/photos/klWUhr-wPJ8/download?force=true&w=1800>
- URL final: <https://images.unsplash.com/photo-1506399558188-acca6f8cbf41?ixlib=rb-4.1.0&q=85&fm=jpg&crop=entropy&cs=srgb&dl=imgix-klWUhr-wPJ8-unsplash.jpg&w=1800>
- Alt: Multiple racks of servers in a data centre

### `assets/contact.jpg`

- Autoría: Jakub Żerdzicki (`@jakubzerdzicki`).
- Ficha: <https://unsplash.com/photos/laptop-phone-and-notebook-on-a-wooden-desk-MCqZOgLkZVk>
- Descarga: <https://unsplash.com/photos/MCqZOgLkZVk/download?force=true&w=1800>
- URL final: <https://images.unsplash.com/photo-1759156771079-6fef5b8d66c9?ixlib=rb-4.1.0&q=85&fm=jpg&crop=entropy&cs=srgb&dl=jakub-zerdzicki-MCqZOgLkZVk-unsplash.jpg&w=1800>
- Alt: A laptop, phone, and notebook on a table
