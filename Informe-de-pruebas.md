# Informe de pruebas · P3 Riego de invernaderos

Rama `hotfix` (commit 1945949). Los tests implementan los casos del PDF de la Pareja 1
(`docs/ISO2-2026-Grupo3B2.02-Testing-P3.pdf`). Cada clase de test lee su CSV de
`src/test/resources`, copiado sin cambios de `docs/paso2`.

## Resultado
403 tests en verde (0 fallos, 0 errores) con `mvnw verify`.

| Apartado del PDF | Clase | Tests |
| :--- | :--- | :-: |
| 5 · Combinatoria | CombinatoriaTest | 256 |
| 6 · Each use | EachUseTest | 20 |
| 7 · Pairwise | PairwiseTest | 32 |
| 8 · Decisiones | DecisionesTest | 12 |
| 9 · MC/DC | McdcTest | 34 |
| Resto (consola y dominio) | ConversorEntradaTest, AplicacionRiegoTest, ConsolaTest, LecturaInvernaderoTest, RecomendacionRiegoTest, MainTest | 49 |

CD-01 y MC-11 (lectura nula) no están en los CSV; son un test aparte en DecisionesTest y McdcTest.
El informe de Surefire muestra el identificador de cada caso (CB-001, EU-01...).

## Cobertura (JaCoCo)
- Instrucciones: 551 de 551 (100 %).
- Ramas: 63 de 63 (100 %).
- El mínimo exigido es el 80 %; `mvnw verify` falla si no se cumple.

Informes en la rama: `target/site/jacoco/index.html` y `target/surefire-reports/`.

## Fallos encontrados
Ninguno: todos los casos del PDF coinciden con el comportamiento del código del Equipo 3.

## Cómo ejecutarlo
`mvnw.cmd -B verify` (Windows) o `./mvnw -B verify`. Hace falta JDK 17.