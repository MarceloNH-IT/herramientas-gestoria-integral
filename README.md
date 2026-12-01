# 🎉 Animación de festejo al aprobar: HTML, CSS y JavaScript dentro de Streamlit

## 🚀 Resumen del cambio

Refactoricé la pantalla de resultados (`resultados()`) para mejorar la experiencia de usuario al aprobar el examen. Cuando el resultado es **aprobado (30 de 50 respuestas correctas o más)**, la aplicación muestra un festejo con tres elementos combinados:

| Elemento | Comportamiento |
|---|---|
| 🎈 **Globos** | Suben por la pantalla durante **30 segundos**, con tamaños, colores y balanceo variados. |
| 🎆 **Fuegos artificiales** | Ráfagas de partículas desde ambos costados durante **10 segundos**. |
| 🏆 **Cartel "¡Felicitaciones, aprobaste!"** | Sube lentamente hasta el centro (4 s), se mantiene quieto **5 s** y luego se esfuma. |

---

## 🛠️ Desafío técnico

Streamlit es excelente para desplegar aplicaciones rápido, pero por seguridad **no ejecuta JavaScript** que se inserte con `st.markdown(..., unsafe_allow_html=True)`: sanitiza el HTML y elimina atributos como `onerror` y etiquetas `<script>`. Además, cualquier línea con sangría dentro del texto puede interpretarse como bloque de código Markdown.

En una primera versión intenté inyectar el código con el truco de una imagen invisible (`<img src="dummy" onerror="...">`). El resultado fue que el código JavaScript se mostraba **como texto en pantalla** al finalizar el examen, en lugar de ejecutarse.

## 💡 Solución implementada

Reemplacé ese enfoque por un **iframe con JavaScript** (`st.iframe`, con `streamlit.components.v1.html` como respaldo para versiones anteriores de Streamlit). El iframe sí ejecuta scripts y, desde ahí, dibuja los elementos sobre la página principal (`window.parent.document`), de modo que la animación ocupa toda la pantalla.

### 1. CSS: animaciones con `@keyframes`

- **Globos:** cada globo es un elemento con la animación `festejoSubir` (movimiento vertical con oscilación lateral). Se generan de forma continua durante 30 segundos con `setInterval`, con tamaño, posición, duración y color (`hue-rotate`) aleatorios.
- **Cartel:** la animación `festejoCartel` (10,5 s) tiene tres fases: entrada desde abajo hasta el centro, permanencia de 5 segundos y desvanecimiento final.
- **`pointer-events: none`:** todas las capas animadas dejan pasar los clics, para que nunca bloqueen los botones de Streamlit que están debajo.

### 2. JavaScript puro

- **Carga dinámica de la librería:** el script verifica si `canvas-confetti` ya está cargada y, si no, la inyecta desde un CDN público (jsDelivr).
- **Fuegos artificiales:** la función `fuegos()` usa un `setInterval` cada 250 ms y lanza ráfagas de partículas desde ambos márgenes laterales; la cantidad de partículas **decrece** con el tiempo restante durante 10 segundos.
- **Degradación segura:** si el CDN no carga, se muestran igualmente los globos y el cartel, sin errores.
- **Limpieza automática:** al terminar la animación, o si el usuario sale de la pantalla de resultados, se eliminan del DOM todos los elementos creados.

### 3. Control del estado en Python

- El festejo se dispara **solo si el usuario aprobó** y una sola vez por intento, controlado con `st.session_state`.
- El iframe permanece montado mientras el usuario está en la pantalla de resultados, para que la animación no se reinicie ni se corte con las interacciones.

### 4. Mejora de usabilidad de las opciones

- Círculos de selección (`radio`) más grandes (30 px) y más separación entre opciones y entre preguntas, con resaltado al pasar el mouse. Esto reduce errores de selección, sobre todo en celulares.

### 5. Verificación

- Simulación del examen completo con las pruebas automatizadas de Streamlit (`streamlit.testing.v1.AppTest`), tanto para el caso **aprobado** (aparece el festejo) como **desaprobado** (no aparece).
- Prueba de la lógica JavaScript en un DOM simulado (jsdom) para comprobar la creación y la limpieza de los elementos.

---

## 🧰 Tecnologías utilizadas en esta mejora

`Python` · `Streamlit` (`st.iframe`, `st.session_state`) · `HTML5` · `CSS3` (`@keyframes`, `position: fixed`, `pointer-events`) · `JavaScript` (DOM, `setInterval`, `setTimeout`) · `canvas-confetti` (CDN jsDelivr) · `Git` / `GitHub` · `Streamlit Community Cloud`

---

## 📝 Mensaje de commit sugerido

```
feat: festejo al aprobar (globos 30s, fuegos 10s, cartel animado) y opciones de respuesta mas grandes
```

---
---

# 📌 Entrada para el portafolio

### Simulador de Examen RPA CABA: Administrador de Consorcios

Aplicación web interactiva para practicar el examen de idoneidad del Registro Público de Administradores de la Ciudad de Buenos Aires: 50 preguntas de opción múltiple, temporizador de 60 minutos, mezcla aleatoria de opciones, historial de intentos y rendimiento por área temática.

**🔗 Demo en vivo:** https://examenadmconsorciofinal-ij6a4x7i2rpjzvpgymv4sc.streamlit.app

**Lo que aplico en este proyecto**

- **Python:** lógica del examen, manejo de estado con `st.session_state`, temporizador con fragmentos, persistencia de historial y control de concurrencia con `threading.Lock`.
- **Streamlit:** interfaz web, despliegue continuo con Streamlit Community Cloud conectado a GitHub.
- **HTML / CSS / JavaScript:** diseño visual personalizado (fondo, tipografías, contraste), animaciones con `@keyframes` y festejo con globos, fuegos artificiales y cartel al aprobar, integrados mediante un iframe que ejecuta JavaScript.
- **Resolución de problemas:** identifiqué que Streamlit sanitiza el JavaScript enviado con `st.markdown`, diagnostiqué el error (el código se mostraba como texto) y lo resolví con un enfoque alternativo.
- **Calidad:** pruebas automatizadas del flujo completo con `AppTest`, y control de versiones con Git y GitHub.

<!-- Opcional, si querés dejar constancia: -->
<!-- Desarrollado con asistencia de IA (Claude, de Anthropic) para depuración y revisión de código. -->
