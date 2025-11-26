# el-martillo-ocr-gabriel

El Martillo OCR – Digitalización de una Página Histórica

Este repositorio contiene la digitalización y análisis de una página del periódico El Martillo (Chiclayo, 1903–1919), utilizando OCR con la API de Claude.

⸻

Objetivo
	•	Transcribir una página escaneada del periódico.
	•	Limpiar y estructurar el texto en un CSV.
	•	Generar una visualización simple.
	•	Elaborar un breve análisis del contenido.

⸻

Datos

Página seleccionada:
El Martillo – 5 de Febrero de 1903
Fuente:
https://fuenteshistoricasdelperu.com/2020/12/06/el-martillo-chiclayo-1903-1919/

Archivo utilizado:

data/el_martillo/page_01.png


⸻

Proceso OCR

El OCR se realizó con Claude 3 Haiku.
Inicialmente intenté generar un CSV directamente, pero falló por límites de tokens y por el deterioro del documento.
La solución fue:
	1.	Transcribir el texto completo sin clasificar.
	2.	Pedir a Claude que lo estructure en bloques.
	3.	Convertir esos bloques en un CSV final.

⸻

Dataset generado

Archivo:

data/el_martillo_structured.csv

Columnas:
	•	date
	•	issue_number
	•	headline
	•	section
	•	type
	•	text_excerpt

Debido al estado físico de la página, solo se recuperaron dos bloques completos.

⸻

Breve insight

El artículo principal trata sobre el desarrollo del periodismo en el norte del Perú y la importancia cultural de la prensa regional. El ejercicio mostró que el OCR en documentos antiguos depende mucho de la calidad del escaneo y requiere procesar el texto en etapas para evitar errores.

⸻
