# Módulo 6 — Diseño de estrategias

Una estrategia debe poder expresarse en reglas verificables.

## Plantilla de estrategia
- Mercado e instrumento:
- Temporalidad:
- Condición de contexto:
- Regla exacta de entrada:
- Stop loss e invalidación:
- Regla de salida:
- Riesgo por operación:
- Horarios permitidos:
- Costes incluidos:
- Condiciones para no operar:

## Ejemplo de sistema de cruce (solo didáctico)
- Contexto: gráfico H1.
- Entrada larga: media móvil simple de 20 periodos cruza por encima de la de 50 al cierre de una vela.
- Salida: cruce contrario o stop predefinido.
- Filtro: no operar si el spread supera el umbral definido en el experimento.
Este ejemplo no demuestra ventaja estadística. Debe probarse con datos adecuados y costes realistas.

## Evaluación
Mide número de operaciones, tasa de acierto, ganancia/pérdida media, expectativa, profit factor, drawdown máximo y estabilidad por periodos. No elijas una estrategia solo por su beneficio histórico.

## Evitar sobreajuste
Reserva datos fuera de muestra, prueba distintos regímenes y realiza análisis de sensibilidad. Cambiar parámetros hasta que el pasado se vea perfecto suele producir resultados frágiles.
