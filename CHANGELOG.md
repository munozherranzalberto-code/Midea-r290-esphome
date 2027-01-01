# Changelog

## v2.0.1 · 2027-01-01

### Corregido

- Se quitan los registros **289** (TBHEnFunc) y **290** (límite del compresor en tarifa cara): la Nature Plus 14 kW responde *exception 2*, no existen.

### Comprobado en una unidad real

- Los registros 273-288 y el tramo 255-272 se leen correctamente.
- Los precios de gas (0,85) y electricidad (0,20) coinciden con los valores de fábrica, lo que confirma las direcciones 275/276 de la tabla V-H.
- Pump_i PWM (reg 192) da lecturas reales (17-31 %).

## v2.0.0 · 2027-01-01

Mapa de registros revisado contra la tabla oficial **0052003044313 V-H** (mando cableado 120L, Midea R290 Nature Plus) y comprobado con lecturas reales de una Nature Plus 14 kW.

### ⚠️ Cambios que rompen

Algunas entidades cambian de nombre y, por tanto, de `entity_id`. Si usas el panel del repositorio, vuelve a pegarlo.

- Se quita "(probable, verificar)" de los nombres de los registros 238-271.
- `Parámetro modo seco 1-5` → `Secado suelo · …` y `Precalentamiento suelo · horas`.
- `Desescarche (sin verificar)` → `Desescarche` (ahora reg 128 bit 1).
- `Parámetro avanzado reg 271 (sin identificar)` → `Retardo bomba (t_Delay pump)`.
- Se elimina el paquete opcional `midea-r290-diagnostico.yaml` (volcado 130-145): esos registros ya tienen sensores definitivos.

### Corregido

- **Bombas, válvulas y resistencias** (Pump_i, Pump_o, Pump_d, Pump_c, SV1, SV2, IBH1/2, TBH, alarma): ahora se leen del reg **129**. Antes se leían del 128 y salían siempre apagadas.
- **Reg 128**: desescarche, antihielo, retorno de aceite, encendido remoto, termostatos HT/CL y antihielo del depósito de ACS.
- **Parámetros 261-271**: iban desplazados un registro. Ahora están en su sitio las curvas de la zona 1, el límite de potencia de entrada, T4 de renovación y el retardo de bomba.
- **Registros 187-196**: también desplazados. Corregidos Pump_i PWM (192), versión de protocolo, submodelo, TL, T9i/T9o y EXV2/EXV3.
- **Precios de gas y electricidad**: pasan a los registros 275 y 276.
- **Temperaturas T4 negativas**: ahora con signo (`S_WORD`). Antes salían como 65531.

### Añadido

- **Registros 130-146**: caudal de agua, capacidad del módulo hidráulico, frecuencia objetivo, bus DC (corriente y tensión), temperatura del módulo TF, T1s calculada por la curva, código de límite de corriente, y consumo y energía totales.
- **Registros 273-290**: función solar, resistencia SETHEATER/SIGHEATER, antibloqueo de válvula, curvas de la zona 2, ajuste de Ta, TBHEnFunc, EnSwitchPDC y límite del compresor en tarifa cara. Cada uno va en su propia petición Modbus, para que uno no soportado no tumbe a los demás.
- Reg 129: SV3, resistencia de cárter, salida RUN, fuente auxiliar AHS y salida de desescarche.
- Velocidad del ventilador 2 (reg 197).
- Tabla oficial en PDF en `docs/`, sección de compatibilidad (V-G para Nature, V-H para Nature Plus) y solución de problemas en el README.

### Cambiado

- Intervalos de lectura configurables: `intervalo_rapido` (8 s), `intervalo_medio` (20 s) e `intervalo_lento` (30 s). Antes eran 120 s y 240 s.

## v1.0.0 · 2026-12-31

Primera versión: paquete ESPHome, paquete de Home Assistant con los códigos de error, blueprint de corte de bomba por temperatura del depósito de inercia y panel de 6 vistas. El mapa de registros se hizo a partir de la tabla V-G.
