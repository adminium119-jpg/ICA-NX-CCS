# NX-CCS · Verificación de continuidad · 29 de noviembre de 2026

La API común experimental reúne catálogo, aprendizaje, candidatos, array y memoria versionada. La referencia documental conserva el esquema CSC v1.3 reconciliado, las capas Cell, MesoCell y Cluster, runtime 18.1 y Bridge 13.4_ONLY. Este corte tiene alcance experimental.

| Área | Resultado contrastado | Alcance |
| --- | --- | --- |
| Integración | 56 pruebas de la API común superadas | Apilador e investigación local |
| Aprendizaje | 72/72 diagnósticos en el banco activo frente a 56/72 del control pasivo comparable. Cero falsas propuestas nuevas. 12 pares indistinguibles en HOLD | Banco sintético con gramática y observables acotados |
| Agrupamiento | Mismas decisiones y raíces que el plano. Añadir seis ramas requirió un cálculo nuevo frente a 72 en el contexto plano | Reutilización exacta por dependencias tipadas |
| RTL | 128 nodos simulados, 2.048 veredictos concordantes y reenvío tras reinicio de un trabajador | Simulación, con pruebas adicionales de enlace limitado y transporte por diferencias |
| Comparación frontier | Empate 48/48 entre frontier, CPU y RTL | Texto controlado y resultados verificables. Servicio, cálculo y ciclos se midieron por separado |
| Validación instrumental | 90 muestras reales, 0,293 Wh en 64 s con potencia utilizable. Monte Carlo reproducido en tres escenarios | Una sesión. Rangos condicionales. Recuperación posterior al reinicio en HOLD |

Se validaron 285 entradas SHA-256 de 13 manifiestos. Se reprodujeron la cadena de aprendizaje y revisión, la simulación RTL, la inferencia instrumental y el Monte Carlo. Esta revisión publica documentación y métricas agregadas.

## Próximas pruebas

1. Repetir transiciones físicas equivalentes y medir desfase y cobertura de telemetría.
2. Evaluar ingreso documental en un banco independiente, con identidad de fuentes y alcance.
3. Contrastar fidelidad de AnswerPlan y realización, incluidas incertidumbre y procedencia.
4. Medir el coste completo de CPU plana, CPU agrupada y RTL con el mismo lote y tráfico finito.
