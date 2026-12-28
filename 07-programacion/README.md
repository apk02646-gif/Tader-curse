# Módulo 7 — MQL5 y Python

## MQL5
MQL5 es el lenguaje para indicadores, scripts y Expert Advisors de MetaTrader 5. El entorno de desarrollo es MetaEditor.

### Primer script de ejemplo
```cpp
//+------------------------------------------------------------------+
//| HolaMundo.mq5                                                    |
//+------------------------------------------------------------------+
void OnStart()
{
   Print("Hola, MetaTrader 5. Este es un script de práctica.");
}
```

Guárdalo como `HolaMundo.mq5` en la carpeta Scripts, compílalo en MetaEditor y ejecútalo en un gráfico demo. Consulta siempre la documentación oficial.

## Python
El paquete oficial `MetaTrader5` para Python permite consultar datos y comunicarse con el terminal instalado en el mismo equipo compatible.

```python
# Ejemplo de lectura; no envía órdenes.
import MetaTrader5 as mt5

if not mt5.initialize():
    raise RuntimeError(f"No se pudo iniciar MT5: {mt5.last_error()}")

try:
    info = mt5.account_info()
    print("Cuenta conectada:", info.login if info else "Sin información")
    rates = mt5.copy_rates_from_pos("EURUSD", mt5.TIMEFRAME_H1, 0, 10)
    print(rates)
finally:
    mt5.shutdown()
```

Instala el paquete desde una fuente confiable y prueba en un entorno aislado. No guardes contraseñas ni tokens en el código o en GitHub.

## Ejercicio
Modifica el script para comprobar si la inicialización fue correcta y para mostrar los últimos diez cierres de un símbolo disponible en tu terminal.
