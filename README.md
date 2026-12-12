# TFG
All files from the 'G4112426 Trabajo fin de grado. Sin Mención' subject (Robotics Degree, USC).

**Adaptación de una política robótica multimodal para control por lenguaje natural y visión en un UR5e con cámara IDS** — fine-tuning de [Octo](https://octo-models.github.io/) (`octo-small-1.5`) para tareas de manipulación en un UR5e.

## Contenido

| Ruta | Descripción |
|---|---|
| `memoria_tfg_adrian_losada_alvarez_robotica_epse.pdf` | Memoria del TFG (versión entregada) |
| `presentacion_tfg.pdf` | Presentación de la defensa |
| `repositorio_TFG/codigos/` | Código: workspaces ROS 2 (Octo, cámara IDS, driver UR), calibración y flujo de trabajo (ver su README) |
| `repositorio_TFG/codigos/workspaces/octo_ws/src/octo/scripts/data/` | Muestra del conjunto de datos: un episodio por tarea |
| `repositorio_TFG/documentacion/` | Propuesta del proyecto |
| `TFG_Others/` | Gráficas de entrenamiento/validación y métricas |
| `Videos/` | Vídeos de las pruebas en el robot real |

## Modelos fine-tuned

Los checkpoints de los modelos M0, M1 y M2 están en Hugging Face: **https://huggingface.co/AdriiLosii/octo-small-ur5e-finetuned**
