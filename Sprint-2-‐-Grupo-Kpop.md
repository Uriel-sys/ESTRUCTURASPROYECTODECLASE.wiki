Documentación del sprint 2 "Grupo Kpop"
## ---Contenido---

1. Sprint Backlog
2. Diagrama de Flujo
3. Explicacion de HU-11 y diagrama de cajas
4. Sprint Review
5. Demostración de la Terminal

## 1. Sprint Backlog

* "HU-09"| Colaboración segura entre dos integrantes | Función `colaboracion` y validaciones de punteros nulos | 🟢 Completado |
* "HU-10"| Dinámica por turnos con intercambio de apuntadores | Duelo por turnos utilizando intercambio de apuntadores (`turno`, `otra`, `temp`) | 🟢 Completado |
* "HU-11"| Explicar intercambio vs de apuntadores | 🟢 Completado |
* "HU-12"| Definir la estructura canción | Definir estructura `Cancion` e inicializar el arreglo `discos[2]`| 🟢 Completado |
* "HU-13"| Idol con Canción opcional | Actualizar `Idol` con el puntero `Cancion *cancion` e inicializador en `NULL` |🟢 Completado
* "HU-14"| Asignar y quitar una canción | Implementar función `asignar_cancion` y pruebas de canciones compartidas / `NULL` |🟢 Completado

tabla en kanbanflow del backlog

<img width="926" height="476" alt="image" src="https://github.com/user-attachments/assets/968dad90-6f73-48e6-bf34-362af66d5b47" />

## 2. Diagrama de flujo

[Diagrama de flujo del Sprint 2.pdf](https://github.com/user-attachments/files/33624524/Diagrama.de.flujo.del.Sprint.2.pdf)

## 3. Explicación de HU-11 y diagrama de cajas

Explicación de Intercambio de Structs vs. Intercambio de Apuntadores

* Intercambiar Structs:
Si hiciéramos el intercambio copiando directamente las estructuras con una variable temporal, el procesador tendría que copiar campo por campo todos los bytes de la estructura Idol (Del arreglo nombre, la popularidad, la energía, etc.). Esto modifica las variables originales jennie y rose, intercambiando sus identidades y datos en memoria, lo cual es ineficiente en términos de rendimiento.

* Intercambiar Apuntadores:
Al hacer temp = turno; turno = otra; otra = temp; en la HU-10, las variables jennie y rose no cambian en absoluto; conservan sus posiciones y datos intactos en memoria. Lo único que se intercambia es el contenido de los apuntadores turno y otra, que almacenan únicamente una dirección de memoria. Es una operación instantánea, ligera y extremadamente eficiente.

* Diagrama de cajas de antes y después del intercambio:
<img width="575" height="359" alt="image" src="https://github.com/user-attachments/assets/ef68cb43-4f2a-4557-8c15-9a3df61dd6df" />


## 4. Sprint Review

1. | `colaboracion(&jennie, &jennie)` devuelve `0` sin cambiar nada y `colaboracion(NULL, &rose)` no detiene el programa | 🟢 Completado |
2. |  La dinámica de turnos termina y anuncia quién conserva energía | 🟢 Completado |
3. | El equipo explica la diferencia entre intercambiar structs e intercambiar apuntadores | 🟢 Completado |
4. | Una misma canción puede asignarse a dos integrantes y asignar_cancion(&jennie, NULL) se la quita | 🟢 Completado |

## 5. Demostración de la terminal
<img width="734" height="535" alt="Captura de pantalla 2026-10-18 015557" src="https://github.com/user-attachments/assets/e26439df-22f5-4ea4-bb99-670302baa4ce" />
<img width="737" height="515" alt="Captura de pantalla 2026-10-18 015616" src="https://github.com/user-attachments/assets/c3f6eed5-7017-4e8b-a0ca-a43d950e0016" />
<img width="733" height="512" alt="Captura de pantalla 2026-10-18 015631" src="https://github.com/user-attachments/assets/0cdbd73a-70ac-4cb7-9274-88df64f77286" />
