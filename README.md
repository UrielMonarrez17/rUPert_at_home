# rUPert_at_home
MVP para RoboCup@Home OPL 2026: navegación con Nav2, manipulación con MoveIt 2, HRI con ASR local (Vosk/Whisper), y demos de Receptionist, Bring-me-X y Follow &amp; Guide.

#Este README se debe modificar
Este repositorio contiene el código, launch files, configuraciones y documentación para un robot de servicio doméstico orientado a la Open Platform League de RoboCup@Home 2026. El objetivo es ofrecer un MVP de bajo costo pero robusto que cumpla inspección y logre puntuación en tareas núcleo (Receptionist, Bring-me-X, Follow & Guide).

Stack: ROS 2 (Humble/Jazzy), Nav2 para navegación, MoveIt 2 para manipulación, Vosk/Whisper para ASR, TTS local, behavior trees para orquestación. Incluye simulación (Ignition/Gazebo), dockerfiles y guías de reproducción.

Demos clave

demo_receptionist.launch.py – saludo, registro y guía básica.

demo_bringme.launch.py – búsqueda en zona acotada, pick-place y entrega.

demo_follow_guide.launch.py – seguir a humano y guiar a objetivo.

Hardware de referencia: base diferencial con motores tipo hoverboard + RPLIDAR A2, RealSense D435 y brazo 5–6 DoF ligero. (Ajustable a tu plataforma).

Reproducibilidad: docker compose up levanta simulación + nodos principales. Instrucciones en /docs/ para hardware real (calibración, safety y checklist de inspección).
