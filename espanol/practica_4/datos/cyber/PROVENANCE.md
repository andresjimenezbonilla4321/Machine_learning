# Reto A — clasificación de intrusiones de red: procedencia y condiciones de uso

## Fuente y atribución

| Campo | Valor |
|---|---|
| Conjunto de datos | **TON_IoT Network dataset** |
| Entidad | **UNSW Canberra at ADFA**, Cyber Range and IoT Labs |
| Investigador principal | **Dr Nour Moustafa** |
| Página del proyecto | <https://research.unsw.edu.au/projects/toniot-datasets> |
| Condiciones | Uso libre para **investigación académica a perpetuidad**; el uso comercial requiere permiso de los autores; **los usuarios deben citar los ocho artículos que indica la página del proyecto** |
| Subconjunto usado | `Train_Test_Network` (`train_test_network.csv`) |

**La asignatura no generó estos datos y no afirma haberlos generado.** El
reto es propio de la asignatura en su *construcción* — selección de características, eliminación de atajos
con fuga de información, muestreo determinista, partición consciente de los grupos, convención del objetivo y partición
final oculta — y en nada más.

## Obligación de cita — las ocho referencias exigidas

Las condiciones de uso de TON_IoT, tal como aparecen en la página oficial del proyecto
<https://research.unsw.edu.au/projects/toniot-datasets>, son (cita literal en inglés):

> *"Free use of the TON_IoT datasets for academic research purposes is hereby granted in
> perpetuity. Use for commercial purposes is allowable after asking the author, Dr Nour
> Moustafa."*

y, en la misma página:

> *"For the academic/public use of these datasets, the authors have to cities the following
> papers"*

**Fuente de la lista de abajo: la página oficial del proyecto TON_IoT de UNSW indicada arriba.** Las ocho
referencias se transcribieron de esa página, no se reconstruyeron de memoria. Cualquier trabajo que use
estos datos — incluido cada entregable de las Prácticas 2–5 que presente un resultado del Reto A —
debe citar las ocho.

1. Moustafa, Nour. "A new distributed architecture for evaluating AI-based security systems
   at the edge: Network TON_IoT datasets." *Sustainable Cities and Society* (2021): 102994.
2. Booij, Tim M., Irina Chiscop, Erik Meeuwissen, Nour Moustafa, and Frank T. H. den Hartog.
   "ToN IoT — The role of heterogeneity and the need for standardization of features and
   attack types in IoT network intrusion datasets." *IEEE Internet of Things Journal* (2021).
3. Alsaedi, Abdullah, Nour Moustafa, Zahir Tari, Abdun Mahmood, and Adnan Anwar. "TON_IoT
   telemetry dataset: a new generation dataset of IoT and IIoT for data-driven Intrusion
   Detection Systems." *IEEE Access* 8 (2020): 165130–165150.
4. Moustafa, Nour, M. Keshk, E. Debie and H. Janicke. "Federated TON_IoT Windows Datasets for
   Evaluating AI-Based Security Applications." *2020 IEEE 19th International Conference on
   Trust, Security and Privacy in Computing and Communications (TrustCom)*, 2020,
   pp. 848–855, doi: 10.1109/TrustCom50675.2020.00114.
5. Moustafa, Nour, M. Ahmed and S. Ahmed. "Data Analytics-Enabled Intrusion Detection:
   Evaluations of ToN_IoT Linux Datasets." *2020 IEEE 19th International Conference on Trust,
   Security and Privacy in Computing and Communications (TrustCom)*, 2020, pp. 727–735,
   doi: 10.1109/TrustCom50675.2020.00100.
6. Moustafa, Nour. "New Generations of Internet of Things Datasets for Cybersecurity
   Applications based Machine Learning: TON_IoT Datasets." *Proceedings of the eResearch
   Australasia Conference, Brisbane, Australia*. 2019.
7. Moustafa, Nour. "A systemic IoT-Fog-Cloud architecture for big-data analytics and cyber
   security systems: a review of fog computing." *arXiv preprint* arXiv:1906.01055 (2019).
8. Ashraf, Javed, Marwa Keshk, Nour Moustafa, Mohamed Abdel-Basset, Hasnat Khurshid,
   Asim D. Bakhshi, and Reham R. Mostafa. "IoTBoT-IDS: A Novel Statistical Learning-enabled
   Botnet Detection Framework for Protecting Networks of Smart Cities." *Sustainable Cities
   and Society* (2021): 103041.

## Cómo se obtuvieron los ficheros de la asignatura

El original lo **proporcionó el profesor** como copia del subconjunto `Train_Test_Network` de UNSW.
**No se descargó nada, no se reconstruyó nada y no se usó ningún conjunto de datos sustituto.**
La distribución usada no tiene columna `ts`.

| Fichero | Bytes | SHA-256 |
|---|---:|---|
| `train_test_network.csv` (origen, **no distribuido**) | 29,902,775 | `26ddc513552de36de6428b2e578efaed2b57504c716dfba847cc0109a64e1974` |

Forma: 211.043 filas × 44 columnas.

### La construcción, tal como se aceptó en DEC-077 §A

1. **Solo se conservan once predictores de comportamiento**:
   `proto`, `service`, `conn_state`, `duration`, `src_bytes`, `dst_bytes`, `missed_bytes`,
   `src_pkts`, `src_ip_bytes`, `dst_pkts`, `dst_ip_bytes`.
2. **Se elimina `label`.** Es una función determinista de la clase y daría la
   respuesta a cualquier modelo que la viera.
3. **Se eliminan `src_ip`, `dst_ip`, `src_port` y `dst_port`.** La identidad de la captura no es
   comportamiento: en esta captura la mayoría de valores de dirección corresponden exactamente a una clase, así que un modelo que
   los recibe aprende el entorno de pruebas en lugar del ataque. Por el mismo motivo se eliminan veintisiete artefactos casi constantes
   del entorno de pruebas (`ssl_*`, `http_*`, `weird_*` y DNS) — reflejan
   la captura, no el tráfico.
4. **Eliminación de duplicados sobre el `(X, y)` seleccionado exacto** (DEC-077 §A, pregunta C-1).
5. **Un tope de 6.000 filas por clase** cuando la clase tiene tantas, aplicado con la semilla de la asignatura
   **2627**. Sin síntesis, sin sobremuestreo, sin eliminar ninguna clase.
6. **Se conservan las diez clases**, incluida `ransomware`, rara a propósito
   (DEC-077 §A, pregunta C-2). Su soporte pequeño es una propiedad del problema.
7. **La partición desarrollo/oculta tiene en cuenta los grupos exactos de características y está estratificada por clase**, de modo que
   ningún vector de características exacto aparece a ambos lados. Solapamiento exacto de `X` medido entre las dos
   particiones: **0**.
8. **Un único objetivo: el entero `attack_code`.** Los nombres de las clases están en
   `cyber_class_codes.json`, nunca junto al código en la tabla de modelado.
9. **Los metadatos de agrupación se distribuyen por separado**, en `cyber_groups.csv`, y **nunca son una
   entrada del estimador**.

### Ficheros derivados de la asignatura

| Fichero | Columnas | Bytes | SHA-256 |
|---|---|---:|---|
| `cyber_development.csv` | `row_id`, 11 predictores, `attack_code` | 1,709,660 | `248353ae798d91a9670cf53d403dc4aaa7cd22c92811fcdd88edc062744b54a5` |
| `cyber_groups.csv` | `row_id`, `feature_group` | 445,175 | `31fb2ee76859c16e55bb54ca92bd7f46d7fd3ce607522f3c08a490db6366f05b` |
| `cyber_class_codes.json` | código → nombre de la clase | 175 | `43742cdaabee865fbdefbfe535f91bf46488b4863d68b9af1ba149b0fbcf36ef` |
| `cyber_submission_template.csv` | `row_id`, `attack_code` — **la línea de cabecera y nada más** | 19 | `6e5837416d6d61107f0bf0c5608e43af975593f735f67f66c4cb7bfbd1fe9e76` |

Partición de desarrollo: **34.928 filas**, 34.883 grupos de características distintos.

### Soporte de cada clase en la partición de desarrollo

| `attack_code` | clase | soporte |
|---:|---|---:|
| 0 | `backdoor` | 1,573 |
| 1 | `ddos` | 4,800 |
| 2 | `dos` | 4,800 |
| 3 | `injection` | 4,800 |
| 4 | `mitm` | 805 |
| 5 | `normal` | 4,800 |
| 6 | `password` | 4,800 |
| 7 | **`ransomware`** | **208** |
| 8 | `scanning` | 3,542 |
| 9 | `xss` | 4,800 |

`ransomware` es la clase rara que el proyecto reconoce abiertamente. **Cada cifra por clase que
deis de ella debe ir acompañada de su soporte.**

## Qué no está aquí

Existe una partición final de test oculta y sus objetivos **nunca** se distribuyen. Las *características*
del test final solo se publican después de congelar vuestro bloqueo del modelo (Práctica 5), en la única
ubicación canónica `Proyecto/final_test/` y en ningún otro sitio. Nada de este
directorio revela ninguna de las dos cosas.

**Aquí no se publica ninguna puntuación de referencia ni de viabilidad.** Las puntuaciones obtenidas durante el propio
estudio de diseño de la asignatura no son objetivos para vosotros, no son valores esperados y se omiten a propósito
de todo el material para estudiantes.

## No es una afirmación de seguridad

Es un **banco de pruebas docente** construido a partir de una captura de un entorno de pruebas de investigación. Nada de lo calculado en
las Prácticas 2–5 es una afirmación sobre la detección de intrusiones en el mundo real, y ningún modelo construido aquí debe
desplegarse contra tráfico real.
