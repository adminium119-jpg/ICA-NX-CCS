# NX-CCS · Geometría de conocimiento CSC

13 de diciembre de 2026. Propuesta experimental para el sandbox v6. Binding HOLD y promoción DENIED.

## Snapshot, puertos y superposición

El panal representa un grafo contextual disperso. Cada hexágono representa un snapshot versionado con entidad, ámbito, fase, ventana, régimen y raíces de evidencia. Los puntos de conexión representan puertos agrupables. La cantidad de vértices del dibujo expresa la forma visual. La cardinalidad de los puertos viene del contrato de cada snapshot.

Cell expone observaciones con fuente, localizador, unidad y versión. MesoCell enlaza puertos y compone subgrafos mediante operadores tipados. Cluster conserva rutas rivales, dependencias y preguntas discriminantes. El apilamiento tridimensional ayuda a leer la superposición de contextos. La proyección conserva las coordenadas del CSC v1.3 reconciliado y mantiene `write_class` como metadato ortogonal.

| Elemento | Contrato propuesto |
| --- | --- |
| Puerto | Raíz y revisión de snapshot, entidad, rol, unidad, ámbito, fase, ventana y procedencia |
| Arista | Extremos tipados, relación, operador y contrato versionado, vigencia, raíces de soporte |
| Superposición | Vistas de dominio y subdominio que pueden compartir nodos y raíces. Una copia de la misma raíz conserva su linaje |
| Embedding tipado | Índice de esos atributos que devuelve IDs candidatos y máscaras. Los vértices y aristas activos siguen siendo explícitos |
| Política de atención | Ordena candidatos, elige qué evidencia solicitar y respeta el presupuesto. La admisión exige un contrato verificable |
| Semianillo | R34 usa booleano para alcanzabilidad, min-plus para coste compatible y max-min para soporte cuando el contrato lo permite |
| Revisión | Un cambio de vigencia invalida dependientes, reconstruye el resultado y preserva la rama independiente y el historial |

```mermaid
flowchart LR
    Q["Consulta"] --> M["Índice tipado y máscara R34"]
    M --> E["Snapshot de energía"]
    M --> T["Snapshot de duración"]
    E --> V["Puente de activo, fase y régimen"]
    T --> V
    V --> H["HSTAR · alternativas y testigos"]
    H --> A["AnswerPlan · propuesta o HOLD"]
    A --> S["Diario versionado"]
    S --> M
```

## Primer contraste

Construir un caso sintético con la energía en un encabezado y la duración de diseño en el cuerpo. Un segundo activo presenta unidades compatibles y una duración rival. Exigir identidad, fase y régimen antes de calcular `P = E / t`. Una ventana de suministro tiene su propio rol. Conservar HOLD cuando falte el vínculo. La propuesta queda para revisión del usuario.

Comparar el recorrido disperso con un recorrido de referencia sobre el grafo completo. Ambos usan los mismos testigos, reglas, presupuesto y criterio de desempate. Registrar decisiones, soportes, aristas visitadas, operaciones, coste de actualización y latencia de consulta. Retirar el testigo del encabezado, exigir HOLD para la propuesta dependiente, preservar la rama independiente y reconstruir el diario al reiniciar.

El criterio funcional es la equivalencia de decisiones y soportes bajo esos cambios. La reducción de trabajo es una hipótesis que se mide según la topología, las máscaras y la actualización. El peor caso puede recorrer toda la componente accesible. Cualquier afirmación de rendimiento requiere datos del contraste.

## Estado

Diseño y protocolo propuesto. Piloto NOT RUN. Runtime documental 18.1, Bridge 13.4_ONLY, binding HOLD y promoción DENIED.
