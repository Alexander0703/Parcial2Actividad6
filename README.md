💼 Portafolio Personal — Alexander Ivanov
HTML5
CSS3
Responsive
Portfolio
Portafolio personal moderno con diseño oscuro y acentos rojos, ideal para mostrar habilidades, proyectos e información profesional.

Características
- Diseño moderno en tema oscuro con acentos rojos.
- Totalmente responsive (Mobile First).
- Navegación clara y secciones organizadas (Sobre mí, Proyectos, Contacto).
- Presentación profesional de proyectos con tarjetas y botones de acción.
- Efectos visuales: hover, transiciones suaves, sombras y gradientes.
- Enfoque en performance, accesibilidad y SEO básico.

Demo rápida y ejecución local
Clona el repositorio y ábrelo localmente:
git clone https://github.com/Alexander0703/Parcial2Actividad2.git
cd Parcial2Actividad2


Opciones para ver el proyecto:
- Abrir directamente:
- Abre index.html en tu navegador.
- Servir con servidor local (recomendado si usas fetch o rutas relativas):
- Con Python 3:
python -m http.server 8000
# Visita http://localhost:8000
- Con Node (http-server):
npx http-server
- Con PHP:
php -S localhost:8000



Estructura del proyecto
Parcial2Actividad6/
- index.html          # Página principal del portafolio
- style.css           # Estilos CSS (tema oscuro/rojo)
- logo.png            # Logo o foto de perfil
- README.md           # Este archivo



Secciones principales
Header
- Logo o foto, nombre y título profesional.
- Navegación a secciones clave.
Sobre mí
- Descripción breve y profesional.
- Tarjeta destacada con habilidades y datos de contacto.
Mis Proyectos
- Galería de proyectos con tarjetas: título, descripción, tecnologías y enlace.
- Botones de acción para ver demo o repositorio.
Mis Intereses
- Pequeña galería de hobbies o intereses personales (4 tarjetas).
Footer
- Datos de contacto, redes y créditos.

Paleta y estilo
- Fondo principal: #000000 / gradiente sutil (#0a0a0a → #1a1a1a).
- Acento: #dc3545 / #b91c1c (rojo carmesí).
- Texto: #ffffff (primario), #cccccc (secundario).
- Tarjetas: fondo oscuro contrastado, sombras y glow rojo sutil.
Variables CSS recomendadas:
:root{
  --bg: #0a0a0a;
  --card: #1a1a1a;
  --accent: #dc3545;
  --text: #ffffff;
  --muted: #cccccc;
}


Ejemplo de botón con hover:
.btn{
  background: linear-gradient(90deg, var(--accent), #b91c1c);
  color: var(--text);
  transition: transform .18s ease, box-shadow .18s ease;
}
.btn:hover{
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(220,53,69,.18);
}



Personalización rápida
- Cambiar nombre y descripción en index.html.
- Reemplazar logo.png por tu imagen (ideal relación 1:1).
- Actualizar sección de proyectos con nuevas tarjetas:
<div class="project-card">
  <h3>Nombre del Proyecto</h3>
  <p>Descripción corta</p>
  <a href="#" class="btn">Ver proyecto</a>
</div>


- Modificar colores en :root para adaptar la paleta.

Accesibilidad, performance y SEO
- Estructura semántica HTML5 y navegación por teclado.
- Contraste adecuado y tamaños de fuente legibles.
- Imágenes optimizadas y CSS modular para carga rápida.
- Meta tags básicos y jerarquía de títulos para SEO.

Próximas mejoras sugeridas
- Modo claro/oscuro toggle.
- Formulario de contacto funcional (con backend o servicio).
- Integración con API de GitHub para listar proyectos automáticamente.
- Filtros y búsqueda en la sección de proyectos.
- Página individual por proyecto y blog personal.

Contribuciones
- Haz fork del repositorio.
- Crea una rama: git checkout -b feature/nombre-feature.
- Haz commits claros: git commit -m "feat: descripción corta".
- Push y abre Pull Request.

Licencia y contacto
- Licencia: MIT — consulta el archivo LICENSE del repositorio.
- Repositorio: https://github.com/Alexander0703/Parcial2Actividad2.git
- Autor: Alexander Ivanov Ruiz Clemente
