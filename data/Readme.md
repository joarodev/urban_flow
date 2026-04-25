
# Observaciones

## Limitaciones
El dataset permitió identificar tanto patrones relevantes como problemas significativos en la calidad de los datos.
En primer lugar, se observó una alta concentración de registros con valores inválidos, representados por la fecha "1932-01-01" y la hora "00:00", los cuales fueron utilizados como valores por defecto durante el proceso de normalización.

## Análisis
A pesar de estas limitaciones, el proceso de limpieza permitió obtener un dataset consistente, eliminando valores nulos, corrigiendo formatos y descartando datos irrelevantes. Esto facilitó el análisis de las infracciones reales, considerando además una tolerancia del 5% sobre la velocidad máxima permitida.
Entre los hallazgos más relevantes, se identificaron patrones de reincidencia en ciertas patentes, diferencias porcentuales de horarios con mas infracciones, cantidad de infracciones por mes, excesos de velocidad en horas 00:00 y con fecha 1935-01-01.

## Conclusión final
En conclusión, el dataset original presentaba múltiples inconsistencias, el trabajo de limpieza y normalización permitió transformarlo en una fuente confiable de información. Este proceso resultó fundamental para garantizar la calidad de los datos y habilitar futuros análisis más avanzados, contribuyendo a la toma de decisiones basada en evidencia en materia de seguridad vial.
