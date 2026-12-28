# Módulo 9 — Gestión del riesgo

![Ejemplo visual de cálculo conceptual del riesgo](../assets/gestion-riesgo.svg)

La gestión del riesgo no elimina pérdidas; busca limitar su impacto. La cifra del diagrama es solo un ejemplo matemático y no una recomendación de cuánto arriesgar.

## Conceptos
- Riesgo monetario: cantidad que se perdería si se alcanza el stop, estimada con el valor del tick y el tamaño de posición.
- Riesgo porcentual: riesgo monetario dividido por el capital de referencia.
- Drawdown: caída desde un máximo de capital o equity.
- Riesgo agregado: exposición combinada de posiciones correlacionadas.
- Riesgo de ejecución: gaps, deslizamiento, liquidez y fallos de conexión.

## Ejemplo matemático hipotético
Capital de práctica: 10,000 unidades monetarias. Riesgo planificado: 0.5%.
10,000 × 0.005 = 50 unidades de riesgo teórico antes de costes y posibles gaps. El tamaño de posición debe calcularse usando especificaciones reales del contrato y distancia al stop; no se debe asumir que todos los símbolos tienen el mismo valor por punto.

## Reglas de seguridad para una simulación
- Define de antemano una pérdida máxima de sesión.
- No aumentes el tamaño para recuperar pérdidas.
- No muevas el stop para ampliar la pérdida prevista.
- Considera posiciones correlacionadas como exposición conjunta.
- Detén el sistema si los datos, precios o conexión no son fiables.

## Ejercicio
Calcula el riesgo monetario para tres tamaños de cuenta y dos distancias de stop. Documenta supuestos, valor del tick, divisa de la cuenta y costes.
