# Práctica 23 - El panel del gimnasio: el buscador con RxJS

## Preguntas

---

### 1. ¿Qué diferencia hay entre un `signal` y un `Observable`?

* **`signal`:** Guarda un dato actual que puedes leer al instante en cualquier momento. Angular actualiza la pantalla automáticamente cuando cambia y no requiere suscribirse ni limpiar memoria.
* **`Observable`:** Es un flujo de eventos que ocurren a lo largo del tiempo (como peticiones HTTP o pulsaciones de teclado). Necesita que te suscribas para escuchar los datos y que te desuscribas al cerrar el componente; además, permite usar operadores (como `debounceTime` o `switchMap`) para controlar cómo llegan esos datos.

---

### 2. ¿Qué problema evita `switchMap` y qué pasaría con `mergeMap`?

* **`switchMap`:** Evita peticiones innecesarias. Cada vez que el usuario escribe un nuevo término, `switchMap` cancela la petición HTTP anterior que seguía pendiente y se queda únicamente con la más reciente.
* **`mergeMap`:** Se ejecutarían todas las peticiones en paralelo sin cancelar ninguna. Si una búsqueda anterior tarda más en responder que la última, la respuesta atrasada sobrescribiría a la más reciente, mostrando resultados incorrectos en pantalla. 
  > **Ejemplo:** Al escribir `"Boxeo"` y después `"Yoga"`, si los resultados de `"Yoga"` llegan antes que los de `"Boxeo"`, al final verías resultados de `"Boxeo"` pero con `"Yoga"` escrito en el buscador.

---

### 3. ¿Qué pasa si se quita `catchError` y la API se apaga?

Si se elimina `catchError` de la tubería interna de `switchMap` y la API deja de responder, el error no capturado **rompe y finaliza por completo el flujo principal**. Esto ocasiona que el buscador deje de funcionar, ya que no envía nuevas peticiones porque el `Observable` terminó en error. 

Si se mantiene `catchError` dentro de `switchMap`, el fallo se aísla devolviendo un arreglo vacío (`of([])`) y el flujo principal sigue activo.