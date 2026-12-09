# Biblioteca digital

Una biblioteca personal en HTML: catálogo con búsqueda y filtros, fichas de lectura interactivas y enlaces a textos completos. No necesita servidor, base de datos ni dependencias.

## Estructura

```text
biblioteca/
├── index.html              # Portada y catálogo
├── catalogo.js             # Lista de libros (aquí se añaden las entradas)
├── assets/
│   ├── biblioteca.css      # Estilos de la portada
│   └── biblioteca.js       # Tema, búsqueda, filtros y render del catálogo
├── libros/
│   ├── mito-de-sisifo/     # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── el_mito_de_sisifo.pdf   # PDF publicado (autorizado por su titular)
│   ├── don-quijote/        # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── don_quijote.pdf        # PDF publicado (dominio público)
│   ├── bodas-de-sangre/    # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── bodas_de_sangre.pdf    # PDF publicado (dominio público)
│   ├── iliada/             # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── iliada.pdf             # PDF publicado (autorización de distribución)
│   ├── arte-de-la-guerra/  # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── el_arte_de_la_guerra.pdf  # PDF publicado (libre difusión)
│   ├── el-extranjero/      # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── el_extranjero.pdf       # PDF publicado (autorización del titular)
│   ├── crimen-y-castigo/   # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── crimen_y_castigo.pdf    # PDF publicado (dominio público)
│   ├── 1984/               # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── 1984.pdf               # PDF publicado (difusión autorizada)
│   ├── hermanos-karamazov/ # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── los_hermanos_karamazov.pdf  # PDF publicado (difusión autorizada)
│   ├── cien-anos-de-soledad/ # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── cien_anios_de_soledad.pdf   # PDF publicado (difusión autorizada)
│   ├── conde-de-montecristo/ # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── conde_de_montecristo.pdf    # PDF publicado (difusión autorizada)
│   ├── divina-comedia/     # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── divina_comedia.pdf         # PDF publicado (difusión autorizada)
│   ├── meditaciones/       # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── meditaciones.pdf           # PDF publicado (difusión autorizada)
│   ├── el-principe/        # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── principe.pdf               # PDF publicado (dominio público)
│   ├── hamlet/             # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── hamlet.pdf                 # PDF publicado (dominio público)
│   ├── romeo-y-julieta/    # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── romeo-y-julieta.pdf        # PDF publicado (dominio público)
│   ├── rimas-y-leyendas/  # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── rimas_y_leyendas.pdf      # PDF publicado (dominio público)
│   ├── la-casa-de-bernarda-alba/ # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── la_casa_de_bernarda_alba.pdf # PDF publicado (dominio público)
│   ├── el-coran/           # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── el_sagrado_coran.pdf    # PDF publicado (difusión autorizada)
│   ├── mindhunter/         # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── mindhunter.pdf          # PDF publicado (difusión autorizada)
│   ├── la-odisea/          # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── odisea.pdf              # PDF publicado (difusión autorizada)
│   ├── macbeth/            # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── macbeth.pdf             # PDF publicado (difusión autorizada)
│   ├── orgullo-y-prejuicio/ # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── orgullo_y_prejuicio.pdf # PDF publicado (difusión autorizada)
│   ├── cumbres-borrascosas/ # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── cumbres_borrascosas.pdf # PDF publicado (difusión autorizada)
│   ├── los-miserables/     # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── los_miserables.pdf      # PDF publicado (difusión autorizada)
│   ├── el-nino-con-el-pijama-de-rayas/ # Ficha: guía interactiva
│   │   ├── index.html
│   │   └── el_nino_con_el_pijama_de_rayas.pdf # PDF publicado (difusión autorizada)
│   └── _plantilla/         # Plantilla para fichas nuevas
│       └── index.html
└── README.md
```

## Derechos de los textos publicados

- *El mito de Sísifo*, de Albert Camus: PDF publicado con autorización confirmada de su titular.
- *Don Quijote de la Mancha*, de Miguel de Cervantes: dominio público; texto de Project Gutenberg (ebook n.º 2000).
- *Bodas de sangre*, de Federico García Lorca: dominio público en España; texto de Wikisource.
- *Rimas y leyendas*, de Gustavo Adolfo Bécquer: el autor murió en 1870, de modo que sus derechos económicos expiraron en España en 1951. El PDF procede de la transcripción de Wikisource de la edición de Fernando Fe (1885) y reúne 76 rimas y 19 leyendas; se respetan sus derechos morales de paternidad e integridad.
- *La Ilíada*, de Homero: PDF publicado con autorización de distribución confirmada por el usuario. No se considera automáticamente de dominio público; cualquier redistribución debe respetar esa autorización.
- *El arte de la guerra*, de Sun Tzu: clásico antiguo; el PDF publicado es la edición digital de la Biblioteca Virtual Omegalfa (enero de 2018), que declara expresamente «Texto de libre difusión».
- *El extranjero*, de Albert Camus: novela protegida por derechos de autor (Camus murió en 1960). El PDF se publica con autorización confirmada del titular de los derechos de distribución, igual que *El mito de Sísifo*.
- *Crimen y castigo*, de Fiódor Dostoyevski: novela de 1866 (el autor murió en 1881). El PDF usa la traducción anónima de 1951 difundida por Wikisource/Bibliotecas Virtuales; al ser anónima y haber transcurrido setenta años desde su publicación, es de dominio público en España y en la Unión Europea.
- *1984*, de George Orwell: la novela original (1949) es de dominio público en España y en la Unión Europea desde 2021. El PDF corresponde a la edición electrónica de philosophia.cl / Escuela de Filosofía Universidad ARCIS y usa la traducción de Rafael Vázquez Zamora (1911-1972), todavía protegida hasta 2042; se publica con autorización confirmada del usuario para su difusión en esta biblioteca.
- *Los hermanos Karamázov*, de Fiódor Dostoyevski: la novela original (1880) es de dominio público. El PDF procede de la edición electrónica de la Fundación Carlos Slim (PruebaT) y usa la traducción difundida en 2021 por Fernando Otero, Marta Sánchez‑Nieves y Marta Rebón (Editorial Alba). La portada del PDF prohíbe su distribución en medios ajenos a la fundación; se publica aquí con autorización confirmada del usuario para esta biblioteca.
- *Cien años de soledad*, de Gabriel García Márquez: novela publicada en 1967 y todavía protegida por derechos de autor en España y en la Unión Europea (el autor murió en 2014). El PDF procede de eBooket (creado en 2001, modificado en 2002) y no incluye licencia de redistribución; se publica aquí con autorización confirmada del usuario para esta biblioteca.
- *El conde de Montecristo*, de Alejandro Dumas: novela publicada en 1844 (el autor murió en 1870); la obra original es de dominio público en España desde 1941. El PDF procede de escolar.com y está editado por Ediciones La Cueva (creado en 2001), sin licencia de redistribución declarada; se publica aquí con autorización confirmada del usuario para esta biblioteca.
- *La Divina Comedia*, de Dante Alighieri: poema compuesto hacia 1321 (el autor murió ese año), de dominio público. El PDF usa la traducción en verso de Bartolomé Mitre (1821-1906), también de dominio público, en la edición definitiva de 1922 dirigida por Nicolás Besio Moreno (1879-1962); el prólogo y las notas de este último podrían estar protegidos hasta 2033. El archivo se publica aquí con autorización confirmada del usuario para esta biblioteca.
- *Meditaciones*, de Marco Aurelio: texto griego del siglo II, de dominio público. El PDF corresponde a la Biblioteca Clásica Gredos, 5: introducción de Carlos García Gual y traducción y notas de Ramón Bach Pellicer (Editorial Gredos, 1977; reimpresión de 2005), elementos todavía protegidos; se publica aquí con autorización confirmada del usuario para esta biblioteca.
- *El príncipe*, de Nicolás Maquiavelo: obra escrita en 1513 y publicada en 1532 (el autor murió en 1527), de dominio público. El PDF usa la traducción castellana de Antonio Zozaya (1859-1943), también de dominio público, y procede de la edición digital de la Imprenta Nacional de Costa Rica de 2019, que declara «Fuente: Wikisource»; por tanto puede difundirse sin autorización adicional.
- *Hamlet*, de William Shakespeare: tragedia publicada en 1602 (el autor murió en 1616), de dominio público. El PDF usa la traducción de Leandro Fernández de Moratín (1760-1828) para Casa Editorial Maucci y procede de Elejandría, que declara este libro electrónico libre de restricciones de derechos de autor en España; por tanto puede difundirse sin autorización adicional.
- *Romeo y Julieta*, de William Shakespeare: tragedia publicada en 1597 (el autor murió en 1616), de dominio público. El PDF usa la traducción de Marcelino Menéndez Pelayo (1856-1912), publicada en Barcelona en 1881, y procede de Elejandría, que declara este libro electrónico libre de restricciones de derechos de autor en España; por tanto puede difundirse sin autorización adicional.
- *La casa de Bernarda Alba*, de Federico García Lorca: drama escrito en 1936 (el autor murió ese año), de dominio público en España desde 2017. El PDF se tomó de un archivo local en `~/Descargas` (`la-casa-de-bernarda-alba.pdf`, 50 páginas), contiene solo los tres actos del texto —sin prólogo ni notas añadidas— y sus metadatos atribuyen la transcripción a Vicente Llop Díaz-Cano (2002). Al no incorporar material accesorio protegido, puede publicarse sin autorización adicional; se respetan los derechos morales de paternidad e integridad.
- *El Corán*: el texto coránico es antiguo, pero el PDF procede de `~/Descargas/el_sagrado_coran.pdf` (294 páginas) y usa la **versión castellana de Julio Cortés** (1912-1994) en la edición electrónica de la Biblioteca Islámica «Fátimah Az-Zahra» (San Salvador, 2005; revisada en 2012). Esa traducción sigue protegida en España y en la Unión Europea y el documento no incluye licencia de redistribución; se publica aquí únicamente con la autorización confirmada explícitamente por el usuario para esta biblioteca. Se conservan la atribución al traductor y a la editorial, y se respetan los derechos morales de paternidad e integridad.
- *Mindhunter. Cazador de mentes*, de John Douglas y Mark Olshaker: obra publicada en 1995 (*Mindhunter: Inside the FBI Elite Serial Crime Unit*), todavía protegida por derechos de autor. El PDF procede de `~/Descargas/Mindhunter. Cazador de mentes - John Douglas.pdf` (301 páginas) y corresponde a una edición electrónica con traducción de Ana Guelbenzu y preparación de Titivillus/Lectulandia (2018); no incluye licencia de redistribución. Se publica aquí únicamente con la autorización confirmada explícitamente por el usuario para esta biblioteca. Se conservan autores, título, traducción y atribución.
- *La Odisea*, de Homero: el poema es de dominio público, pero el PDF de 557 páginas procede de `~/Descargas/Odisea.pdf`, una edición digital de la Biblioteca Digital del ILCE (2013). Su aviso final indica: «Material autorizado sólo para consulta con fines educativos, culturales y no lucrativos, con la obligación de citar invariablemente como fuente de la información la expresión “Edición digital. Derechos Reservados. Biblioteca Digital © Instituto Latinoamericano de la Comunicación Educativa ILCE”». Se publica aquí únicamente con la autorización confirmada explícitamente por el usuario para esta biblioteca, conservando la fuente y la advertencia de uso educativo y no lucrativo.
- *Macbeth*, de William Shakespeare: el texto original está en dominio público, pero el PDF de 57 páginas procede de `~/Descargas/Willam Shakespeare  Macbeth.pdf`, una edición electrónica de 2019 generada con Calibre que no indica traductor, editorial ni licencia de redistribución. La traducción castellana no está identificada y no se presume libre; se publica aquí únicamente con la autorización confirmada explícitamente por el usuario para esta biblioteca. Se conserva la atribución a Shakespeare y se recomienda añadir el crédito de la traducción si se identifica.
- *Orgullo y prejuicio*, de Jane Austen: la novela original está en dominio público, pero el PDF de 260 páginas procede de `~/Descargas/orgullo_y_prejuicio.pdf`, una edición electrónica de 2020 generada con Calibre que no indica traductor, editorial ni licencia de redistribución. La traducción castellana no está identificada y no se presume libre; se publica aquí únicamente con la autorización confirmada explícitamente por el usuario para esta biblioteca. Se conserva la atribución a Austen y se recomienda añadir el crédito de la traducción si se identifica.
- *Cumbres borrascosas*, de Emily Brontë: la novela original está en dominio público, pero el PDF de 229 páginas procede de `~/Descargas/Charlotte Bronté Cumbres Borrascosas.pdf`, una edición electrónica de 2020 generada con Calibre que no indica traductor, editorial ni licencia de redistribución. El nombre del archivo de origen atribuye la obra por error a Charlotte Brontë; la portada y los metadatos la atribuyen a Emily Brontë. La traducción castellana no está identificada y no se presume libre; se publica aquí únicamente con la autorización confirmada explícitamente por el usuario para esta biblioteca. Se recomienda añadir el crédito de la traducción si se identifica.
- *Los miserables*, de Victor Hugo: la novela original está en dominio público, pero el PDF de 305 páginas procede de `~/Descargas/16.-Los-Miserables-Victor-Hugo.pdf`, un documento creado en 2001 y modificado en 2022 que no indica traductor, editorial ni licencia de redistribución. Conserva las cinco partes y el desenlace, pero con 185 divisiones frente a las 365 del original parece una versión abreviada o condensada. La traducción castellana no está identificada y no se presume libre; se publica aquí únicamente con la autorización confirmada explícitamente por el usuario para esta biblioteca. Se recomienda añadir el crédito de la traducción si se identifica.
- *El niño con el pijama de rayas*, de John Boyne: es una obra contemporánea protegida por derechos de autor. El PDF de 109 páginas procede de `~/Descargas/El-nino-con-el-pijama-de-rayas-John-Boyne.pdf`, una edición digital de 2015 generada con Calibre que no indica traductor, editorial ni licencia de redistribución y contiene marcas de Lectulandia. Se publica aquí únicamente con la autorización confirmada explícitamente por el usuario para esta biblioteca; conviene identificar la traducción y revisar los derechos antes de difundirlo fuera de este contexto.

Las guías interactivas son elaboraciones originales: contienen resúmenes propios, análisis y citas breves, no una copia de las obras.

## Cómo verla

Abre `index.html` con doble clic. Para publicarla en GitHub Pages: `Settings → Pages → Deploy from a branch → master / root` (rama por defecto del repositorio).

## Cómo añadir un libro

1. Copia `libros/_plantilla/` a `libros/nombre-del-libro/`.
2. Sustituye los marcadores `{{...}}` por los datos reales.
3. Añade un objeto en `catalogo.js` con: `id`, `titulo`, `autor`, `anio`, `genero`, `tipo`, `descripcion`, `resumen` (el que aparece en la tarjeta), `etiquetas`, `portada` (emoji), `color` (dos colores), `ruta`, `pdf` (URL o `""`), `pdfLabel` (texto del botón), `pdfNota` y `destacado`.
4. Si vas a publicar el PDF, añade una excepción para ese archivo en `.gitignore` (por defecto todos los PDF se ignoran).
5. Comprueba que la ficha abre y que aparece en el catálogo.
6. Antes de publicar un texto, confirma que es de dominio público o que tienes autorización de distribución, y anótalo aquí y en la sección «Derechos de los textos publicados».

Las fichas de *El mito de Sísifo*, *Don Quijote de la Mancha*, *Bodas de sangre*, *La Ilíada*, *El arte de la guerra*, *El extranjero*, *Crimen y castigo*, *1984*, *Los hermanos Karamázov*, *Cien años de soledad*, *El conde de Montecristo*, *La Divina Comedia*, *Meditaciones*, *El príncipe*, *Hamlet*, *Romeo y Julieta*, *Rimas y leyendas*, *La casa de Bernarda Alba*, *El Corán*, *Mindhunter. Cazador de mentes*, *La Odisea*, *Macbeth*, *Orgullo y prejuicio*, *Cumbres borrascosas*, *Los miserables* y *El niño con el pijama de rayas* son autosuficientes (CSS y JS incluidos), así que puedes copiar cualquiera como base si quieres una guía más elaborada.

## Publicar cambios

```bash
git add .
git commit -m "Añade un libro"
git push
```

## Página web

https://alcayasanchez.github.io/biblioteca/
