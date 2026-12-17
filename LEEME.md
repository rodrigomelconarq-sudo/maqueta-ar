# Maqueta en realidad aumentada

Web que muestra la maqueta del edificio en realidad aumentada sobre una lámina impresa.
Se abre desde el navegador del móvil (Safari en iPhone y Chrome en Android) sin instalar nada.

## Qué hay en la carpeta

| Archivo | Para qué sirve |
|---|---|
| `index.html` | El visor. Es la página que abre el QR. |
| `lamina.html` | La lámina A4 para imprimir: imagen marcador + QR + instrucciones. |
| `compilar.html` | Convierte tu imagen (plano, render, logo) en el marcador que reconoce el móvil. |
| `marcador/marcador.png` | La imagen que se imprime. Ahora hay una provisional. |
| `marcador/targets.mind` | La misma imagen preparada para el reconocimiento. Va siempre junto a `marcador.png`. |
| `modelo/edificio.glb` | Tu modelo 3D. Mientras no exista, se muestra un edificio provisional. |

## 1. Poner tu modelo 3D

1. Exporta el modelo en formato **GLB** (glTF binario):
   - **Rhino 7/8:** selecciona el modelo, `Archivo > Exportar selección`, tipo `glTF Binary (*.glb)`.
   - **SketchUp / Revit / ArchiCAD:** exporta a FBX u OBJ y conviértelo a GLB con Blender (`Archivo > Importar`, luego `Archivo > Exportar > glTF 2.0`, formato *glTF Binary*).
2. Llámalo `edificio.glb` y ponlo en la carpeta `modelo/`.
3. Que pese poco: **menos de 15 MB**. Quita mobiliario interior, tornillería y todo lo que no se vea desde fuera; los móviles van mejor con modelos sencillos.

El visor centra el modelo, lo escala solo y le añade un zócalo de maqueta. Los materiales y colores del GLB se respetan.

## 2. Ajustes del visor

Al principio del `<script>` de `index.html` hay un bloque `AJUSTES`:

- `titulo`, `subtitulo`: el texto que aparece arriba en el móvil.
- `tamano`: ancho de la maqueta respecto a la imagen impresa (0.9 = un poco más estrecha que la imagen).
- `giroInicial`: grados para orientar el edificio respecto a la lámina.
- `altura`: eleva la maqueta sobre la hoja.
- `zocalo`: `true` / `false` para la base de maqueta.
- `minCF`, `beta`: suavizado del seguimiento. Los valores por defecto (`0.001` y `1000`) siguen al móvil sin retraso y quitan el temblor cuando está quieto. Se pueden probar otros sin editar nada, añadiendo a la dirección `?minCF=0.001&beta=1000`.
- `estable`: estabilizador del temblor (por defecto `2`). `0` lo desactiva; más alto deja la maqueta más quieta a cambio de algo más de retraso. Se prueba sin editar con `?estable=3`.

## 3. Usar tu propia imagen como marcador

1. Abre `compilar.html` (cuando la web esté publicada: `https://TU-USUARIO.github.io/maqueta-ar/compilar.html`).
2. Arrastra tu imagen y pulsa **Crear marcador**. Te dice si la imagen es buena para el reconocimiento.
3. Se descargan `targets.mind` y `marcador.png`: ponlos en `marcador/` sustituyendo los actuales.

Las mejores imágenes tienen mucho detalle y contraste y formas que no se repitan: un plano con textos, cotas y mobiliario funciona muy bien. Evita fondos lisos, degradados y patrones repetidos.

## 4. Publicar en GitHub Pages (gratis)

La cámara del móvil solo funciona si la web está en una dirección `https://`, así que hay que publicarla:

1. Crea una cuenta en [github.com](https://github.com) si no la tienes.
2. Pulsa **New repository**, llámalo `maqueta-ar`, márcalo como **Public** y créalo.
3. En el repositorio, pulsa **uploading an existing file** y arrastra **todo el contenido** de esta carpeta (los archivos y las carpetas `marcador` y `modelo`). Pulsa **Commit changes**.
4. Ve a **Settings > Pages**. En *Branch* elige `main` y `/ (root)` y pulsa **Save**.
5. En uno o dos minutos la web estará en `https://TU-USUARIO.github.io/maqueta-ar/`.

Para cambiar algo después (otro modelo, otro marcador), sube el archivo nuevo de la misma forma y GitHub lo sustituye.

## 5. Imprimir la lámina

1. Abre `https://TU-USUARIO.github.io/maqueta-ar/lamina.html`. El QR ya apunta a tu web.
2. Cambia el título y el subtítulo si quieres y pulsa **Imprimir**.
3. Imprime **al 100 %** (sin «ajustar a página») y en **papel mate**: el brillo dificulta el reconocimiento.

## Consejos para la exposición

- Buena luz y sin reflejos sobre la lámina. Que esté plana (pegada a un cartón pluma o a la mesa).
- Los visitantes deben enfocar desde unos 30–60 cm, con la lámina entera en pantalla.
- Un dedo gira la maqueta, dos dedos la acercan o alejan, doble toque la deja como al principio.
- Comprueba que hay cobertura o Wi-Fi: la web descarga las librerías al abrirse.
- Para quien no pueda usar la cámara, la portada tiene **Ver en 3D sin cámara** (o `index.html?modo=3d`).
