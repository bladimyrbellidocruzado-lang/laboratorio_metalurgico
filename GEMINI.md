# Reglas del Proyecto — `laboratorio_metalurgico`

Los siguientes estándares son **obligatorios** para todas las tareas futuras en este repositorio.

---

## 1. Código Python y Streamlit

- **Arquitectura modular:** Separar claramente la lógica de cálculo metalúrgico, la gestión de datos y la interfaz de usuario en Streamlit en módulos y funciones reutilizables con responsabilidad única.
- **Tipado estático explícito:** Usar anotaciones de tipo (`type hints`) en todos los parámetros, valores de retorno y estructuras de datos relevantes.
- **Unidades metalúrgicas explícitas:** Especificar siempre las unidades de ingeniería en docstrings, etiquetas de interfaz, encabezados de tablas, ejes de gráficos y nombres/comentarios de variables cuando corresponda (por ejemplo: `t/h`, `%`, `µm`, `g/t`, `kWh/t`).
- **Validación de balances de masa:** Todo cálculo o flujo metalúrgico debe incluir validación explícita de conservación de masa (masa total y balance por especie/metal), verificación de límites físicos (por ejemplo, leyes no negativas, concentraciones y recuperaciones en rangos válidos `0–100 %`) y reporte claro de tolerancias o discrepancias de cierre.

---

## 2. Infografías y Presentaciones HTML

- **Diseño moderno y responsivo:** Construir layouts adaptables (escritorio y móvil) utilizando CSS limpio, estructurado y mantenible.
- **Identidad visual industrial profesional:** Emplear una paleta de colores sobria, profesional y de alto contraste acorde al sector minero-metalúrgico, con jerarquía visual clara.
- **Tipografía legible:** Garantizar tamaños de fuente, pesos, interlineado y contraste adecuados para lectura técnica y ejecutiva.
- **Metadatos Open Graph para LinkedIn:** Incluir siempre en `<head>` las etiquetas meta Open Graph completas y listas para compartir en LinkedIn:
  - `og:title`
  - `og:description`
  - `og:image`
- **Ligereza técnica:** Evitar dependencias externas pesadas o innecesarias; priorizar HTML semántico, CSS moderno y gráficos vectoriales (SVG) ligeros.

---

## 3. Verificación Visual Obligatoria (Chrome DevTools)

- Siempre que se genere o modifique cualquier archivo `.html`, se debe abrir e inspeccionar utilizando **Chrome DevTools** antes de considerar la tarea finalizada.
- Verificar que:
  1. No existan errores en la consola del navegador ni fallos de carga de recursos.
  2. No haya desbordamientos visuales (`overflow`), solapamientos, recortes de texto o elementos rotos en el layout.
  3. El renderizado visual final sea limpio, fiel al diseño esperado y responsivo.
- Confirmar explícitamente el resultado de la inspección al usuario.

---

## 4. Control de Cambios (Git / GitHub)

- Antes de ejecutar cualquier `git commit` o `git push` hacia GitHub, mostrar siempre al usuario un **resumen breve y claro de los archivos creados, modificados o eliminados** (indicando el propósito de cada cambio).
