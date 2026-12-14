# ASPANOA

> Corpus y glosarios sobre el lenguaje en torno al cáncer infantil. Desarollado en el contexto del proyecto financiado por ASPANOA de la Universidad de Zaragoza. Tiene como finalidad la creación de una herramienta de simplificación de texto, para adaptar la información médica a pacientes de la oncología pediátrica.

## Contenido del repositorio

El repositorio contiene tres recursos:

1. **Glosario de términos**: vocabulario relevante extraído del corpus, con su definición.
2. **Glosario de lenguaje recomendado**: expresiones consideradas apropiadas y no apropiadas, con sus alternativas recomendadas.
3. **Metadatos**: información descriptiva de cada documento de origen (fuente, fecha, licencia, etc.).

## Estructura

```
.
├── README.md
├── glosarios/
│   ├── glosario_terminos.[csv/json]
│   └── glosario_lenguaje_recomendado.[csv/json]
├── metadatos/
│   └── metadatos.[csv/json]
└── LICENSE
```

## Descripción de los recursos

### Glosario de términos

Aproximadamente 1580 definiciones, las cuales pueden definir dos tipos información: términos médicos o explicaciones (todo lo que define un proceso, ej. reacción de los niños ante el diagnóstico).

| Campo | Descripción |
|---|---|
| `ConceptId` | URI del término en snomed |
| `Label_en` | Etiqueta completa inglés (snomed) |
| `Label_es` | Etiqueta completa español (snomed) |
| `prefLabel_en` | Etiqueta preferida en inglés (snomed) |
| `prefLabel_es` | Etiqueta prefereida español (snomed) |
| `label` | Nombre |
| `type` | Término o explicación |
| `value` | Definición |
| `document` | Documento en el que se encontró la definición |
| `target` | A quién va dirigido |
| `source` | Indica si la defición se encontró en el corpus o en los glosarios incluidos en los textos mismos. |

**Ejemplo:**

| ConceptId | Label en | Label es | prefLabel en | prefLabel es | label | type | value | document | target | source |
|---|---|---|---|---|---|---|---|---|---|---|
| http://snomed.info/id/1163043008 | Malignant lymphoma (morphologic abnormality) | linfoma maligno (anomalía morfológica) | Malignant lymphoma | linfoma | Linfoma | term | Un tumor del sistema linfático | ASP13 |  | textos |

### Glosario de lenguaje recomendado

Recoge expresiones que se desaconsejan y sus alternativas, con el objetivo de promover un lenguaje respetuoso y preciso al hablar del cáncer infantil.

| Campo | Descripción |
|---|---|
| `no_apropiado` | Expresión que se recomienda evitar |
| `recomendado` | Alternativa recomendada |
| `fuente` | Documento fuente |
| `nivel` | Nivel de complejidad |

**Ejemplo:**

| no_apropiado | recomendado | fuente | nivel |
|---|---|---|---|
| Batalla contra el cáncer infantil | Tratamiento, camino o proceso del cáncer infantil | ASP34 | niños |

### Metadatos

Cada fila describe un documento del corpus de origen.

| Campo | Descripción |
|---|---|
| `id` | Identificador único del documento |
| `titulo` | Título del documento |
| `autor` | Autor o institución |
| `asociacion` | Asociacion de cáncer infnatil implicada en la publicación |
| `año` | Año de publicación |
| `licencia` | Tipo de lincencia del documento |
| `url` | url del documento |
| `tipo` | Tipo de texto |
| `objetivo (propio)` | Público objetivo de la publicación indicado en la misma |
| `avg_inflesz` | Infelsz score calculado con recursos de CLARAMED |
| `complejidad` | Nivel de complejidad de acuerdo al INFLESZ score |
| `inflesz` | Infelsz score y nivel de complejidad correspondiente calculado con https://miguelacm.es/tools/readability-score y https://www.alejandromunoz.es/en/posts/2026/07/spanish-text-readability-calculator/#inflesz-scale-in%c3%a9s-barrio |
| `tipo_texto` | Tipo de texto de acuerdo a la escala de INFLESZ |
| `perspicuidad` | Valor en la escala de Perspicuidad |
| `szigirst-pazos` | Valor en la escala szigrist-pazos |
| `crawford` | Valor en la escala Crawford, que mide la cantidad de años de escolaridad necesarios para entender el texto |
| `garcia_lopez` | Valor en la escala de García López, que mide la edad necesaria para entender un texto |
| `temas` | Etiquetas predeterminadas de temas en los textos |
| `keywords` | Temas específicos, no incluidos en las etiquetas |

## Metodología

El corpus se construyó siguiendo estos pasos:

1. Selección y recopilación de documentos.
2. Detección de temas en los textos.
2. Creación de metadatos.
3. Extracción del texto.
4. Limpieza del texto: eliminación de artefactos de extracción (marcadores de imágenes, números de página, encabezados y pies repetidos), corrección de espacios y puntuación.
5. Creación y anotación de corpus con INCEpTION.
6. Elaboración de los glosarios.
