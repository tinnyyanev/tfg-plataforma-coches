# Informe de viabilidad técnica y legal de las fuentes de anuncios

- **Fase:** 1. Investigación y viabilidad
- **Fecha de consulta de todas las fuentes:** 15 de noviembre de 2026
- **Estado:** recomendación del apartado 8 aprobada el 15 de noviembre de 2026. Quedan abiertas las comprobaciones manuales del apartado 9.

> **Nota (2026-12-10):** este informe recoge el estudio de la fase 1. La decisión final del proyecto, tomada después, es recopilar los anuncios con un crawler propio (decisión D18 del PROJECT-BRIEF), sin dataset simulado. Las conclusiones del apartado 8 corresponden al estudio de viabilidad y se conservan como registro de esa fase; el enfoque vigente es el del brief.

## 1. Objetivo y alcance

El anteproyecto fija que la demostración se apoya en un conjunto de datos simulado y que, como mucho, se añadirá una fuente real si antes hay un análisis legal documentado. Este informe es ese análisis. Responde a tres preguntas:

1. ¿Qué vías autorizadas ofrecen los portales de los cuatro países de la demostración (Alemania, Bulgaria, República Checa y España)?
2. ¿Es legal y técnicamente sostenible usar alguno de ellos como fuente real?
3. ¿Qué fuentes oficiales hay para calcular el coste de traer un coche a España y qué nivel de detalle permiten?

No soy jurista y este documento no es un dictamen legal. Es una revisión de las condiciones publicadas por cada portal y de la normativa y jurisprudencia aplicables, hecha con el nivel de detalle razonable para un TFG.

## 2. Cómo se ha hecho y qué limitaciones tiene

Para cada portal se ha intentado leer tres cosas: el fichero `robots.txt`, las condiciones de uso y la documentación de su API o feed, si existe. Para el marco legal se han consultado EUR-Lex y el BOE, y para los costes la AEAT y la DGT.

En el informe uso tres etiquetas para que quede claro de dónde sale cada dato:

- **Verificado:** leído directamente en la página oficial en la fecha de consulta.
- **Verificado en parte:** la página se leyó, pero no entera, o el dato viene de una fuente secundaria.
- **No verificado:** no se ha podido leer la fuente. No se afirma nada sobre su contenido.

Limitaciones importantes:

- La consulta se hizo con una herramienta automática de lectura de páginas. Varios portales la rechazaron (mobile.bg, TipCars, las condiciones de coches.net y parte de cars.bg y Sauto). Que un portal bloquee la lectura automática de sus condiciones ya dice algo sobre su postura, pero no sustituye a leerlas. Esos puntos hay que revisarlos a mano desde un navegador.
- Las condiciones de uso cambian. Lo que aquí se recoge vale para la fecha de consulta.
- No se ha contactado con ningún portal. Todo lo que depende de una respuesta suya (por ejemplo, si darían acceso a su API a un proyecto académico) está sin resolver.

## 3. Marco legal

### 3.1 Derecho *sui generis* sobre bases de datos

La Directiva 96/9/CE protege al fabricante de una base de datos que haya hecho una inversión sustancial en obtener, verificar o presentar su contenido. Le permite prohibir la extracción o la reutilización de la totalidad o de una parte sustancial (art. 7.1). Además, el art. 7.5 dice que tampoco se permite la extracción o reutilización «repetida/s o sistemática/s de partes no sustanciales» cuando va contra la explotación normal de la base de datos. El art. 8.1 reconoce al usuario legítimo el derecho a extraer partes no sustanciales. (Verificado en EUR-Lex; el art. 7.1 y el 7.5 en español a través de las citas literales de las sentencias, el resto en la versión inglesa.)

En España este derecho está en los artículos 133 y siguientes del texto refundido de la Ley de Propiedad Intelectual (Real Decreto Legislativo 1/1996). **No verificado:** la página del BOE devolvía el texto cortado antes de esos artículos, así que no los cito literalmente. Hay que comprobarlos a mano antes de usarlos en la memoria.

Hay tres sentencias del Tribunal de Justicia de la UE que afectan de lleno a un metabuscador:

| Asunto | Qué se discutía | Qué dijo el Tribunal |
|---|---|---|
| **C-202/12, Innoweb contra Wegener** (19-12-2013) | GasPedaal, un metabuscador de anuncios de coches de segunda mano, lanzaba en tiempo real las búsquedas del usuario contra AutoTrack, un portal con unos 190.000-200.000 anuncios. | Quien pone en línea un metabuscador dedicado de ese tipo «está reutilizando la totalidad o una parte sustancial» de la base de datos protegida cuando ofrece un formulario con las mismas funciones, traduce las consultas en tiempo real y presenta los resultados con su propia apariencia agrupando duplicados. (Verificado) |
| **C-762/19, CV-Online Latvia contra Melons** (3-6-2021) | Un buscador especializado copiaba e indexaba anuncios de empleo de otra web y enlazaba a ellos. | Copiar o indexar una parte sustancial de una base de datos accesible en internet y permitir buscar en ella es «extracción» y «reutilización». El fabricante puede prohibirlo si esos actos perjudican su inversión, es decir, «siempre que constituyan un riesgo para las posibilidades de amortización de esa inversión», cosa que debe comprobar el juez nacional. El Tribunal pide un «justo equilibrio» con el interés de usuarios y competidores en acceder a la información (apartados 41 a 47). (Verificado) |
| **C-30/14, Ryanair contra PR Aviation** (15-1-2015) | Una web comparaba vuelos con datos extraídos de la web de Ryanair, en contra de sus condiciones. | Si la base de datos no está protegida ni por derecho de autor ni por el derecho *sui generis*, la Directiva no se aplica y nada impide que su creador «establezca limitaciones contractuales» a su uso por terceros. (Verificado) |

Lo que saco de aquí para el TFG:

- El caso Innoweb es prácticamente el mismo modelo de negocio que EuroAuto (un metabuscador de coches de segunda mano), y el Tribunal lo consideró reutilización. Es el precedente más relevante y conviene citarlo en la memoria.
- CV-Online suaviza algo el criterio, porque exige que haya perjuicio para la inversión del portal. Un metabuscador que redirige al anuncio original podría alegar que le lleva tráfico al portal. Pero eso se decide caso por caso ante un juez y no es una base sólida para un proyecto sin asesoramiento legal.
- Ryanair cierra la otra puerta: aunque un portal no pudiera invocar el derecho *sui generis*, sus condiciones de uso siguen pudiendo prohibir la extracción.

### 3.2 Minería de textos y datos

La Directiva (UE) 2019/790 creó dos excepciones (verificado en la versión inglesa de EUR-Lex):

- **Art. 3:** para organismos de investigación e instituciones de patrimonio cultural, con fines de investigación científica y sobre contenidos a los que tengan acceso lícito.
- **Art. 4:** para cualquiera, pero solo si el titular no se ha reservado expresamente los derechos «de manera adecuada», por ejemplo con medios de lectura mecánica. El considerando 18 aclara que esa reserva puede hacerse con «los metadatos y las condiciones de un sitio web o un servicio» (verificado en español).

En España la transposición está en el Real Decreto-ley 24/2021 (artículo 67, según mis notas). **No verificado:** el BOE devolvía solo el preámbulo.

Mi interpretación, que habría que contrastar: estas excepciones no resuelven el problema de EuroAuto. Primero, porque los portales que he podido leer se reservan expresamente los derechos en sus condiciones (ver apartado 4). Segundo, porque la minería de textos y datos cubre copiar para analizar y sacar patrones, no volver a publicar los anuncios en un buscador propio, que es justo lo que hace un metabuscador.

### 3.3 Protección de datos

Los anuncios de particulares incluyen datos personales (nombre, teléfono, localidad y a veces la matrícula o el bastidor). El RGPD exige, entre otras cosas, una base jurídica para tratarlos y limitarse a los datos necesarios. Esto es conocimiento general de la norma; no lo he contrastado artículo por artículo en esta consulta.

Sirve de referencia cómo lo resuelve un conjunto de datos académico real: el del instituto RWI (apartado 6) declara que no recibe ni el nombre ni los datos de contacto del anunciante, ni la descripción ni las fotos. Si alguna vez se integra una fuente real, lo razonable es seguir ese mismo criterio.

## 4. Análisis por portal

### 4.1 Alemania: mobile.de

| Aspecto | Resultado | Estado |
|---|---|---|
| Titular | mobile.de GmbH, Berlín | Verificado |
| API oficial | Sí. Publica varias: Seller-API, Search-API / Ad-Integration («REST-API to search and download ads»), Ad-Stream, Insights-API y Lead-API | Verificado |
| Quién accede | Hay dos tipos de cuenta. La *Dealer-Account* va ligada a un concesionario y solo ve su propio inventario. La *API-Account* es una cuenta general en la que se pueden activar APIs como la Search-API, y se pide al servicio de atención al cliente («Please contact customer support for activation and credentials») | Verificado |
| Requisitos y precio de la API-Account | La documentación no dice quién puede pedirla, ni si es de pago, ni qué condiciones de uso tiene | No verificado |
| Límites técnicos de la Search-API | Autenticación HTTP básica, máximo de 100 anuncios por página y 2.000 por búsqueda paginada | Verificado |
| Condiciones de uso | AGB del área pública, vigentes desde el 26-1-2024. El § 11.1 («Manipulationen der Fahrzeugsuche, Scraping und Störung der Systemintegrität») solo permite buscar con los formularios de mobile.de y prohíbe extraer, reutilizar o integrar el contenido en otra web, y el uso de «Data Mining, Robots, Grabbing, Scraping». El § 17.1 prohíbe a terceros usar el contenido en otros medios | Verificado (§§ 9 a 19 leídos enteros; §§ 1 a 8 también) |
| Reserva de minería de datos | No cita el § 44b de la ley alemana, pero prohíbe expresamente el *data mining* en el § 11.1 | Verificado |
| `robots.txt` | No bloquea las páginas de resultados para el agente genérico; sí bloquea `/api/` y la paginación. No nombra rastreadores de IA | Verificado |

Los documentos de condiciones específicas de Ad-Integration y Ad-Stream (los PDF de 2016 que aparecen en buscadores) ya no están publicados en esas direcciones, así que no he podido leerlos.

**Valoración:** extraer datos de la web está prohibido de forma expresa. La única vía legítima es la Search-API con una *API-Account*, y no se sabe si se la darían a un estudiante ni en qué condiciones. Solo se puede saber preguntando.

### 4.2 Alemania: AutoScout24

| Aspecto | Resultado | Estado |
|---|---|---|
| Titular | AutoScout24 GmbH, Grünwald | Verificado |
| API oficial | Sí, pero solo para publicar. La *Creation API* sirve para crear, modificar, consultar o borrar anuncios en nombre de concesionarios. La usan los «Datenpartner», que deben ser proveedores informáticos del sector del automóvil (condiciones de 17-4-2024, § 1.2 y § 3.2) | Verificado |
| API para buscar anuncios de terceros | No aparece ninguna en la documentación leída. El portal de desarrolladores no se pudo leer | Verificado en parte |
| Condiciones de uso | AGB para consumidores. El § 8.2 no permite «eine automatisierte Abfrage durch Scripte» ni saltarse el formulario de búsqueda con software. El § 8.3 prohíbe usar los datos para montar una base de datos propia o un servicio de información, y prohíbe enlazar o combinar su base de datos con otras o con «meta-bases de datos» | Verificado (la página indica dos fechas de versión distintas, abril de 2026 y enero de 2025) |
| `robots.txt` | Bloquea para el agente genérico las fichas de anuncio (`/angebote/`), la búsqueda (`/lst?`) y sus APIs internas. Bloquea casi todo a los rastreadores de IA (GPTBot, ClaudeBot, CCBot y otros) | Verificado |

**Valoración:** es el portal más claro en contra. Sus condiciones nombran expresamente el caso de las meta-bases de datos, que es lo que sería EuroAuto. Descartado como fuente directa. Sus datos solo son accesibles de forma legítima a través del conjunto de datos académico del RWI (apartado 6).

### 4.3 Bulgaria: mobile.bg

| Aspecto | Resultado | Estado |
|---|---|---|
| Titular, condiciones de uso, `robots.txt`, API | El sitio rechazó todas las lecturas automáticas (portada, `robots.txt` y condiciones) | No verificado |

**Valoración:** no puedo afirmar nada sobre sus condiciones. Hay que leerlas a mano. El hecho de que rechace cualquier acceso automático, incluso a su `robots.txt`, apunta a que tiene protección contra bots, lo que además lo haría técnicamente frágil como fuente.

### 4.4 Bulgaria: cars.bg

| Aspecto | Resultado | Estado |
|---|---|---|
| Titular | ДЖОБС.БГ ЕООД (JOBS.BG EOOD), Sofía | Verificado |
| Condiciones de uso | Cláusula 3.1: el contenido es propiedad del portal o de sus socios y clientes; se puede usar para buscar vehículos y contactar con vendedores, y no para otros fines sin consentimiento expreso. No hay cláusula específica sobre robots o extracción automática. El documento no lleva fecha | Verificado |
| API o feed | No se menciona en las condiciones. La portada no se pudo leer | Verificado en parte |
| `robots.txt` | No se pudo leer | No verificado |

**Valoración:** no prohíbe el *scraping* con esas palabras, pero la cláusula 3.1 limita el uso a buscar y contactar, y cualquier otro uso necesita permiso. Reutilizar los anuncios en otro buscador queda fuera sin autorización.

### 4.5 República Checa: Sauto.cz

| Aspecto | Resultado | Estado |
|---|---|---|
| Titular | Seznam.cz, a.s., Praga | Verificado |
| Condiciones | «Smluvní podmínky služeb Sauto.cz», vigentes desde el 3-9-2026. Regulan la relación con el anunciante. Prohíben al anunciante usar el contenido para fines distintos de los previstos y reproducirlo por medios mecánicos o electrónicos sin consentimiento escrito. La cláusula 2.23 dice que el operador puede dar acceso a los datos de los anuncios a sus «socios contractuales» | Verificado en parte (se leyó aproximadamente el 70 % del texto) |
| Cláusula sobre robots o extracción por terceros | No se encontró en lo leído. No se pudieron leer las condiciones legales generales de Seznam.cz | Verificado en parte |
| API | Existe una interfaz de importación para que los anunciantes suban sus propios anuncios. Nada indica que permita leer anuncios de otros. La documentación técnica no se pudo leer | Verificado en parte |
| `robots.txt` | El sitio no permite su lectura con la herramienta usada | No verificado |

**Valoración:** no he encontrado una prohibición expresa dirigida a terceros, pero tampoco una vía de lectura autorizada. La falta de prohibición en lo que he leído no equivale a permiso: el derecho *sui generis* se aplica igual y falta por leer el aviso legal general. La cláusula 2.23 sugiere que el acceso a los datos se negocia como acuerdo comercial.

### 4.6 República Checa: TipCars

| Aspecto | Resultado | Estado |
|---|---|---|
| Titular, condiciones de uso, `robots.txt`, API | El sitio rechazó todas las lecturas automáticas | No verificado |

Lo único que se pudo leer es una nota de prensa de 2019 en la que el portal dice tener más de 70.000 anuncios de más de 1.500 vendedores. **Valoración:** sin datos para valorar. Revisar a mano.

### 4.7 España: coches.net

| Aspecto | Resultado | Estado |
|---|---|---|
| Titular y condiciones de uso | Las páginas de aviso legal y condiciones de uso rechazaron la lectura automática. Existe una página titulada «Condiciones generales de uso de coches.net», pero no se pudo leer | No verificado |
| API pública | No se encontró ninguna mención en las páginas leídas | Verificado en parte |
| `robots.txt` | Bloquea para el agente genérico las fichas de anuncio (`/Detail/`), la búsqueda (`/search/*`) y casi todos los filtros. Bloquea por completo unas 40 herramientas de descarga (wget, HTTrack, WebCopier, etc.) | Verificado |

**Valoración:** aunque no he leído las condiciones, el `robots.txt` deja clara la postura: no quiere que se rastreen ni las fichas ni las búsquedas, que es justo lo que necesitaría un metabuscador.

### 4.8 España: Wallapop

| Aspecto | Resultado | Estado |
|---|---|---|
| Titular | Wallapop, S.L.U., Barcelona. Opera en España, Italia y Portugal | Verificado |
| Condiciones de uso | Última revisión del 6-11-2026. La cláusula 3.1.2 (15) obliga a «no extraer de forma sistemática ni reutilizar parte o todo del contenido de la Plataforma» sin consentimiento expreso por escrito, y añade que no se permite «el uso de herramientas o robots de búsqueda» ni la extracción de datos o «minería de datos». La cláusula 3.1.2 (17) prohíbe usar «herramientas de software externas (bots, etc.)». La cláusula 7.1 prohíbe copiar o extraer los contenidos, entre los que incluye las bases de datos | Verificado (leído hasta la cláusula 9.2, aproximadamente el 40 % del documento) |
| API pública | No se menciona en lo leído | Verificado en parte |
| `robots.txt` | Bloquea la búsqueda (`/search`) y cualquier URL con parámetros. Bloquea por completo a más de cien robots con nombre | Verificado |
| Otros | Los anuncios caducan a los dos meses (cláusula 3.2.3). La mayoría de vendedores son particulares, así que el riesgo de datos personales es mayor | Verificado |

**Valoración:** prohibición expresa, con reserva explícita de la minería de datos. Descartado.

## 5. Tabla comparativa

| Portal | País | ¿API de lectura? | ¿Prohíbe la extracción? | `robots.txt` | Viabilidad como fuente real |
|---|---|---|---|---|---|
| mobile.de | DE | Sí, Search-API con cuenta que hay que solicitar | Sí, expresamente (§ 11.1) | Permisivo con los resultados | Solo vía API, y pendiente de que la concedan |
| AutoScout24 | DE | No (solo publicación para socios del sector) | Sí, expresamente, incluidas las meta-bases de datos (§ 8.2-8.3) | Restrictivo | No viable |
| mobile.bg | BG | No verificado | No verificado | No verificado | Sin datos; revisar a mano |
| cars.bg | BG | No consta | Uso limitado a buscar y contactar (cl. 3.1) | No verificado | No viable sin permiso expreso |
| Sauto.cz | CZ | No (solo importación de anuncios propios) | No encontrada para terceros en lo leído | No verificado | No viable sin acuerdo |
| TipCars | CZ | No verificado | No verificado | No verificado | Sin datos; revisar a mano |
| coches.net | ES | No consta | No verificado | Restrictivo | No viable por `robots.txt`; condiciones por leer |
| Wallapop | ES | No consta | Sí, expresamente (cl. 3.1.2) | Restrictivo | No viable |

## 6. Alternativas de datos

| Conjunto de datos | Qué es | Condiciones | Estado |
|---|---|---|---|
| **RWI-GEO-CARMKT** (FDZ Ruhr, RWI – Leibniz Institute for Economic Research) | Anuncios de coches usados de AutoScout24 en Alemania, de enero de 2019 a diciembre de 2024. Unos 30,8 millones de observaciones y 38 variables (precio, kilometraje, marca, modelo, primera matriculación, potencia, combustible, cambio, código postal, entre otras). El RWI obtiene los datos directamente de AutoScout24 | Gratuito para fines científicos y no comerciales. Hay que solicitarlo y firmar un acuerdo de uso; la revisión tarda unos diez días laborables. La descripción del conjunto dice que solo pueden solicitarlo investigadores de instituciones científicas | Verificado |
| Conjuntos de datos de Kaggle sobre coches usados en Alemania | Existen varios (por ejemplo «Germany Used Cars Dataset 2023»), pero no se pudo leer ni su licencia ni su origen | Sin comprobar. Si proceden de extraer datos de un portal en contra de sus condiciones, usarlos arrastra el mismo problema legal | No verificado |

El RWI-GEO-CARMKT es la mejor opción encontrada para lo que pide el brief en el apartado 6.3: basar el conjunto simulado en distribuciones realistas de precio, kilometraje y antigüedad y así evitar una evaluación circular. Tiene dos pegas. Solo cubre Alemania, de modo que para Bulgaria, República Checa y España habría que ajustar las distribuciones con supuestos documentados. Y como alumno de grado no está claro que yo pueda solicitarlo directamente; probablemente tendría que pedirlo el tutor o hacerse a través de la universidad.

Ojo con una cosa: este conjunto serviría para calibrar el simulador, no como «fuente real» del metabuscador. No trae descripciones, fotos ni enlaces a los anuncios, y el acuerdo de uso es para investigación, no para volver a publicar los datos.

## 7. Fuentes oficiales para el coste de importación a España

Esto responde a la pregunta 5 del brief. Solo identifico las fuentes y el detalle que permiten; la calculadora se diseña en una fase posterior.

| Concepto | Fuente | Qué da | Estado |
|---|---|---|---|
| Impuesto de matriculación (IEDMT, modelo 576) | Instrucciones del modelo 576 de la AEAT | Base imponible del vehículo usado: «valor de mercado en la fecha de devengo», con posibilidad de usar tablas de valoración y de descontar los impuestos indirectos residuales si ya estuvo matriculado en el extranjero. Tipos por tramos de CO₂ cuando la comunidad autónoma no ha fijado los suyos (Península y Baleares): 0 % hasta 120 g/km, 4,75 % de 120 a 160, 9,75 % de 160 a 200 y 14,75 % desde 200. Canarias, Ceuta y Melilla tienen tipos distintos. Reducciones para familias numerosas y autocaravanas | Verificado (el documento no lleva fecha) |
| Valor de mercado del vehículo | Orden HAC/1501/2025, de 17 de diciembre (BOE-A-2025-26357), precios medios de venta para 2026 | Tablas oficiales de precios por marca y modelo y porcentajes de depreciación según los años de uso: del 100 % con menos de un año al 10 % con más de doce | Verificado en parte (leído en una fuente secundaria, no en el BOE) |
| IVA | AEAT | Las instrucciones del modelo 576 recogen el criterio de vehículo nuevo: menos de 6 meses desde la primera puesta en servicio o menos de 6.000 km. Las páginas de la AEAT sobre el IVA en compras a otro país de la UE (modelo 309) no se pudieron leer | Verificado en parte |
| Trámite de matriculación | DGT, «Matricular un vehículo proveniente de la UE» | Pasos y documentos: contrato o factura, documentación original, certificado de conformidad, ITV previa con emisión de ficha técnica, justificantes de impuestos (ITP si se compra a un particular, modelo 576), matriculación y seguro. El importe de la tasa aparece en la página como «XX,XX€», sin cifra | Verificado en parte |
| Impuesto de circulación (IVTM) | Cada ayuntamiento | Anual, según la potencia fiscal. No hay una fuente única | No verificado |
| ITV de importación | Estaciones de ITV de cada comunidad | El precio varía por comunidad y estación | No verificado |

Conclusión sobre el detalle viable: el impuesto de matriculación se puede calcular de forma razonablemente fiel con fuentes oficiales, porque depende de datos que el anuncio suele traer (emisiones de CO₂, antigüedad, marca y modelo). El resto de conceptos (tasa de la DGT, ITV, IVTM, ITP, transporte) tendrán que ir como importes orientativos, con la fuente y la fecha a la vista y avisando de que varían por comunidad autónoma o municipio. Quedan por verificar a mano el importe de la tasa de la DGT, el texto de la orden en el BOE y las reglas del IVA y del ITP.

## 8. Conclusiones y recomendación

1. **Ningún portal permite extraer sus anuncios de forma automática.** Los que he podido leer lo prohíben expresamente (mobile.de, AutoScout24, Wallapop) o limitan el uso del contenido a buscar y contactar (cars.bg), y los `robots.txt` de AutoScout24, coches.net y Wallapop bloquean las fichas y las búsquedas. A esto se suma el derecho *sui generis*, con una sentencia (Innoweb) sobre un metabuscador de coches casi idéntico al de este proyecto.
2. **El *scraping* queda descartado para el TFG.** No cumple la condición del brief de ser «legal, compatible con las condiciones aplicables y técnicamente sostenible».
3. **La única vía autorizada que he encontrado es la Search-API de mobile.de**, y depende de que concedan una cuenta. No sé si lo harían ni si tiene coste.
4. **El conjunto simulado sigue siendo la base correcta**, y este estudio lo respalda con argumentos legales que se pueden llevar a la memoria.

**Recomendación (aprobada el 15 de noviembre de 2026):**

- Desarrollar el MVP solo con el conjunto de datos simulado, manteniendo el patrón de adaptadores para poder añadir una fuente real más adelante sin tocar el resto.
- En paralelo, y sin que el proyecto dependa de ello, hacer dos consultas: a mobile.de, para preguntar si conceden una *API-Account* con la Search-API a un proyecto académico y en qué condiciones; y al tutor, para ver si la UAH puede solicitar el RWI-GEO-CARMKT y usarlo para calibrar el simulador.
- Fijar una fecha tope para esas respuestas (por ejemplo, el inicio de la fase 4, Metabuscador). Si para entonces no hay autorización por escrito, el TFG se queda sin fuente real y se explica en la memoria como limitación justificada.

Riesgo de esta recomendación: es posible que el TFG termine sin ninguna fuente real. Creo que es asumible, porque el anteproyecto ya la planteaba como opcional y porque el valor del trabajo está en la normalización, la comparación, el análisis de riesgo y el cálculo de costes, no en el volumen de datos.

## 9. Pendiente de verificar a mano

- [ ] Condiciones de uso y `robots.txt` de mobile.bg.
- [ ] Condiciones de uso y `robots.txt` de TipCars.
- [ ] Condiciones generales de uso de coches.net.
- [ ] `robots.txt` de cars.bg y de Sauto.cz, y aviso legal general de Seznam.cz.
- [ ] Segunda mitad de las condiciones de Wallapop (desde la cláusula 9.2) y último tercio de las de Sauto.cz.
- [ ] Artículos 133 a 136 de la Ley de Propiedad Intelectual y artículo 67 del Real Decreto-ley 24/2021, en el BOE.
- [ ] Texto de la Orden HAC/1501/2025 en el BOE y su anexo de porcentajes de depreciación.
- [ ] Importe vigente de la tasa de matriculación de la DGT y reglas del IVA y del ITP en compras a otro país de la UE.
- [ ] Licencia y origen de los conjuntos de datos de Kaggle, si se quisieran usar.

## 10. Fuentes consultadas

Todas consultadas el 15 de noviembre de 2026.

**Portales**

- mobile.de, `robots.txt`: <https://www.mobile.de/robots.txt>
- mobile.de, AGB del área pública (vigentes desde el 26-1-2024): <https://www.mobile.de/service/pdfs/agbPublic_updated_DE.pdf>
- mobile.de, AGB del área de concesionarios (vigentes desde el 1-4-2025, leídas en parte): <https://www.mobile.de/service/pdfs/mobile.de_AGB-HB_DE.pdf>
- mobile.de, resumen de APIs: <https://services.mobile.de/>
- mobile.de, documentación de la Search-API: <https://services.mobile.de/docs/search-api.html>
- AutoScout24, `robots.txt`: <https://www.autoscout24.de/robots.txt>
- AutoScout24, AGB para consumidores: <https://www.autoscout24.de/unternehmen/verbraucher-agb/>
- AutoScout24, condiciones de la API para socios de datos (17-4-2024): <https://www.autoscout24.de/haendlerportal/agb_api/>
- cars.bg, condiciones de uso: <https://www.cars.bg/?go=home&p=terms>
- Sauto.cz, condiciones contractuales vigentes desde el 3-9-2026: <https://o-seznam.cz/napoveda/sauto/dulezite-pro-vsechny/smluvni-podminky/platne-od-3-9-2026/>
- Sauto.cz, reglas de publicación: <https://o-seznam.cz/napoveda/sauto/dulezite-pro-vsechny/pravidla-inzerce/>
- Sauto.cz, documentación de importación: <https://o-seznam.cz/napoveda/sauto/prihlaseni-firemni-inzerce/importni-dokumentace/>
- TipCars, nota de prensa de 26-6-2019: <https://www.tipcars.com/priloha/1768.pdf>
- coches.net, `robots.txt`: <https://www.coches.net/robots.txt>
- Wallapop, `robots.txt`: <https://es.wallapop.com/robots.txt>
- Wallapop, condiciones de uso (revisión del 6-11-2026): <https://about.wallapop.com/es/condiciones-de-uso/>

**Normativa y jurisprudencia**

- Directiva 96/9/CE, sobre la protección jurídica de las bases de datos: <https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:31996L0009>
- Directiva (UE) 2019/790, sobre derechos de autor en el mercado único digital: <https://eur-lex.europa.eu/legal-content/ES/TXT/HTML/?uri=CELEX:32019L0790>
- Sentencia del TJUE de 19-12-2013, C-202/12, Innoweb: <https://eur-lex.europa.eu/legal-content/ES/TXT/HTML/?uri=CELEX:62012CJ0202>
- Sentencia del TJUE de 15-1-2015, C-30/14, Ryanair: <https://eur-lex.europa.eu/legal-content/ES/TXT/HTML/?uri=CELEX:62014CJ0030>
- Sentencia del TJUE de 3-6-2021, C-762/19, CV-Online Latvia: <https://eur-lex.europa.eu/legal-content/ES/TXT/HTML/?uri=CELEX:62019CJ0762>

**Datos**

- RWI-GEO-CARMKT, página del conjunto de datos: <https://www.rwi-essen.de/en/research-advice/further/research-data-center-ruhr-fdz/data-sets/rwi-geo-carmkt>
- RWI-GEO-CARMKT V2, descripción de los datos (Rahaus y Thiel, agosto de 2025): <https://www.rwi-essen.de/fileadmin/user_upload/RWI/FDZ/FDZ_Datensatzbeschreibung_CARMKT_v2.pdf>
- FDZ Ruhr, solicitud de datos: <https://www.rwi-essen.de/en/research-advice/further/research-data-center-ruhr-fdz/data-request>

**Costes de importación**

- AEAT, instrucciones del modelo 576: <https://www3.agenciatributaria.gob.es/static_files/Sede/Procedimiento_ayuda/G502/instr_mod576.pdf>
- DGT, matricular un vehículo proveniente de la UE: <https://www.dgt.es/nuestros-servicios/tu-vehiculo/matricular-un-vehiculo/matricular-un-vehiculo-extranjero/matricular-un-vehiculo-proveniente-de-la-ue/>
- Orden HAC/1501/2025 (referencia del BOE, no leída directamente): <https://www.boe.es/diario_boe/txt.php?id=BOE-A-2025-26357>
- Resumen de la Orden HAC/1501/2025 en Notarios y Registradores (fuente secundaria): <https://www.notariosyregistradores.com/web/secciones/fiscal/normas-fiscal/precios-medios-de-venta-para-2026-itpyajd-isd-e-impuesto-especial-transporte/>
