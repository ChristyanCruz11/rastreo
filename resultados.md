---
layout: single
title: "Resultados Experimentales"
permalink: /resultados/
classes: wide
---

## Videos Destacados

A continuación, mostramos los hitos más relevantes conseguidos por la brigada robotizada en simulación y entornos reales.

### 1. Aprendizaje por Refuerzo para llegar a una víctima herida
Entrenamiento de políticas de navegación para que el robot alcance a la víctima de forma autónoma y segura.
{% include video id="TwCbr6S42Is" provider="youtube" %}

### 2. Detección de estado de víctimas
Uso de sensores a bordo para identificar la presencia y el estado de las víctimas en el entorno.
{% include video id="GZ-jVShcIwY" provider="youtube" %}

### 3. Simulation and Real Deployment
Transferencia de los resultados obtenidos en el simulador al despliegue físico con los robots cuadrúpedos.
{% include video id="VGP04tqHZec" provider="youtube" %}

### 4. Curación de heridas básica con robot humanoide
Demostración de asistencia inicial en la que el robot humanoide impregna algodón con alcohol, se aproxima a la víctima y realiza una curación básica de la herida.
{% include video id="Z3Vs9NoBJrQ" provider="youtube" %}

### 5. Manipulación dual para tareas de asistencia y rescate
Políticas de manipulación bimanual diestra para robot humanoide (presión directa sobre heridas, colocación bimanual para RCP, aplicación de torniquete, elevación pasiva de pierna y retirada de escombros).
{% include video id="F1TqtwpFruo" provider="youtube" %}

### 6. Aprendizaje por Refuerzo (RL) para movilidad en terrenos complejos
Validación experimental de locomoción para robot humanoide mediante Aprendizaje por Refuerzo en terrenos inspirados en estándares NIST (rampas, escalones y escombros) tanto en simulación como en la arena real del CAR-UPM.
{% include video id="ew2sabkKMfk" provider="youtube" %}

<div style="text-align: center; margin-top: 3rem; margin-bottom: 3rem;">
  <p style="margin-bottom: 1rem; font-weight: bold; color: #555;">¿Quieres ver más pruebas?</p>
  <a href="https://youtube.com/playlist?list=PLvueuDr32h8OwxWGhWQCkK0n5p3aZRJ3c&si=xzQ8i_w8wEcExwnI" target="_blank" class="btn btn--primary btn--large">
    <i class="fab fa-youtube"></i> Ver lista de reproducción completa
  </a>
</div>

---

## Avances del Proyecto

### 1. Simulación y Entornos Sintéticos
Hemos desarrollado entornos hiperrealistas utilizando **NVIDIA Isaac Sim** para el entrenamiento de agentes mediante Aprendizaje por Refuerzo (RL). Estos entornos replican condiciones de fuego, humo y escombros.

### 2. Validación Sim-to-Real
Los algoritmos entrenados en simulación se han transferido con éxito a los robots cuadrúpedos y humanoides físicos, demostrando capacidades de locomoción robusta en terrenos irregulares, rampas y escaleras dentro de las instalaciones del CAR-UPM-CSIC.

### 3. Percepción Multimodal y Asistencia a Víctimas
Integración de cámaras de profundidad (RGB-D) y LiDAR para la identificación de víctimas (maniquíes y actores humanos) en condiciones de baja visibilidad, junto con capacidades de manipulación bimanual y asistencia básica.
