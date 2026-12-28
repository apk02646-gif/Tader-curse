# Módulo 8 — Robots y automatización

![Flujo conceptual de un robot de trading](../assets/flujo-robot.svg)

El diagrama muestra un proceso seguro simplificado: iniciar, leer datos, validar reglas y riesgo, y registrar. Si una validación falla, el robot debe abstenerse de operar y dejar constancia del motivo.

## Componentes de un Expert Advisor
- `OnInit()`: inicialización y validación de parámetros.
- `OnTick()`: lógica ejecutada al llegar un tick.
- `OnDeinit()`: liberación de recursos.
- Indicadores y buffers: datos calculados.
- Gestión de órdenes: validación de volumen, precio, stops y respuestas del servidor.

## Ejemplo mínimo de EA (sin enviar órdenes)
```cpp
//+------------------------------------------------------------------+
//| MonitorBasico.mq5                                                |
//+------------------------------------------------------------------+
int OnInit()
{
   Print("EA iniciado en ", _Symbol);
   return(INIT_SUCCEEDED);
}

void OnTick()
{
   MqlTick tick;
   if(SymbolInfoTick(_Symbol, tick))
      Comment("Bid: ", tick.bid, " | Ask: ", tick.ask);
}

void OnDeinit(const int reason)
{
   Comment("");
   Print("EA detenido. Motivo: ", reason);
}
```

Este EA solo muestra cotizaciones; no abre operaciones.

## Antes de automatizar órdenes
- Validar tamaño de lote y volumen mínimo/máximo.
- Calcular exposición y pérdida potencial.
- Comprobar spread, stops level y margen libre.
- Gestionar errores, reconexiones y ejecuciones parciales.
- Añadir límites diarios y un interruptor de emergencia.
- Probar en demo y en el Probador; revisar logs y escenarios extremos.

Nunca ejecutes un robot descargado sin revisar su código y permisos.
