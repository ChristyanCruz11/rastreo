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
  }

  .academia-card-img img {
    width: 100%;
    height: 210px;
    object-fit: contain;
    margin: 0 !important;
    display: block;
  }

  .academia-card-body {
    padding: 1.25rem;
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

  .academia-card h3 {
    margin: 0 0 0.65rem !important;
    font-size: 1rem;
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
    line-height: 1.45;
  }

  .divulgacion-box {
    background: #ffffff;
    border: 1px solid #e5e7eb;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
    display: grid;
    grid-template-columns: 1.1fr 1fr;
    margin-top: 1.5rem;
  }

  .divulgacion-box img {
    width: 100%;
    height: 100%;
    min-height: 280px;
    object-fit: cover;
    margin: 0 !important;
    display: block;
  }

  .divulgacion-text {
    padding: 1.5rem;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  .divulgacion-text h3 {
    margin: 0 0 0.75rem !important;
    font-size: 1.15rem;
    line-height: 1.35;
  }

  .divulgacion-text p {
    font-size: 0.92rem;
    color: #4b5563;
    margin-bottom: 0.85rem;
  }

  @media (max-width: 800px) {
    .divulgacion-box {
      grid-template-columns: 1fr;
    }
  }
</style>

## Trabajos Académicos (TFG y TFM)

Investigación y desarrollos realizados por estudiantes de la **Escuela Técnica Superior de Ingenieros Industriales (ETSII – UPM)** dentro del proyecto RASTREO.

<div class="academia-grid">

  <article class="academia-card">
    <div class="academia-card-img">
      <img src="{{ '/assets/img/TFM_1.png' | relative_url }}" alt="Portada TFM Jose Carlos Rodriguez Yarahuaman">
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
      <img src="{{ '/assets/img/TFG_1.png' | relative_url }}" alt="Portada TFG Mariam Harb Marcó">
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
      <img src="{{ '/assets/img/TFG_2.png' | relative_url }}" alt="Portada TFG Sonsoles Poujade Méndez">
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

## Divulgación Científica

<div class="divulgacion-box">
  <div>
    <img src="{{ '/assets/img/Fiorella%20Capunlungo.jpeg' | relative_url }}" alt="Fiorella Capolungo en 3 minutos, 1 voz: Mujeres en Automática">
  </div>
  <div class="divulgacion-text">
    <span class="academia-badge badge-evento">XLVII Jornadas de Automática · Edición 2026</span>
    <h3>«3 minutos, 1 voz: Mujeres en Automática» — Robótica al servicio del rescate</h3>
    <p>
      Nuestra compañera de equipo <strong>Fiorella Capolungo</strong> participó en la edición 2026 de la iniciativa <em>«3 minutos, 1 voz: Mujeres en Automática»</em>, celebrada en la <strong>Universidad de Córdoba</strong> en el marco de las <strong>XLVII Jornadas de Automática</strong>.
    </p>
    <p>
      En su presentación <strong>«Robótica al servicio del rescate»</strong> explicó cómo los robots cuadrúpedos, humanoides y reconfigurables amplían las capacidades de los equipos de emergencia en terremotos, derrumbes e incendios, reduciendo riesgos humanos y facilitando mejores decisiones.
    </p>
    <div class="academia-meta">
      <strong>Ponente:</strong> Fiorella Capolungo<br>
      <strong>Evento:</strong> «3 minutos, 1 voz: Mujeres en Automática» (XLVII Jornadas de Automática)<br>
      <strong>Lugar:</strong> Universidad de Córdoba
    </div>
  </div>
</div>

---

<div style="text-align: center; margin-top: 2rem;">
  <a href="{{ '/' | relative_url }}" class="btn btn--primary btn--large">Volver al Inicio</a>
</div>
