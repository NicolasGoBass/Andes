# Batchman: calidad y automatización como punto de partida de una estrategia de datos centralizada en Experian DataCrédito Colombia

*Ensayo · Diciembre de 2026*

---

## Introducción

En un buró de crédito, la información es el producto. Cada consulta, cada puntaje y cada reporte que se entrega a un banco, a una empresa o a una entidad del Estado depende de que los datos se hayan recibido, preparado y validado sin errores. En ese contexto, un error de un solo campo puede significar una decisión de crédito equivocada para una persona o una empresa.

Este ensayo parte de un caso real: **Batchman**, un ecosistema digital construido por el equipo de Batch de Experian DataCrédito Colombia para automatizar la preparación de insumos y asegurar la calidad de los procesos por lotes. A partir de este caso se plantea una propuesta de estrategia de datos, los retos que implica, la forma de gestionar el cambio y las consideraciones legales que exige el marco colombiano. El alcance no pretende cubrir toda la compañía: se centra en lo que abarca el proyecto y en los procesos que lo rodean.

---

## 1. Presentación de la empresa

Experian es una compañía global de información y analítica, listada en la Bolsa de Londres y con sede en Dublín, con presencia en más de 30 países y alrededor de 22.000 empleados. En Colombia opera como **Experian DataCrédito**, uno de los principales operadores de información financiera y crediticia del país, con más de cuatro décadas de historia en el mercado local.

La compañía recibe información de sus clientes y aportantes (bancos, cooperativas, empresas del sector real, telecomunicaciones y entidades del Estado) sobre el comportamiento de pago de personas naturales (PN) y personas jurídicas (PJ). Con esa información construye historiales de crédito, puntajes, modelos de riesgo y soluciones de prevención de fraude, que se complementan con fuentes como listas restrictivas internacionales (OFAC o "lista Clinton", Interpol) y listas de personas expuestas políticamente (PEP).

### 1.1 Propuesta de valor y objetivos empresariales

La propuesta de valor de Experian DataCrédito se puede resumir en una idea: **ayudar a que las decisiones de crédito y de negocio sean más justas, rápidas y seguras**, tanto para quien presta como para quien recibe el crédito. Esto se traduce en:

- **Para las empresas y entidades financieras**: información confiable para otorgar crédito, gestionar cartera, prevenir fraude y cumplir con la regulación.
- **Para las personas**: acceso a su historial, herramientas para entender y mejorar su comportamiento crediticio y, con ello, mayor inclusión financiera.
- **Para el país**: un sistema de información que reduce el riesgo y facilita el acceso al crédito formal.

Los objetivos empresariales que se derivan de esa propuesta son la calidad y oportunidad de la información, la innovación en analítica, la eficiencia operativa y el cumplimiento regulatorio. Para un buró, la confianza no es un atributo deseable: es la condición para existir.

### 1.2 Capacidades de recursos humanos, tecnológicos y culturales

**Talento humano.** La compañía cuenta con equipos especializados en ingeniería de datos, analítica, riesgo, tecnología y cumplimiento. El área de Batch, donde nace Batchman, es un equipo de la Vicepresidencia de Operaciones que procesa información delicada por lotes: recibe los archivos de los clientes, prepara los insumos, valida su calidad y entrega los resultados. Es un equipo con un conocimiento profundo de cientos de procesos, muchos parecidos entre sí, pero ninguno intercambiable.

**Tecnología.** Experian trabaja bajo un **modelo federado**: existen herramientas corporativas que gestionan permisos, tráfico, credenciales y seguridad, y cada equipo tiene acceso controlado a servidores *on-premise* Unix y Windows y a servicios en la nube de AWS. Este modelo protege la información, aunque cualquier permiso adicional requiere una justificación formal y puede tardar hasta una semana. A la vez, la compañía está retirando tecnologías heredadas como SAS, Teradata y COBOL, que han dado lugar a procesos largos y poco centralizados, y está migrando hacia plataformas modernas como Amazon Redshift. A esto se suma JARVIS®, la plataforma corporativa de inteligencia artificial.

**Cultura.** La cultura de Experian se apoya en la calidad, la seguridad y la responsabilidad con los datos. Existe además una práctica de documentación procedimental en Confluence que el equipo ha construido durante años. Esa base cultural, en la que el rigor es la norma, es el terreno sobre el que una iniciativa como Batchman puede crecer.

---

## 2. Propuesta de estrategia de datos

La estrategia que se propone tiene un principio rector: **la calidad primero**. Toda la información que entra y sale de la compañía debe ser verificable, trazable y entregada a tiempo. Sobre ese principio se busca pasar de procesos dispersos, con mucha intervención manual, a un modelo **centralizado, automatizado y gobernado**, sin perder la flexibilidad que da el modelo federado.

### Tipos de puntos de información

| Punto de información | Ejemplos | Papel en la estrategia |
| --- | --- | --- |
| Clientes y aportantes | Bancos, cooperativas, empresas, entidades del Estado | Envían los reportes de comportamiento de pago de PN y PJ |
| Fuentes externas de control | Listas restrictivas (OFAC, Interpol), listas PEP | Enriquecen y protegen los procesos de prevención y cumplimiento |
| Fuentes internas | Bases históricas, resultados de procesos anteriores, estadísticas | Permiten comparar, detectar desviaciones y aprender del pasado |
| Conocimiento documental | Procedimientos, checklists y programas en Confluence | Alimentan al asistente de IA y estandarizan la operación |
| Consumidores de la información | Clientes que reciben entregables, áreas internas, titulares | Reciben productos de datos con calidad certificada |

### Tipos de datos a trabajar

- **Datos estructurados**: archivos planos de ancho fijo o delimitados, archivos de Excel, Parquet y tablas en bases de datos. Son la mayor parte del volumen.
- **Datos de referencia**: catálogos, dominios válidos, listas restrictivas y tablas de equivalencia.
- **Metadatos y estadísticas de calidad**: conteos, sumas, completitud, distribución de valores y medidas de estabilidad como el PSI. En Batchman, cada validación genera miles de métricas que se guardan como historia.
- **Conocimiento no estructurado**: la documentación de procesos, que se aprovecha mediante IA para responder preguntas de la operación.

Todos estos datos incluyen información personal y financiera sensible, por lo que la clasificación y el control de acceso son parte de la estrategia desde el diseño.

### Procesos de analítica a utilizar

1. **Analítica descriptiva y de calidad**: validar estructura, tipos, dominios y completitud de cada archivo antes y después de procesarlo.
2. **Analítica comparativa**: confirmar que dos salidas son idénticas aunque provengan de plataformas distintas. Es clave para la migración desde SAS y Teradata.
3. **Detección de anomalías**: identificar valores atípicos, correlaciones inesperadas y cambios bruscos mes a mes.
4. **Analítica exploratoria y BI**: tableros que recomiendan las variables más relevantes y permiten entender tendencias.
5. **Inteligencia artificial acotada**: modelos enfocados en el contexto del negocio, de bajo costo y con menor riesgo de alucinación, usados para consultar conocimiento, acelerar el diseño de reportes y guiar al usuario.

### Métodos de distribución

- **Entregables de archivo** para clientes (planos, Excel, Parquet), generados a partir de reglas y plantillas estándar.
- **Tableros portables** en HTML que llevan sus datos resumidos y se pueden compartir sin depender de la fuente original.
- **Repositorio compartido de programas y reglas**, de modo que todos los analistas usen la misma lógica.
- **Certificados de calidad** como evidencia de que un proceso cumple sus reglas o de que una migración no alteró los resultados.

### Características de infraestructura

La infraestructura propuesta aprovecha lo que ya existe y lo combina con componentes nuevos:

- **Procesamiento local seguro** en el escritorio de cada analista (ABRA, construido en Rust), con base de datos cifrada y doble cifrado de credenciales. Así el procesamiento pesado no depende de servidores saturados.
- **Un servidor colaborativo** (ABRA Server) que centraliza programas, reglas, estadísticas y tareas programadas.
- **Servidores on-premise y servicios de AWS** ya autorizados en el modelo federado, incluido Redshift como destino de la migración.
- **Plataforma corporativa de IA** (JARVIS®) y documentación existente en Confluence.

### Flujos de información

```
Clientes y fuentes externas
        │  archivos de entrada
        ▼
Recepción ──► Validación de entrada ──► Preparación de insumos ──► Procesamiento (ETL)
                  (reglas de calidad)        (programas estándar)        │
                                                                         ▼
Entrega al cliente ◄── Certificación ◄── Comparación y análisis ◄── Validación de salida
                                                │
                                                ▼
                                Estadísticas históricas (servidor colaborativo)
                                → detección de anomalías y mejora continua
```

El flujo deja claro dónde actúa la estrategia: en los extremos del proceso, justo antes y justo después del ETL. Esos son los puntos con más intervención manual y donde nacían la mayoría de los errores.

---

## 3. Caso de uso inicial: Batchman

### Qué dolor está solucionando

El área de Batch gestiona cientos de procesos por lotes con un margen de error de cero. Antes de Batchman, la entrada y la salida de cada proceso dependían de comandos en consola, macros antiguas y revisiones manuales. Esto generaba:

- **Demoras**: ciclos largos desde la recepción del archivo hasta la entrega.
- **Reprocesos**: errores que obligaban a corregir, volver a ejecutar y revisar de nuevo. El año anterior a la implementación se registraron **8 reprocesos**.
- **Incertidumbre**: dificultad para garantizar que cada archivo entregado fuera correcto.
- **Dependencia de personas**: el conocimiento estaba en la experiencia de cada analista y no en la herramienta.

### A quién le soluciona el dolor

- **A los analistas de Batch**, que pasan de herramientas dispersas a un solo entorno seguro e intuitivo.
- **A los clientes** (bancos, empresas y Estado), que reciben resultados a tiempo y sin sorpresas.
- **A la compañía**, que protege su reputación, cumple sus acuerdos de nivel de servicio y obtiene evidencia para certificar la migración tecnológica.

### Qué busca lograr

Batchman busca mover dos palancas de forma transversal en todos los procesos: **automatización** y **calidad**. Se compone de tres piezas:

- **ABRA**, la aplicación de escritorio donde se diseñan programas de transformación, reglas de calidad, comparaciones y tableros.
- **ABRA Server**, el centro colaborativo que comparte programas, guarda estadísticas y programa tareas.
- **B-batch**, un agente de IA soportado por JARVIS® que responde con el conocimiento de los procesos documentados en Confluence.

### Hipótesis y experimento

**Hipótesis**: si la preparación de insumos y los controles de calidad se ejecutan con reglas explícitas, reutilizables y automatizadas, entonces se reduce el tiempo del ciclo y se eliminan los reprocesos, sin aumentar el riesgo.

**Experimento**: durante la implementación, los procesos seleccionados se ejecutaron **en paralelo** con el método tradicional (manual y con artefactos Java) y con Batchman, comparando tiempos y resultados. Los resultados observados fueron:

| Indicador | Resultado |
| --- | --- |
| Tiempo de preparación de insumos | 80% menos |
| Controles de calidad sobre grandes volúmenes | 70% más rápidos |
| Reprocesos | De 8 el año anterior a 0 este año |
| Acuerdos de nivel de servicio (ANS) | Se están cumpliendo |

La hipótesis se considera validada para los procesos evaluados. El siguiente paso es extenderla a más procesos y a la certificación de la migración hacia Redshift.

### Presupuesto de alto nivel y objetivos financieros

El proyecto se diseñó con la filosofía de **reutilizar primero y construir después**, por lo que su costo principal es el tiempo del equipo. El siguiente presupuesto es **una estimación ilustrativa** que debe validarse con las cifras internas de la compañía:

| Rubro | Supuesto | Costo estimado |
| --- | --- | --- |
| Equipo de desarrollo y analítica | 2 a 3 personas con dedicación parcial durante 12 meses | Principal rubro del proyecto |
| Infraestructura | Servidores y servicios ya existentes en el modelo federado | Costo incremental bajo |
| Inteligencia artificial | JARVIS® como plataforma corporativa existente | Sin licencia adicional |
| Software de base | Componentes de código abierto (Rust, motores analíticos embebidos) | Sin licencia |
| Capacitación y adopción | Sesiones internas, guías y acompañamiento | Bajo |

**Objetivos financieros esperados:**

1. **Ahorro de horas operativas**: con un 80% menos de tiempo en preparación de insumos y un 70% en controles de calidad, la capacidad liberada puede dedicarse a tareas de mayor valor. Fórmula de referencia: *horas mensuales del proceso × % de reducción × costo por hora*.
2. **Costo evitado de reprocesos**: cada reproceso implica horas de corrección, posibles penalidades por incumplimiento y riesgo reputacional. Pasar de 8 a 0 reprocesos es un ahorro directo.
3. **Apoyo al retiro de licencias heredadas**: al certificar con evidencia que los procesos migrados producen lo mismo, Batchman acelera la salida de SAS y Teradata, cuyas licencias y mantenimiento tienen un costo alto.
4. **Retorno de la inversión**: dado que la infraestructura y la IA son reutilizadas, se espera recuperar la inversión dentro del primer año de operación plena.

---

## 4. Retos tecnológicos, de negocio y de talento humano

### Retos tecnológicos

- **Convivencia con tecnologías heredadas**: mientras SAS, Teradata y COBOL sigan activos, hay que operar en dos mundos a la vez y garantizar que ambos den el mismo resultado.
- **Tiempos de los permisos en el modelo federado**: cada acceso nuevo requiere justificación y puede tardar hasta una semana, lo que obliga a planear con anticipación.
- **Volumen y variedad**: cientos de procesos con formatos distintos exigen reglas flexibles, no código a la medida para cada caso.
- **Madurez desigual de los componentes**: algunas capacidades están más maduras que otras, y hay que priorizar sin frenar la operación.
- **Integración con otras herramientas**: el siguiente paso es conectar con plataformas operativas como Bizagi.

### Retos de negocio

- **Riesgo cero durante la transición**: el negocio no puede detenerse mientras se cambia la forma de trabajar.
- **Demostrar valor con cifras**: la inversión en calidad suele ser invisible cuando funciona. Por eso es clave medir tiempos, reprocesos y cumplimiento de ANS.
- **Escalar a otras áreas** sin perder el control de la lógica compartida.

### Retos de talento humano

- **Resistencia al cambio**: como en toda transformación, algunas personas prefieren los métodos que conocen. En este caso, la resistencia ha ido cediendo porque la herramienta evita errores que antes se cometían de forma manual.
- **Nuevas habilidades**: los analistas pasan de ejecutar comandos a diseñar reglas y programas, lo que exige formación.
- **Concentración del conocimiento**: el conocimiento técnico de la herramienta no puede quedar en pocas personas. Se necesita documentación, entrenamiento y un modelo de contribución.

---

## 5. Gestión del cambio, equipo, liderazgo y metodología

Esta propuesta no pretende transformar toda la compañía. Su alcance es el área de Batch y los procesos que la rodean: la recepción de archivos de clientes, los equipos que consumen sus entregables, el equipo de migración tecnológica y las áreas de seguridad y cumplimiento que deben aprobar cada paso.

### Gestión del cambio

El cambio se ha gestionado con un enfoque de **adopción por evidencia**, más que por imposición. Siguiendo un modelo como ADKAR (conciencia, deseo, conocimiento, habilidad y refuerzo):

1. **Conciencia**: mostrar con datos el costo de los errores manuales y los reprocesos.
2. **Deseo**: involucrar a los analistas en el diseño, para que la herramienta resuelva sus propios dolores.
3. **Conocimiento**: guías, el asistente integrado y B-batch, que responde con la documentación del propio equipo.
4. **Habilidad**: acompañamiento en los primeros procesos y ejecución en paralelo para generar confianza.
5. **Refuerzo**: compartir los resultados (80%, 70%, cero reprocesos) y reconocer a quienes adoptan la herramienta.

El factor que más ha acelerado la adopción es sencillo: **quien usa la herramienta comete menos errores**. Cuando la ventaja es visible en el trabajo diario, la resistencia disminuye por sí sola.

### Equipo

- **Líder del producto**: define la prioridad de las capacidades y es el puente con el negocio.
- **Desarrolladores y analistas de datos**: construyen y mantienen las capacidades.
- **Usuarios referentes** dentro de Batch: prueban, proponen mejoras y apoyan a sus compañeros.
- **Aliados transversales**: seguridad de la información, cumplimiento, el equipo de migración y los responsables de la infraestructura.

### Liderazgo

Se propone un **liderazgo de servicio y de ejemplo**: el líder no solo define la visión, también resuelve los obstáculos del equipo (permisos, prioridades, recursos) y muestra con hechos que el cambio funciona. Esto implica escuchar a quienes se resisten, porque sus objeciones suelen señalar riesgos reales.

### Metodología

Se trabaja con **metodologías ágiles** adaptadas a un entorno regulado:

- **Iteraciones cortas** con entregas funcionales, priorizadas por el impacto en la operación.
- **Ejecución en paralelo** antes de reemplazar cualquier proceso, para validar sin riesgo.
- **Criterios de "terminado"** que incluyen calidad, seguridad y documentación.
- **Indicadores de seguimiento**: tiempo de ciclo, reprocesos, cumplimiento de ANS y número de procesos cubiertos.
- **Modelo de contribución interna** (InnerSource) como meta, para que otras áreas puedan reutilizar y mejorar la herramienta.

---

## 6. Capacidades, retos y requisitos legales

### Marco colombiano aplicable

Como operador de información financiera, Experian DataCrédito se rige principalmente por:

- **Ley 1266 de 2008** (habeas data financiero), que regula la administración de la información financiera, crediticia y comercial, y los derechos de los titulares.
- **Ley 2157 de 2021** ("borrón y cuenta nueva"), que modificó la anterior en aspectos como los tiempos de permanencia de la información negativa y la comunicación previa al titular.
- **Ley 1581 de 2012** y el **Decreto 1377 de 2013** (hoy compilado en el Decreto 1074 de 2015), sobre protección de datos personales.
- **La supervisión de la Superintendencia de Industria y Comercio (SIC)** en materia de protección de datos, junto con las normas de prevención de lavado de activos que aplican a sus clientes del sector financiero (como el SARLAFT), que explican el uso de listas restrictivas y PEP.

Experian ya cuenta con este marco implementado y actualizado. **Batchman no recolecta información adicional**: trabaja sobre la misma información que la compañía ya administra bajo sus políticas, con las mismas autorizaciones y controles. Su papel es mejorar cómo se procesa y se verifica.

### Capacidades frente a los requisitos

| Requisito | Capacidad del proyecto |
| --- | --- |
| Veracidad y calidad de la información | Reglas explícitas de calidad, validación antes y después de cada proceso y certificación con evidencia |
| Seguridad y confidencialidad | Procesamiento local cifrado, doble cifrado de credenciales y acceso solo a fuentes autorizadas |
| Trazabilidad | Historia de estadísticas y resultados de cada validación en el servidor colaborativo |
| Finalidad y uso autorizado | Sin nuevas fuentes ni nuevos usos; se trabaja dentro del modelo federado y sus permisos |
| Uso responsable de la IA | Modelos acotados, conocimiento propio y cálculos hechos por la herramienta, no por la IA |

### Retos

- **La IA debe ser explicable y controlada**: aunque los modelos son acotados, el área legal debe tener claro qué datos ven, qué generan y quién responde por el resultado.
- **Conservar la evidencia**: la certificación de procesos y de la migración debe poder auditarse.
- **Cambios regulatorios**: la herramienta debe adaptarse rápido cuando cambien las reglas, por ejemplo en tiempos de permanencia o en formatos de reporte.

### Estrategias para integrar a los equipos legales

1. **Privacidad desde el diseño**: involucrar a legal y cumplimiento al inicio de cada capacidad nueva, no al final.
2. **Fichas de uso de datos**: documentar en lenguaje sencillo qué información usa cada módulo, para qué y con qué controles.
3. **Comité de revisión periódico** con legal, seguridad y el equipo del proyecto, para revisar cambios y riesgos.
4. **Reglas regulatorias como reglas de calidad**: convertir requisitos legales en reglas automáticas que la herramienta verifica en cada proceso.
5. **Evidencia lista para auditoría**: reportes de validación y certificados que respalden el cumplimiento ante cualquier revisión.

---

## 7. Cómo cambió mi visión frente a liderar tecnología y valor agregado

Al iniciar este proyecto, mi visión de la tecnología estaba centrada en la herramienta: hacer algo rápido, potente y bien construido. Con el tiempo entendí que **la tecnología solo genera valor cuando la gente la adopta** y cuando resuelve un dolor concreto que el negocio puede medir.

Aprendí que liderar tecnología no es tener todas las respuestas técnicas, sino **conectar a las personas con un propósito**. Las cifras del 80% y del 70% no se lograron solo con código: se lograron cuando los analistas confiaron en la herramienta porque vieron que evitaba sus propios errores. La resistencia al cambio, que al principio parecía un obstáculo, terminó siendo una fuente de mejoras, porque cada objeción señalaba algo que había que resolver.

También cambió mi forma de ver la innovación. En una empresa con un modelo federado y un marco regulatorio exigente, innovar no significa empezar de cero, sino **reutilizar primero y construir después**: aprovechar JARVIS®, la documentación de años, las reglas de negocio existentes y la infraestructura disponible, y sobre eso agregar lo que falta. La inteligencia artificial tiene un lugar importante, pero bien acotada y al servicio de la calidad, no como protagonista por sí misma.

Por último, entendí que el valor agregado de un líder de tecnología está en **hacer visible lo invisible**. La calidad bien hecha no se nota; lo que se nota son los errores. Por eso medir, comunicar y celebrar los resultados es tan importante como construir la solución. Hoy veo la tecnología como un medio para que el equipo trabaje con más confianza, para que los clientes reciban información sin sorpresas y para que la compañía cumpla su promesa de confianza.

---

## Conclusión

Batchman demuestra que una estrategia de datos no tiene que empezar con un proyecto gigante. Puede empezar en el punto donde el dolor es más claro: la entrada y la salida de los procesos, donde la calidad se juega todos los días. Con un principio rector (la calidad primero), dos palancas (automatización y calidad) y una filosofía de reutilizar antes de construir, el caso ya muestra resultados medibles y abre el camino para centralizar procesos, retirar tecnologías heredadas y escalar a otras áreas dentro del marco legal colombiano.

---

### Referencias

- Experian plc. Información corporativa pública (www.experianplc.com).
- Experian Colombia. DataCrédito (www.datacreditoempresas.com.co y www.midatacredito.com).
- Congreso de la República de Colombia. Ley 1266 de 2008, Ley 1581 de 2012 y Ley 2157 de 2021.
- Ministerio de Comercio, Industria y Turismo. Decreto 1377 de 2013, compilado en el Decreto 1074 de 2015.
- Superintendencia de Industria y Comercio (www.sic.gov.co).
- Documentación interna del proyecto Batchman (Batch · VP DOS, Experian DataCrédito Colombia).
