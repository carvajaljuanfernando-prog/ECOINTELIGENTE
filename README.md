# Eco TT — Dictado inteligente

Plataforma de dictado, redacción e informe en PDF para ecocardiograma transtorácico.
Dr. Juan Fernando Carvajal — Cardiólogo.

**Abrir la aplicación:** https://carvajaljuanfernando-prog.github.io/eco-dictado/

## Flujo

1. **Captura por dictado** — siguiendo el orden de adquisición: PLAX → PSAX → Apical → Subcostal → Supraesternal. Se dice la medición y el valor («diastólico 48», «tapse 18», «insuficiencia mitral leve»).
2. **Hallazgos** — cada sección marca con ★ lo que sugieren las mediciones; se elige el hallazgo y queda redactado, editable.
3. **Informe y PDF** — conclusiones generadas con los hallazgos elegidos, vista previa y exportación.

## Dictado

- Solo acepta *medición conocida + valor dentro de rango fisiológico*; la conversación de la sala se ignora.
- Órdenes: «siguiente vista», «vista anterior», «vista apical», «borrar», «terminar dictado».
- Clic en la pista «…» de una casilla para enseñar una palabra propia.
- Requiere **Chrome o Edge** y HTTPS (GitHub Pages). El reconocimiento de voz del navegador procesa el audio en servidores externos: dictar solo mediciones, no datos de identificación del paciente.

## Cálculos y referencias

SC (Du Bois), masa VI (Devereux/ASE), grosor relativo de pared y patrón geométrico, E/A, E/e', volumen AI indexado, AVA por continuidad, área mitral por PHT, PAD por VCI, PSAP, PAP media por tiempo de aceleración, TAPSE/PSAP.
Referencias: ASE/EACVI 2015 (cuantificación de cavidades), ASE/EACVI 2016 (función diastólica), ESC/ERS 2022 (probabilidad de hipertensión pulmonar).

## Datos

Archivo único `index.html`, sin servidor ni dependencias. El estudio en curso, los datos del médico y las palabras aprendidas se guardan únicamente en el navegador (localStorage).

## Aviso

Herramienta de apoyo para uso profesional. Las sugerencias y el texto generado deben ser revisados por el médico que firma el informe.

© 2026 Juan Fernando Carvajal Estupiñán. Todos los derechos reservados.
