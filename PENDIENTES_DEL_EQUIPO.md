# Pendientes del equipo

> Este archivo es sólo para ustedes: **bórrenlo antes de entregar**.

El proyecto ya está completo técnicamente (notebook ejecutado, reporte, presentación y README). Lo que sigue necesita
decisiones o datos que sólo ustedes tienen.

## Antes de entregar

- [ ] **Liga del repositorio.** Súbanlo a GitHub (el PDF del curso pide «notebook y repositorio») y pongan la liga en:
  `README.md` (línea «Repositorio») y en la portada del reporte (`reporte\reporte.html`, buscar
  `completar con la liga del repositorio`; luego regenerar el PDF, ver el README).
- [ ] **Justificación personal (rúbrica 1.3).** La sección 2.6 del reporte («Por qué lo elegimos y caso de uso») y la
  diapositiva 6 son un **borrador**: reescríbanlas con sus propios intereses y quiten el cuadro amarillo
  (`reporte.html`, buscar `Equipo: reescribir`).
- [ ] **Declaración de uso de IA.** Confirmen o ajusten el apéndice del reporte y quiten el aviso amarillo
  (`reporte.html`, buscar `Equipo: confirmar`). El README también la menciona.
- [ ] **Revisar y firmar `datos\prompts_es_propios.csv`.** El borrador lo hizo la IA: lean los 84 prompts y corrijan
  lo que no les convenza. Si cambian etiquetas o textos, vuelvan a ejecutar el notebook (instrucciones en el README) y
  actualicen las cifras del español en el reporte y la presentación.
- [ ] **Registrar el modelo en el foro:** `protectai/deberta-v3-base-prompt-injection-v2`. Aún no estaba registrado.
- [ ] **Repartir la presentación.** Las notas del orador dicen «Integrante 1» a «Integrante 4» (sugerencia: 1 = diapositivas
  1-6, 2 = 7-11, 3 = 12-14, 4 = 15-16). Cámbienlas por sus nombres.
- [ ] **Ensayar con cronómetro.** Las notas suman 14 minutos; el límite es de 15.

## Recomendado

- [ ] **Probar el notebook en Google Colab.** Sólo se validó en local (Windows, y un entorno limpio en CPU).
- [ ] **Leer el reporte completo** y la hoja de resultados: deben poder explicar por qué el «95 %» de la ficha no se
  reproduce y por qué el modelo bloquea 27 de 42 prompts benignos en español.
- [ ] **Borrar este archivo** y revisar que el repositorio no incluya `.venv\`.

## Datos útiles para la defensa

- Modelo: `protectai/deberta-v3-base-prompt-injection-v2` (184.4 M de parámetros, Apache 2.0), evaluado **sin reentrenar**.
- Hallazgo principal: la cifra de la ficha es del par (modelo, datos de evaluación), no del modelo.
- Ejecutar de nuevo desde cero: ≈3.5 min de instalación y ≈9 min de notebook en CPU (verificado en entorno limpio).
