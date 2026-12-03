# Chequeo de formato — G1 ClickAula — Informe Final

Archivo: `Entregas/Informe_Final_G1_ClickAula.pdf` · 49 páginas · generado con LibreOffice Writer 24.2 (versión del 01/12, 18:38) · Chequeo: 2026-12-01
Estado: **con 3 puntos menores a corregir**

## Resumen
Esta versión resuelve casi todo lo marcado en el chequeo anterior (versión de las 18:20):
- referencias cruzadas corregidas;
- siglas desarrolladas;
- anglicismos en cursiva en el cuerpo;
- coloquialismos reemplazados;
- párrafo duplicado eliminado;
- viñetas unificadas;
- párrafos de la sección 3.6 justificados;
- celdas de las tablas 7 y 9 sin palabras cortadas;
- enlaces de Drive en una sola línea;
- contradicción de RNF-2 resuelta.

La estructura, la tipografía y los epígrafes siguen en regla. Quedan tres detalles menores y una verificación de contenido sobre la prueba de carga.

## Puntos a corregir

1. **Errata en la p.40, sección 4.2:** «la interfaz descrita en las sección 3.4.3». Debe decir «en la sección 3.4.3».

2. **Unidad sin espacio en la p.17, Tabla 4, fila RT-3:** «5s» debe ser «5 s», con espacio de no separación (Ctrl+Shift+Espacio en Writer). Es la única aparición que quedó sin unificar; la sección 1.2 declara que ese criterio se aplica en todo el documento.

3. **Prefijos RF, RNF y RT sin desarrollar en su primer uso (p.5).** La primera viñeta de la sección 1.2 nombra «RT-2», y la siguiente «RF-4», «RF-7» y «RNF-5». Recién en la p.16 se aclara qué son los requerimientos funcionales y no funcionales, y los de tiempo real no se desarrollan en ningún lugar. Alcanza con una aclaración en la primera mención, por ejemplo: «el requerimiento de tiempo real RT-2», o una frase al inicio de 1.2 como «los requerimientos se identifican como funcionales (RF), no funcionales (RNF) y de tiempo real (RT)».

## Para que lo mire alguien del grupo

- **Prueba de carga de 150 clientes (p.19–20, Tabla 5 y párrafo siguiente). Sigue sin cambios.** El informe dice que la prueba contra la Raspberry Pi se corrió con 30 y con 150 clientes. En la revisión anterior, el historial de la aplicación en la computadora donde se hizo la prueba tenía **una sola ejecución del 01/12**: 30 participantes, 5 preguntas y **150 votos** (30 × 5), sin pérdidas. Hay que confirmar que la corrida de 150 clientes existe y tiene evidencia, por ejemplo la grabación en la carpeta de Drive enlazada en la p.20. Si no existe, hay que corregir la Tabla 5, el párrafo de la p.19–20 y la frase «cinco veces la cantidad comprometida por el Plan».
- **Anglicismos en los títulos.** En el cuerpo ya van en cursiva, pero en los títulos «Protoboard…» (1.3.3), «…del hardware» (2.3), «…del Software…» (3) y «Firmware del pulsador» (3.2) quedaron en redonda. Si los títulos vienen de la plantilla de la cátedra, está bien así; si no, conviene ponerlos también en cursiva para que el criterio sea uniforme.
- **Falsos positivos del detector automático.** Marca «Bibliografía» como ausente y varias tablas con el epígrafe arriba o sin epígrafe. Revisé las páginas: la bibliografía está en la p.46 y las tablas que ocupan dos páginas tienen el epígrafe al final, debajo de la última fila (por ejemplo, la Tabla 8 en la p.25 y la Tabla 10 en la p.30). No requieren cambios.

## Lo que está bien y hay que conservar
- Carátula completa: tipo de entrega, materia, proyecto y grupo, integrantes con legajo, docente y fecha completa.
- Índice general de 42 entradas, idéntico a los títulos en texto y página; índices de figuras y de tablas con las mismas leyendas que los epígrafes.
- 12 figuras y 12 tablas con epígrafe debajo, correlativas y referenciadas desde el texto, incluso las tablas que ocupan dos páginas.
- Referencias cruzadas a secciones correctas en todo el documento.
- Siglas desarrolladas en su primer uso: MQTT, QoS, IoT, CSV, IDE, WAL, DNS y WPA2.
- Anglicismos en cursiva y de manera consistente en el cuerpo: *broker*, *firmware*, *script*, *protoboard*, *hardware*, *software* y *stack*.
- Registro impersonal y técnico, sin coloquialismos; bajas y desvíos declarados con su fundamento.
- Bibliografía de 15 entradas en formato único, con fecha de consulta, todas citadas.
- Enlaces completos y visibles, cada uno en su línea.
- Times equivalente en 12 pt, interlineado 1,5 real (1,72×) y 97 % de líneas justificadas.

## Detalle por criterio
| Criterio | Estado | Observación |
|---|---|---|
| Carátula | ✅ | Completa, con fecha 6 de diciembre de 2026. |
| Índice general y correspondencia con títulos | ✅ | 42 entradas coinciden en texto y página. |
| Índice de figuras / Índice de tablas | ✅ | 12 y 12, con leyendas idénticas a los epígrafes. |
| Epígrafes debajo de figuras y tablas, correlativos con el índice | ✅ | Todos debajo, correlativos y referenciados. |
| Bibliografía | ✅ | 15 entradas, todas citadas, con fecha de consulta. |
| Anexo (opcional) | ✅ | Apéndice A, sin el párrafo duplicado. |
| Números de página | ✅ | En todas las páginas salvo la carátula. |
| Lenguaje: sin 1ª persona ni voseo | ✅ | Sin apariciones. |
| Registro adecuado por sección (siglas, anglicismos, ortografía) | ⚠️ | Una errata (punto 1) y los prefijos RF, RNF y RT sin desarrollar en la p.5 (punto 3). |
| Títulos y subtítulos identificados y jerarquizados | ✅ | Tres niveles consistentes. |
| Fuente Arial / Times New Roman / Libertinus 12 pt | ✅ | Liberation Serif 12 pt (equivalente métrico de Times). |
| Interlineado 1,5 | ✅ | 1,72× el tamaño de fuente. |
| Texto justificado | ✅ | 97 % de las líneas largas; ya no hay páginas marcadas. |
