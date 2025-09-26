# Italia: Historia, Cultura y Encanto
Este reto semanal consiste en desarrollar una página web informativa sobre Italia, aplicando diseño responsivo con Flexbox y Grid. El objetivo es consolidar el uso de estructuras semánticas, distribución visual adaptable y buenas prácticas de maquetación como parte del Bootcamp de Desarrollo Web Fullstack.

# Reto Semana 11
### Implementar una página web que incluya:
- Contenedor principal que ocupe toda la pantalla.
- Sección de navegación con menú horizontal alineado con Flexbox.
- Contenido principal dividido en tres columnas iguales mediante Grid.
- Cada columna contiene un tipo de contenido: texto, imagen y video.
- Menú hamburguesa funcional en pantallas menores a 768px.
- Diseño responsivo elegante y adaptable a distintos dispositivos.

# Tecnologías
- HTML5
- CSS
- JavaScript

# Estructura del Proyecto
```
retoSemana11/
├── index.html
├── README.md
└── assets/
    ├── css/
    │   └── main.css
    ├── img/
    │   └── mapaItalia.jpg
    └── js/
        └── hamburger.js
```
# Cómo usar
1. Abre el archivo index.html en tu navegador.
2. Navega por las secciones: historia, mapa e imágenes de Italia.
3. Interactúa con el menú hamburguesa en pantallas pequeñas.
4. Observa cómo el diseño se adapta automáticamente a distintos tamaños de pantalla.

# Ejemplo de contenido
```
<nav class="navbar">
  <button class="hamburger">&#9776;</button>
  <ul class="menu">
    <li><a href="#texto">Texto</a></li>
    <li><a href="#imagen">Imagen</a></li>
    <li><a href="#video">Video</a></li>
  </ul>
</nav>
<main class="content">
  <div id="texto" class="column column-texto">
    <h2>Italia: Historia, Cultura y Encanto</h2>
    <p>Italia es un país situado en el sur de Europa, conocido por su rica historia...</p>
  </div>
  <div id="imagen" class="column column-imagen">
    <h2>Mapa de Italia</h2>
    <img src="./assets/img/mapaItalia.jpg" alt="Mapa de Italia" width="100%" />
  </div>
  <div id="video" class="column column-video">
    <h2>Las Vistas de Italia</h2>
    <iframe src="https://www.youtube.com/embed/qDaLSX16VTM" allowfullscreen></iframe>
  </div>
</main>
```
# Resultado
La página presenta un diseño limpio y responsivo que combina contenido educativo con elementos visuales. El menú se adapta elegantemente a dispositivos móviles, y la distribución en tres columnas permite una experiencia clara y organizada.
----
<img width="1916" height="897" alt="image" src="https://github.com/user-attachments/assets/521de3ed-67dc-4325-a8e9-b55e392ec096" />
<img width="1041" height="912" alt="image" src="https://github.com/user-attachments/assets/09567912-1702-4177-884f-d6c958cd820d" />
<img width="1039" height="913" alt="image" src="https://github.com/user-attachments/assets/facda344-a4bf-4b42-addb-270cb4ed71ee" />


