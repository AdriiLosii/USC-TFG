# Muestra del conjunto de datos

El conjunto de datos original contiene 300 episodios (`episode_0.npy` … `episode_299.npy`) grabados en el UR5e real con `build_data.py`: 100 demostraciones por cada una de las 3 tareas. Por su tamaño (~9 GB) solo se incluye un episodio de muestra por tarea:

| Fichero | Episodios de la tarea | Instrucción (`language_instruction`) | Pasos |
|---|---|---|---|
| `episode_0.npy`   | 0–99    | *drag back the brown duct tape* | 31 |
| `episode_100.npy` | 100–199 | *pick up and bring back the brown duct tape* | 57 |
| `episode_200.npy` | 200–299 | *pick up the brown duct tape from the blue square and place it on the yellow square* | 76 |

Cada fichero guarda un diccionario `{'steps': [...]}`; cada paso contiene `observation`, `action`, `image_primary` y `language_instruction`:

```python
import numpy as np
episode = np.load("episode_0.npy", allow_pickle=True)[()]
print(len(episode["steps"]), episode["steps"][0]["language_instruction"])
```
