---
layout: single
title: "Academia y Divulgación"
permalink: /academia/
classes: wide
---

<style>
  .academia-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
    gap: 1.5rem;
    margin: 1.5rem 0 3rem;
  }

  .divulgacion-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
    gap: 1.75rem;
    margin: 1.5rem 0 3rem;
  }

  .academia-card {
    background: #ffffff;
    border: 1px solid #e5e7eb;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
    display: flex;
    flex-direction: column;
  }

  .academia-card-img {
    background: #f3f4f6;
    padding: 0.75rem;
    border-bottom: 1px solid #e5e7eb;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .academia-card-img img {
    width: 100%;
    height: 210px;
    object-fit: contain;
    margin: 0 !important;
    display: block;
  }

  .divulgacion-card-img {
    background: #f3f4f6;
    padding: 0.5rem;
    border-bottom: 1px solid #e5e7eb;
    display: flex;
    align-items: center;
    justify-content: center;
    height: 300px;
  }

  .divulgacion-card-img a {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 100%;
    height: 100%;
  }

  .divulgacion-card-img img {
    max-width: 100%;
    max-height: 100%;
    width: auto;
    height: auto;
    object-fit: contain;
    border-radius: 6px;
    margin: 0 !important;
    display: block;
  }

  .academia-card-body {
    padding: 1.25rem 1.4rem;
    display: flex;
    flex-direction: column;
    flex-grow: 1;
  }

  .academia-badge {
    display: inline-block;
    font-size: 0.72rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.04em;
    padding: 0.25rem 0.65rem;
    border-radius: 999px;
    margin-bottom: 0.7rem;
    width: fit-content;
  }

  .badge-tfm { background: #e0f2fe; color: #075985; }
  .badge-tfg { background: #ecfccb; color: #3f6212; }
  .badge-evento { background: #ede9fe; color: #5b21b6; }
  .badge-school { background: #fef3c7; color: #92400e; }
  .badge-visita { background: #fee2e2; color: #991b1b; }
  .badge-ieee { background: #dbeafe; color: #1e40af; }

  .academia-card h3 {
    margin: 0 0 0.65rem !important;
    font-size: 1.05rem;
    line-height: 1.35;
  }

  .academia-card p {
    font-size: 0.9rem;
    color: #4b5563;
    margin-bottom: 1rem;
    flex-grow: 1;
  }

  .academia-meta {
    font-size: 0.82rem;
    color: #1f2937;
    border-top: 1px solid #e5e7eb;
    padding-top: 0.75rem;
    line-height: 1.5;
  }

  .academia-link {
    display: inline-block;
    margin-top: 0.6rem;
    font-size: 0.85rem;
    font-weight: 600;
    color: #005b96;
    text-decoration: none;
  }

  .academia-link:hover {
    text-decoration: underline;
  }
</style>

## Trabajos Académicos (TFG y TFM)

Investigación y desarrollos realizados por estudiantes de la **Escuela Técnica Superior de Ingenieros Industriales (ETSII – UPM)** dentro del proyecto RASTREO.

<div class="academia-grid">

  <article class="academia-card">
    <div class="academia-card-img">
      <a href="{{ '/assets/img/TFM_1.png' | relative_url }}" target="_blank">
        <img src="{{ '/assets/img/TFM_1.png' | relative_url }}" alt="Portada TFM Jose Carlos Rodriguez Yarahuaman">
      </a>
    </div>
    <div class="academia-card-body">
      <span class="academia-badge badge-tfm">TFM · Septiembre 2026</span>
      <h3>Aprendizaje por refuerzo aplicado a locomoción y manipulación diestra bimanual de un robot humanoide para tareas de búsqueda y rescate</h3>
      <p>
        Aplica técnicas de aprendizaje por refuerzo para dotar a un robot humanoide de locomoción estable y manipulación diestra bimanual coordinada en escenarios complejos de búsqueda y rescate.
      </p>
      <div class="academia-meta">
        <strong>Autor:</strong> Jose Carlos Rodriguez Yarahuaman<br>
        <strong>Titulación:</strong> Máster en Ingeniería Industrial (ETSII – UPM)<br>
        <strong>Tutores:</strong> Antonio Barrientos Cruz y Christyan Cruz Ulloa
      </div>
    </div>
  </article>

  <article class="academia-card">
    <div class="academia-card-img">
      <a href="{{ '/assets/img/TFG_1.png' | relative_url }}" target="_blank">
        <img src="{{ '/assets/img/TFG_1.png' | relative_url }}" alt="Portada TFG Mariam Harb Marcó">
      </a>
    </div>
    <div class="academia-card-body">
      <span class="academia-badge badge-tfg">TFG · Septiembre 2026</span>
      <h3>Desarrollo y evaluación de estrategias de locomoción y navegación para robots humanoides en entornos de búsqueda y rescate</h3>
      <p>
        Diseña y evalúa estrategias de locomoción y navegación autónoma que permiten a robots humanoides desplazarse de forma segura y eficiente por terrenos irregulares en escenarios de desastre.
      </p>
      <div class="academia-meta">
        <strong>Autora:</strong> Mariam Harb Marcó<br>
        <strong>Titulación:</strong> Grado en Ingeniería en Tecnologías Industriales (ETSII – UPM)<br>
        <strong>Tutores:</strong> Antonio Barrientos Cruz y Christyan Cruz Ulloa
      </div>
    </div>
  </article>

  <article class="academia-card">
    <div class="academia-card-img">
      <a href="{{ '/assets/img/TFG_2.png' | relative_url }}" target="_blank">
        <img src="{{ '/assets/img/TFG_2.png' | relative_url }}" alt="Portada TFG Sonsoles Poujade Méndez">
      </a>
    </div>
    <div class="academia-card-body">
      <span class="academia-badge badge-tfg">TFG · Julio 2026</span>
      <h3>Asistencia a víctimas mediante interacción social básica con robots humanoides</h3>
      <p>
        Desarrolla comportamientos de interacción humano-robot (HRI) para que un robot humanoide pueda comunicarse, tranquilizar y brindar asistencia inicial a víctimas localizadas en operaciones de emergencia.
      </p>
      <div class="academia-meta">
        <strong>Autora:</strong> Sonsoles Poujade Méndez<br>
        <strong>Titulación:</strong> Grado en Ingeniería en Tecnologías Industriales (ETSII – UPM)<br>
        <strong>Tutores:</strong> Antonio Barrientos Cruz y Christyan Cruz Ulloa
      </div>
    </div>
  </article>

</div>

## Divulgación Científica y Transferencia

Participación del equipo RASTREO en congresos internacionales, escuelas de verano, jornadas científicas y visitas institucionales. *(Haz clic en cualquier imagen para verla a tamaño completo).*

<div class="divulgacion-grid">

  <!-- 1. Fiorella - Jornadas de Automática -->
  <article class="academia-card">
    <div class="divulgacion-card-img">
      <a href="{{ '/assets/img/Fiorella%20Capunlungo.jpeg' | relative_url }}" target="_blank">
        <img src="{{ '/assets/img/Fiorella%20Capunlungo.jpeg' | relative_url }}" alt="Fiorella Capolungo en 3 minutos, 1 voz: Mujeres en Automática">
      </a>
    </div>
    <div class="academia-card-body">
      <span class="academia-badge badge-evento">XLVII Jornadas de Automática · 2026</span>
      <h3>«3 minutos, 1 voz: Mujeres en Automática» — Robótica al servicio del rescate</h3>
      <p>
        Nuestra compañera de equipo <strong>Fiorella Capolungo</strong> participó en la edición 2026 de la iniciativa <em>«3 minutos, 1 voz: Mujeres en Automática»</em>, celebrada en la <strong>Universidad de Córdoba</strong> en el marco de las <strong>XLVII Jornadas de Automática</strong>. En su charla <strong>«Robótica al servicio del rescate»</strong> acercó cómo los robots cuadrúpedos, humanoides y reconfigurables amplían las capacidades de los equipos de emergencia.
      </p>
      <div class="academia-meta">
        <strong>Ponente:</strong> Fiorella Capolungo<br>
        <strong>Lugar:</strong> Universidad de Córdoba
      </div>
    </div>
  </article>

  <!-- 2. iRoboCity2030 Summer School 2026 -->
  <article class="academia-card">
    <div class="divulgacion-card-img">
      <a href="{{ '/assets/img/summer_school.jpeg' | relative_url }}" target="_blank">
        <img src="{{ '/assets/img/summer_school.jpeg' | relative_url }}" alt="iRoboCity2030 Summer School 2026 en la UC3M">
      </a>
    </div>
    <div class="academia-card-body">
      <span class="academia-badge badge-school">iRoboCity2030 Summer School · 2026</span>
      <h3>ROS2: AI and Field Robotics — Universidad Carlos III de Madrid</h3>
      <p>
        Participación en la <strong>iRoboCity2030 Summer School 2026: «ROS2: AI and Field Robotics»</strong>, celebrada en la <strong>Universidad Carlos III de Madrid (UC3M)</strong>, compartiendo la experiencia y los avances del proyecto RASTREO en inteligencia artificial y robótica de campo con ROS 2.
      </p>
      <div class="academia-meta">
        <strong>Ponentes:</strong> Dr. Christyan Cruz Ulloa y Prof. Dr. Antonio Barrientos<br>
        <strong>Sede:</strong> Universidad Carlos III de Madrid (UC3M)<br>
        <a class="academia-link" href="https://intelligentroboticslab.gsyc.urjc.es/RoboCity_ROS2_Summer_School_2026/" target="_blank" rel="noopener">
          Ver web oficial del Summer School →
        </a>
      </div>
    </div>
  </article>

  <!-- 3. Bomberos de Corea del Sur -->
  <article class="academia-card">
    <div class="divulgacion-card-img">
      <a href="{{ '/assets/img/korean_bomberos.jpeg' | relative_url }}" target="_blank">
        <img src="{{ '/assets/img/korean_bomberos.jpeg' | relative_url }}" alt="Visita delegación de bomberos de Corea del Sur al CAR CSIC-UPM">
      </a>
    </div>
    <div class="academia-card-body">
      <span class="academia-badge badge-visita">Visita Internacional · Spain 2026</span>
      <h3>Visita de la delegación oficial de bomberos de Corea del Sur (Team Insight F.F.)</h3>
      <p>
        Tuvimos el honor de recibir en el <strong>Centro de Automática y Robótica CAR (CSIC-UPM)</strong> en Madrid a la delegación oficial de bomberos de Corea del Sur, <strong>Team Insight F.F.</strong> (<em>Seocho Fire Station, Seoul Metropolitan Fire &amp; Disaster Headquarters</em>), en el marco de su programa <strong>Global Policy Experience – Spain 2026</strong>.
      </p>
      <div class="academia-meta">
        <strong>Delegación:</strong> Team Insight F.F. (Seoul Metropolitan Fire &amp; Disaster Headquarters)<br>
        <strong>Lugar:</strong> Centro de Automática y Robótica CAR (CSIC-UPM), Madrid
      </div>
    </div>
  </article>

  <!-- 4. IEEE NILES 2026 - Egipto -->
  <article class="academia-card">
    <div class="divulgacion-card-img">
      <a href="{{ '/assets/img/niles_egipto.jpeg' | relative_url }}" target="_blank">
        <img src="{{ '/assets/img/niles_egipto.jpeg' | relative_url }}" alt="Conferencia IEEE NILES 2026 en Nile University, Egipto">
      </a>
    </div>
    <div class="academia-card-body">
      <span class="academia-badge badge-ieee">Conferencia IEEE · NILES 2026</span>
      <h3>8th Novel Intelligent and Leading Emerging Sciences International Conference (NILES)</h3>
      <p>
        Presentación en <strong>Nile University (Egipto)</strong> del artículo científico <strong>«Deep Learning-Based Victim State Recognition for Humanoid Rescue Robots»</strong>, un trabajo centrado en dotar a los robots humanoides de capacidades de percepción avanzada mediante Deep Learning para evaluar el estado de las víctimas en entornos complejos.
      </p>
      <div class="academia-meta">
        <strong>Paper:</strong> <em>Deep Learning-Based Victim State Recognition for Humanoid Rescue Robots</em><br>
        <strong>Lugar:</strong> Nile University, Egipto
      </div>
    </div>
  </article>

</div>

---

<div style="text-align: center; margin-top: 2rem;">
  <a href="{{ '/' | relative_url }}" class="btn btn--primary btn--large">Volver al Inicio</a>
</div>
