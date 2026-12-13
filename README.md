# Planificador de viajes personalizado con LLM (MVP)

Prototipo de la asignatura Generative AI del MBA en Project Management con énfasis en IA.

La aplicación genera itinerarios de viaje personalizados combinando varias técnicas de personalización de LLM:

1. **Preferencias:** formulario con destino, días, presupuesto, intereses con prioridad, ritmo y restricciones.
2. **Prompting:** el prompt se construye automáticamente con rol, especificidad, restricciones, formato JSON y un ejemplo (few-shot).
3. **RAG:** búsqueda BM25 sobre una base de conocimiento de 37 lugares de Lisboa, con filtros por dieta, coche y accesibilidad.
4. **Generación:** con Gemini (`gemini-3.8-flash`) si se conecta una clave de API de Google Gemini; si no, con un motor de reglas sobre los mismos datos recuperados.
5. **Control de calidad:** cinco controles automáticos (hechos, presupuesto, restricciones, coherencia, sesgos y diversidad) con corrección automática.
6. **Interfaz y comentarios:** valorar cada bloque, cambiarlo por otra opción o pedir cambios en lenguaje natural, con métricas de la sesión.

## Cómo probarlo

Abre `index.html` en el navegador o visita la versión publicada en GitHub Pages. El caso de ejemplo ya viene cargado: pulsa «Generar itinerario».

## Limitaciones del MVP

- Solo incluye Lisboa, con precios y horarios orientativos.
- El ajuste fino está emulado con few-shot; el formato del conjunto de datos (JSONL) está en la pestaña «Ajuste fino».
- Las métricas se calculan por sesión.
