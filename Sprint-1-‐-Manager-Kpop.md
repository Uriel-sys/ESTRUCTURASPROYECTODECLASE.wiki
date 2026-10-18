Documentación de sprint 1 - Manager Kpop.
## --- Contenido ---

1. Planificación del Sprint (Sprint Backlog)
2. Diagrama de flujo
3. Sprint Review
4. Evidencias de ejecución

## 1. Sprint BackLog

Se llevo acabo la planificación del BackLog para el sprint 1, su descripción y su estado de asignación de cada historia de usuario.

* "HU-00"| Preparación del entorno | Crear repositorio en el cual se subirá el código | 🟢 Completado | Responsable: Uriel
* "HU-01"| Inicialización de struct | Definición de la estructura `Idol` con sus atributos iniciales| 🟢 Completado | Responsable: Uriel
* "HU-02"| Verificación de Memoria | Acceso a miembros mediante punteros y verificación en memoria| 🟢 Completado | Responsable: Uriel
* "HU-03"| Consulta de Integrante | Función `mostrar` con parámetro de solo lectura `const Idol *`. | 🟢 Completado | Responsable: Geraldine
* "HU-04"| Función Limitar | Clamping/delimitación segura de rangos (`min`, `max`). | 🟢 Completado | Responsable: Geraldine
* "HU-05"| Ensayar | Incremento de popularidad y consumo de energía por referencia. | 🟢 Completado | Responsable: Azul
* "HU-06"| Descansar | Recuperación de energía respetando `energia_max`. | 🟢 Completado | Responsable: Azul
* "HU-07"| Esta Activa | Verificación booleana de nivel de energía disponible. | 🟢 Completado | Responsable: Azul
* "HU-08"| Valor y Puntero | Demostración de paso por valor y paso por apuntador. | 🟢 Completado | Responsable: Equipo

BackLog en kanbanflow

<img width="924" height="481" alt="Captura de pantalla 2026-10-17 134032" src="https://github.com/user-attachments/assets/fd23980f-c498-4eca-b725-65c46e63543e" />

## 2. Diagrama de flujo

[Diagrama de flujo Sprint 1.pdf](https://github.com/user-attachments/files/33624550/Diagrama.de.flujo.Sprint.1.pdf)

## 3. Sprint Review
* Objetivo del Review
Validar la primera versión del sistema de gestión de integrantes en C (`manager.c`), demostrando el cumplimiento de la manipulación de estructuras, verificación de memoria mediante punteros, delimitación de datos de energía y la justificación conceptual del paso por valor y por apuntador.

Criterios de Aceptación del Sprint 1
| Criterio de Aceptación | Resultado | Evidencia / Observación |
1. Lectura de Fans y Direcciones `%p`** | 🟢 Completado | Las tres formas de acceso a `fans` (`jennie.fans`, `(*p).fans`, `p->fans`) dan `12000` y las direcciones `(void*)&jennie` y `(void*)p` coinciden (`000000ECC73FFB20`). |
2. Función `mostrar(&jennie)`** | 🟢 Completado | Imprime Nombre, Popularidad, Energía (`100/100`) y Fans correctamente formateados con saltos de línea. |
3. Control de Rangos de Energía** | 🟢 Completado | 20 llamadas consecutivas a `ensayar` detienen la energía en `0` (nunca baja de 0). 20 llamadas a `descansar` detienen la energía en `100` (`energia_max`). |
4. Paso por Valor y por Apuntador** | 🟢 Completado | Se demostró con `ensayar_por_valor` (mantiene el struct original intacto) y `ensayar` (modifica el struct por referencia).

## 4. Evidencias de terminal

<img width="680" height="474" alt="image" src="https://github.com/user-attachments/assets/236c9ced-19b7-4a5c-8862-0acc176ce872" />
<img width="738" height="529" alt="image" src="https://github.com/user-attachments/assets/25363d12-8c66-4a3d-9e5c-c1c3a693ba7b" />

