# Informe de pruebas

**Problema 3 · Riego de invernaderos** · Paso 3: **Pareja 2 (Pedro de la Fuente Pintado y Pablo Sánchez Orozco)**

| Paso | Equipo | Resultado |
| :--- | :--- | :--- |
| 1 · Implementación | Equipo 3: Javier Gómez-Lobo Ramírez, Marcos Díaz-Pavón Romero e Inés Ballesteros Ontalba | Rama `develop` |
| 2 · Diseño de casos | Pareja 1: Jorge Prado Novillo y Carlos de la Dueña Marques | [ISO2-2026-Grupo3B2.02-Testing-P3.pdf](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/develop/docs/ISO2-2026-Grupo3B2.02-Testing-P3.pdf) |
| 3 · Implementación de las pruebas | **Pareja 2** | Rama [`hotfix`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/tree/hotfix), commit [`7eea15b`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/commit/7eea15b) (11/12/2026) |

## Resumen

| | Resultado |
| :--- | :--- |
| Tests ejecutados | **403** (0 fallos, 0 errores, 0 omitidos) |
| Cobertura de instrucciones (JaCoCo) | **100 %**, 551 de 551 (mínimo exigido: 80 %) |
| Cobertura de ramas (JaCoCo) | **100 %**, 63 de 63 (mínimo exigido: 80 %) |
| Comando | `./mvnw -B clean verify site` (en Windows, `mvnw.cmd -B clean verify site`), con JDK 17 o superior |
| Código probado | Rama `develop`, sin cambios |

El build termina con «All coverage checks have been met»: el `pom.xml` exige el 80 % de instrucciones y de ramas, y falla si no se llega.

## Tests por apartado del PDF

| Apartado | Clase de test | Casos del PDF | Tests | Resultado |
| :--- | :--- | :--- | ---: | :--- |
| 5 · Combinatoria | [`CombinatoriaTest`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/hotfix/src/test/java/es/uclm/esi/iso2/riego/dominio/CombinatoriaTest.java) | CB-001 … CB-256 | 256 | ✅ |
| 6 · Each use | [`EachUseTest`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/hotfix/src/test/java/es/uclm/esi/iso2/riego/dominio/EachUseTest.java) | EU-01 … EU-20 | 20 | ✅ |
| 7 · Pairwise | [`PairwiseTest`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/hotfix/src/test/java/es/uclm/esi/iso2/riego/dominio/PairwiseTest.java) | PW-01 … PW-32 | 32 | ✅ |
| 8 · Cobertura de decisiones | [`DecisionesTest`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/hotfix/src/test/java/es/uclm/esi/iso2/riego/dominio/DecisionesTest.java) | CD-01 … CD-12 | 12 | ✅ |
| 9 · MC/DC | [`McdcTest`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/hotfix/src/test/java/es/uclm/esi/iso2/riego/dominio/McdcTest.java) | MC-01 … MC-34 | 34 | ✅ |
| Consola · conversor | [`ConversorEntradaTest`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/hotfix/src/test/java/es/uclm/esi/iso2/riego/ui/ConversorEntradaTest.java) | — | 32 | ✅ |
| Consola · diálogo | [`AplicacionRiegoTest`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/hotfix/src/test/java/es/uclm/esi/iso2/riego/ui/AplicacionRiegoTest.java) | — | 6 | ✅ |
| Consola · entrada y salida | [`ConsolaTest`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/hotfix/src/test/java/es/uclm/esi/iso2/riego/ui/ConsolaTest.java) | — | 4 | ✅ |
| Lectura de sensores | [`LecturaInvernaderoTest`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/hotfix/src/test/java/es/uclm/esi/iso2/riego/dominio/LecturaInvernaderoTest.java) | — | 4 | ✅ |
| Recomendaciones | [`RecomendacionRiegoTest`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/hotfix/src/test/java/es/uclm/esi/iso2/riego/dominio/RecomendacionRiegoTest.java) | — | 2 | ✅ |
| Arranque | [`MainTest`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/hotfix/src/test/java/es/uclm/esi/iso2/riego/MainTest.java) | — | 1 | ✅ |
| **Total** | | | **403** | ✅ |

**Cómo están hechos.** Las clases de los apartados 5 a 9 leen sus casos con `@CsvFileSource` de `src/test/resources`. Los CSV son los de [`docs/paso2`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/tree/develop/docs/paso2), copiados sin cambiar ninguna fila. La comprobación común está en [`ComprobadorCaso`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/hotfix/src/test/java/es/uclm/esi/iso2/riego/dominio/ComprobadorCaso.java):

- si el esperado es una excepción (`HumedadFueraDeRangoException`, `TemperaturaFueraDeRangoException` o `HoraNulaException`), la lectura se crea dentro de `assertThrows` y se comprueba la clase exacta, porque la validación está en el constructor de `LecturaInvernadero`;
- si no, es una constante de `RecomendacionRiego` y se compara con el resultado de `recomendar`.

Los casos de lectura nula (CD-01 y MC-11) no están en los CSV: son un test aparte que llama a `recomendar(null)` y espera `IllegalArgumentException`.

Cada test se llama como en el PDF (`CB-001`, `EU-01`…), así que el informe de Surefire se lee como sus tablas. En los XML cada caso sale como `combinatoria(...) CB-001`.

### Tests que no salen del PDF

Las clases `ConversorEntradaTest`, `AplicacionRiegoTest`, `ConsolaTest`, `LecturaInvernaderoTest`, `RecomendacionRiegoTest` y `MainTest` no vienen de las tablas del PDF. Comprueban la consola (conversión de números, `s/n` y horas `HH:mm`, diálogo completo, entrada que se acaba), los getters de la lectura y los textos de cada recomendación. Los añadimos para que la interfaz también esté probada y la cobertura no dependa solo de las reglas.

## Cobertura por clase

| Paquete | Clase | Instrucciones | Ramas |
| :--- | :--- | ---: | ---: |
| riego | Main | 100 % | — |
| riego.dominio | RiegoServiceImpl | 100 % | 100 % |
| riego.dominio | LecturaInvernadero | 100 % | 100 % |
| riego.dominio | RecomendacionRiego | 100 % | — |
| riego.dominio | LecturaInvalidaException, HumedadFueraDeRangoException, TemperaturaFueraDeRangoException y HoraNulaException | 100 % | — |
| riego.ui | AplicacionRiego | 100 % | 100 % |
| riego.ui | Consola | 100 % | 100 % |
| riego.ui | ConversorEntrada | 100 % | 100 % |
| riego.ui | EntradaFinalizadaException y FormatoInvalidoException | 100 % | — |
| **Total** | | **100 %** (551 de 551) | **100 %** (63 de 63) |

La lógica de negocio (`RiegoServiceImpl` y `LecturaInvernadero`) está al 100 % de instrucciones y de ramas.

## Capturas

Generadas a partir de los informes de la rama `hotfix` (`mvnw clean verify site`).

**Surefire** (`target/site/surefire-report.html`): 403 tests, 0 errores, 0 fallos, 100 % de éxito, con una clase por apartado del PDF.

![Informe de Surefire del Paso 3 del P3: 403 tests en verde](imagenes/informe-surefire.png)

**JaCoCo** (`target/site/jacoco/index.html`): 100 % de instrucciones (551 de 551) y de ramas (63 de 63) en los tres paquetes.

![Informe de JaCoCo del Paso 3 del P3: cobertura por paquete](imagenes/informe-jacoco.png)

**JaCoCo, paquete `dominio`:** cobertura por clase de la lógica de riego (`RiegoServiceImpl`, `LecturaInvernadero` y las excepciones).

![Informe de JaCoCo del paquete dominio: cobertura por clase](imagenes/informe-jacoco-dominio.png)

## Informes completos

- Surefire: [`target/site/surefire-report.html`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/hotfix/target/site/surefire-report.html) y los XML por clase en [`target/surefire-reports/`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/tree/hotfix/target/surefire-reports)
- JaCoCo: [`target/site/jacoco/`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/tree/hotfix/target/site/jacoco), con `index.html`, `jacoco.csv` y `jacoco.xml`
- Sitio de Maven: [`target/site/index.html`](https://github.com/Neesii/ISO2-2026-Grupo3B2.02-Testing-P3/blob/hotfix/target/site/index.html)

Están versionados en la rama `hotfix`. GitHub muestra el código HTML de los informes; para verlos como página, descargad la carpeta o ejecutad `./mvnw clean verify site` en local.

## Fallos encontrados

Ninguno. Los 403 tests pasan con el código del Equipo 3 en `develop`, sin cambiar una línea. Todos los resultados esperados de los CSV coinciden con lo que hace el programa.

## Decisiones

- **El resultado esperado sale del PDF de la Pareja 1** (columna `esperado` de los CSV), no del código.
- **Las excepciones se comprueban por su clase exacta.**
- **`target/` está versionado solo en `hotfix`**, como pide el enunciado. En `develop` y `main` sigue ignorado.
- **Configuración de Surefire:** usa `usePhrasedTestCaseMethodName` para que el informe muestre el nombre de cada caso (`CB-001`, `EU-01`…).
- **JaCoCo:** el `pom.xml` exige el 80 % de instrucciones y de ramas en `verify`.

## Uso de IA

Se usó una herramienta de IA como apoyo para preparar este Paso 3: **Claude** (Anthropic, modelo Claude Sonnet 5.5, desde claude.ai).

**Para qué se usó:**
- Escribir las clases de test a partir de los CSV de la Pareja 1 y preparar el `pom.xml` (Surefire, JaCoCo, `mvn site`).
- Comprobar que los resultados esperados de los CSV coinciden con el código.
- Aclarar los fallos del `pom.xml` y preparar el borrador de esta página.

Los resultados esperados no los decide la IA: son los de los CSV de la Pareja 1.

**Qué hicimos nosotros:** Pedro descargó y ejecutó los tests, comprobó los resultados con `mvnw clean verify site`, hizo los commits y subió la rama, hizo las capturas y esta página; Pablo revisó las
    pruebas comparando los CSV con docs/paso2 y comprobando los 352 casos con Claude, mientras Pedro ejecutó los 403 tests con Maven (./mvnw clean verify
    site).
