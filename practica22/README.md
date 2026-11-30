# Preguntas - Práctica 22

---

### 1. Si el formulario ya valida, ¿por qué también valida el servidor?

Para mejorar la experiencia del usuario. En realidad, las validaciones en el frontend solo sirven para esto, ya que no representan un añadido en seguridad al poder evadirse fácilmente y al poder hacer peticiones directamente fuera del frontend. Quien valida y garantiza la verdadera seguridad es el backend.

---

### 2. ¿Por qué `httpResource` para leer y `HttpClient` para crear, editar y eliminar?

`httpResource` está hecho para operaciones de lectura (`GET`) que generalmente se ejecutan de forma reactiva y funciona con *Signals*. Por su parte, `HttpClient` se utiliza para operaciones detonadas por el usuario, como guardar, editar o eliminar, ya que funciona a base de eventos y acciones imperativas.

---

### 3. ¿Qué pasa si se olvida el `subscribe()`?

Si no se llama a `.subscribe()`, la petición HTTP nunca se ejecuta ni se envía al servidor.

---

### 4. ¿A qué pieza de React corresponden las rutas hijas (`children`), el interceptor y el guardia?

* **Rutas hijas (`children`):** Corresponden a las rutas anidadas de React Router y al uso del componente `<Outlet/>`.
* **Interceptor:** Equivale a los interceptores de Axios (`axios.interceptors.request` / `response`) o a una función *wrapper* personalizada alrededor de `fetch`.
* **Guardia (`canActivate`):** Corresponde a un componente contenedor de ruta protegida (por ejemplo, `<ProtectedRoute>`) que verifica la autenticación o el rol y redirige con `<Navigate to="/login"/>` si no cumple los requisitos.

---

### 5. ¿Cuándo se ejecuta el guardia y por qué `salir()` tiene que navegar al login?

Hay que **navegar** al salir porque el guardia solo se revisa al intentar entrar a una ruta; si únicamente se borra la sesión, la página se queda donde está.

---

### 6. ¿Cómo decide un mismo formulario, con dos rutas, si manda `POST` o `PATCH`?

Mediante el parámetro `id` recibido desde la URL. Si lo tiene, entonces se llama a `actualizar()` (`PATCH`); si no lo tiene, se llama a `guardar()` (`POST`).

---

### 7. ¿Por qué el estado del formulario no se puede observar con un `computed()`?

Las propiedades como `.valid`, `.dirty` o `.value` de los formularios mutan internamente y notifican cambios mediante *Observables*. Como `computed()` solo rastrea lecturas de *Signals*, no detecta cambios en el formulario a menos que sus observables se conviertan primero con `toSignal()`.

---

### 8. ¿Qué diferencia hay entre `canActivate` y `canDeactivate`, y qué casos no cubre la guarda de salida?

* **Diferencia:** `canActivate` controla el acceso de entrada a una ruta (si el usuario tiene permiso para verla), mientras que `canDeactivate` controla la salida de la ruta actual (si el usuario puede abandonarla cuando hay cambios sin guardar).
* **Casos que no cubre:** `canDeactivate` solo intercepta navegaciones internas gestionadas por el Router de Angular. No se ejecuta si el usuario cierra la pestaña o el navegador, recarga la página (`F5`) o escribe una URL externa directamente en la barra de direcciones (para eso se requiere escuchar el evento nativo `beforeunload` de `window`).