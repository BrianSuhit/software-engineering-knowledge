## Arquitectura Cliente–Servidor

Frontend y Backend son dos programas **desacoplados** que corren en lugares distintos y no comparten memoria ni archivos directamente. Para poder trabajar juntos siguen un ciclo constante de pedido y respuesta:

```
Cliente (Web / App móvil)  ── petición HTTP (JSON) ──▶  Backend (Servidor)  ──▶  Base de datos / Servicios
                           ◀── respuesta (JSON + código) ──
```

1. **El cliente pide o envía algo:** Por ejemplo, el usuario escribe su usuario y contraseña en la pantalla y toca *Enviar*.
2. **La API hace de puente:** Como ambos lados necesitan un idioma común, se hablan mediante una **API** (casi siempre sobre el protocolo **HTTP** intercambiando datos en formato **JSON**).
3. **El servidor procesa y responde:** El backend recibe el pedido, valida los datos, consulta la base de datos si hace falta y devuelve una respuesta al cliente para que dibuje el resultado en pantalla.

Al separar ambos mundos, un mismo backend puede atender al mismo tiempo a una web, a una app móvil o a cualquier otro cliente sin reescribir la lógica.
