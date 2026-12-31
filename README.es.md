# Fast Learner Agent

[English](README.md) · [Descargar para Claude](https://github.com/nik-ilin/fast-learner-agent/raw/refs/heads/main/fast-learner-agent.zip) · [Instrucciones para ChatGPT](fast-learner-agent/SKILL.md) · [Licencia MIT](LICENSE)

Practica con tus apuntes y exámenes anteriores en ChatGPT o Claude. Intenta resolver un ejercicio, recibe una pista justo donde te atascas y comprueba si puedes resolver otro sin ayuda.

> **Estudiante** · He dividido x² = x entre x y me queda x = 1. Dame solo una pista.
>
> **Tutor** · ¿Qué condición debe cumplir x para que puedas dividir entre ella?
>
> **Estudiante** · Tiene que ser distinta de cero. He perdido la solución x = 0, que también funciona.
>
> **Tutor** · Exacto. Prueba ahora con (t − 2)(t + 1) = 3(t − 2). ¿Qué valores de t cumplen la igualdad?

## Cómo empezar

**ChatGPT** · Crea un proyecto para tu asignatura. Abre [SKILL.md](fast-learner-agent/SKILL.md) y copia desde el título **Fast Learner Agent** hasta el final en las instrucciones del proyecto. Añade una hoja de problemas o unas páginas de apuntes y abre un chat dentro del proyecto.

**Claude** · [Descarga el ZIP de la skill](https://github.com/nik-ilin/fast-learner-agent/raw/refs/heads/main/fast-learner-agent.zip). En **Personalizar → Habilidades → + → Crear habilidad → Subir una habilidad**, sube ese ZIP sin descomprimir y activa la habilidad. El ZIP del repositorio completo tiene una estructura distinta.

**Cualquier chat** · Para una sola sesión, pega las mismas instrucciones junto con tu primera pregunta. La skill es un archivo Markdown sin código ejecutable. No necesitas una clave de API.

## Elige cómo practicar

| Objetivo | Prueba este mensaje |
| --- | --- |
| Empezar de cero | «Elige el problema de mecánica más sencillo de la hoja. Dame las fórmulas imprescindibles y una pista. Espera a que lo intente». |
| Entender una demostración | «Quita una hipótesis de este teorema y guíame para encontrar un contraejemplo». |
| Recordar un tema | «Voy a dictarte lo que recuerdo. Compáralo con mis apuntes y pregúntame primero por la laguna más importante». |
| Defender una interpretación | «Elige un fragmento de estos textos. Cuando justifique mi interpretación, propón otra que la cuestione». |
| Simular un examen | «Prepara 20 preguntas nuevas siguiendo el estilo de mis exámenes anteriores. Guarda las soluciones hasta que entregue mis respuestas». |

## Cómo continúa la sesión

- **Fuentes** · Tus materiales tienen prioridad. El tutor pide permiso antes de consultar otras fuentes y busca primero las escritas originalmente en el idioma de estudio. Puedes estudiar en español con apuntes en inglés.
- **Corrección** · Puedes pedir la solución completa en cualquier momento. El tutor retoma los errores en ejercicios distintos hasta que aciertes dos veces sin ayuda.
- **Seguimiento** · Guarda el resumen de la sesión y pégalo en el siguiente chat para continuar. Contrasta las respuestas importantes con el material de la asignatura.

## Cómo contribuir

[Abre una incidencia](https://github.com/nik-ilin/fast-learner-agent/issues/new) indicando qué asistente probaste, qué le pediste, cómo respondió y qué esperabas. ¿Te dio la solución demasiado pronto? ¿Pudiste resolver el siguiente ejercicio sin ayuda? Omite datos personales y materiales privados de clase.

**v0.2** · Creado por [Nikolai Ilin](https://github.com/nik-ilin) · [MIT](LICENSE)
