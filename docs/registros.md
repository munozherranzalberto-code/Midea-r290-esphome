# Mapa de registros Modbus

Generado a partir de `esphome/midea-r290.yaml`. Dirección = registro holding (base 0) según la tabla Midea 0052003044313 **V-H** del mando cableado 120L, revisión para la Nature Plus (la V-G corresponde a la Nature) ([PDF](120L-modbus-mapping-0052003044313-V-H.pdf)).

| Reg | Tipo | Nombre | Formato | Unidad | Escritura |
|---:|---|---|---|---|---|
| 1 | select | Modo de funcionamiento | U_WORD |  | sí |
| 3 | number | Consigna Tas ambiente | U_WORD | °C | sí |
| 4 | number | Consigna T5s ACS | U_WORD | °C | sí |
| 5 | sensor | Function setting (reg 5) | U_WORD |  |  |
| 7 | select | Forzar ACS | U_WORD |  | sí |
| 8 | select | Forzar TBH | U_WORD |  | sí |
| 9 | select | Forzar IBH | U_WORD |  | sí |
| 11 | number | Consigna T1s zona 1 | U_WORD | °C | sí |
| 12 | number | Consigna T1s zona 2 | U_WORD | °C | sí |
| 14 | switch | Zona 2 (agua) | mask 0x0001 |  | sí |
| 15 | switch | ACS | mask 0x0001 |  | sí |
| 16 | switch | Zona 1 (agua) | mask 0x0001 |  | sí |
| 17 | switch | Zonas 1 y 2 (temperatura ambiente) | mask 0x0001 |  | sí |
| 18 | select | Curva climática zona 1 | U_WORD |  | sí |
| 19 | select | Curva climática zona 2 | U_WORD |  | sí |
| 20 | select | Nivel modo silencioso | U_WORD |  | sí |
| 21 | binary_sensor | Desinfección en curso | mask 0x0010 |  |  |
| 100 | sensor | Frecuencia compresor | U_WORD | Hz |  |
| 101 | sensor | Modo actual (raw) | U_WORD |  |  |
| 102 | sensor | Velocidad ventilador | U_WORD | rpm |  |
| 103 | sensor | Apertura EXV1 | U_WORD | P |  |
| 104 | sensor | Tw_in entrada PHE | S_WORD | °C |  |
| 105 | sensor | Tw_out salida PHE | S_WORD | °C |  |
| 106 | sensor | T3 condensador | S_WORD | °C |  |
| 107 | sensor | T4 exterior | S_WORD | °C |  |
| 108 | sensor | Tp descarga compresor | S_WORD | °C |  |
| 109 | sensor | Th aspiración compresor | S_WORD | °C |  |
| 110 | sensor | T1 impulsión total | S_WORD | °C |  |
| 111 | sensor | Tw2 zona 2 | S_WORD | °C |  |
| 112 | sensor | T2 líquido refrigerante | S_WORD | °C |  |
| 113 | sensor | T2B gas refrigerante | S_WORD | °C |  |
| 114 | sensor | Ta ambiente interior | S_WORD | °C |  |
| 115 | sensor | T5 depósito ACS | S_WORD | °C |  |
| 116 | sensor | P1 alta presión | U_WORD | kPa |  |
| 117 | sensor | P2 baja presión | U_WORD | kPa |  |
| 118 | sensor | Corriente ODU | U_WORD | A |  |
| 119 | sensor | Tensión ODU | U_WORD | V |  |
| 120 | sensor | Tbt1 depósito inercia sup | S_WORD | °C |  |
| 121 | sensor | Tbt2 depósito inercia inf | S_WORD | °C |  |
| 122 | sensor | Horas compresor | U_WORD | h |  |
| 123 | sensor | Capacidad unidad | U_WORD | kW |  |
| 124 | sensor | Código de error | U_WORD |  |  |
| 128 | sensor | Status bit 1 (reg 128) | U_WORD |  |  |
| 128 | binary_sensor | Desescarche | mask 0x0002 |  |  |
| 128 | binary_sensor | Antihielo | mask 0x0004 |  |  |
| 128 | binary_sensor | Retorno de aceite | mask 0x0008 |  |  |
| 128 | binary_sensor | Encendido remoto válido | mask 0x0010 |  |  |
| 128 | binary_sensor | Termostato ambiente calor (HT) | mask 0x0040 |  |  |
| 128 | binary_sensor | Termostato ambiente frío (CL) | mask 0x0080 |  |  |
| 128 | binary_sensor | Antihielo depósito ACS | mask 0x0200 |  |  |
| 129 | sensor | Carga (load output) | U_WORD |  |  |
| 129 | binary_sensor | IBH1 resistencia circuito | mask 0x0001 |  |  |
| 129 | binary_sensor | IBH2 resistencia circuito | mask 0x0002 |  |  |
| 129 | binary_sensor | TBH resistencia ACS | mask 0x0004 |  |  |
| 129 | binary_sensor | Bomba interna Pump_i | mask 0x0008 |  |  |
| 129 | binary_sensor | SV1 válvula 3 vías | mask 0x0010 |  |  |
| 129 | binary_sensor | SV2 | mask 0x0020 |  |  |
| 129 | binary_sensor | Bomba externa Pump_o | mask 0x0040 |  |  |
| 129 | binary_sensor | Bomba recirculación ACS Pump_d | mask 0x0080 |  |  |
| 129 | binary_sensor | Bomba zona 2 Pump_c | mask 0x0100 |  |  |
| 129 | binary_sensor | SV3 | mask 0x0200 |  |  |
| 129 | binary_sensor | Resistencia cárter | mask 0x0400 |  |  |
| 129 | binary_sensor | Alarma | mask 0x1000 |  |  |
| 129 | binary_sensor | Salida RUN | mask 0x2000 |  |  |
| 129 | binary_sensor | Fuente auxiliar AHS | mask 0x4000 |  |  |
| 129 | binary_sensor | Salida desescarche | mask 0x8000 |  |  |
| 130 | sensor | Versión software módulo hidráulico | U_WORD |  |  |
| 132 | sensor | Frecuencia objetivo compresor | U_WORD | Hz |  |
| 133 | sensor | Corriente bus DC | U_WORD | A |  |
| 134 | sensor | Tensión bus DC | U_WORD | V |  |
| 135 | sensor | Temperatura módulo TF | S_WORD | °C |  |
| 136 | sensor | T1s calculada curva Z1 | U_WORD | °C |  |
| 137 | sensor | T1s calculada curva Z2 | U_WORD | °C |  |
| 138 | sensor | Caudal de agua | U_WORD | m³/h |  |
| 139 | sensor | Código límite corriente unidad exterior | U_WORD |  |  |
| 140 | sensor | Capacidad módulo hidráulico | U_WORD | kW |  |
| 143 | sensor | Consumo eléctrico total (143-144) | U_DWORD | kWh |  |
| 145 | sensor | Energía producida total (145-146) | U_DWORD | kWh |  |
| 148 | sensor | Potencia calorífica instantánea | U_WORD | kW |  |
| 149 | sensor | Potencia renovable calefacción | U_WORD | kW |  |
| 150 | sensor | Consumo eléctrico calefacción instantáneo | U_WORD | kW |  |
| 151 | sensor | COP calefacción instantáneo | U_WORD |  |  |
| 158 | sensor | Energía calefacción acumulada | U_DWORD | kWh |  |
| 160 | sensor | Energía renovable calefacción acumulada | U_DWORD | kWh |  |
| 162 | sensor | Consumo eléctrico calefacción acumulado | U_DWORD | kWh |  |
| 164 | sensor | SCOP calefacción acumulado | U_WORD |  |  |
| 165 | sensor | Energía refrigeración acumulada | U_DWORD | kWh |  |
| 167 | sensor | Energía renovable refrigeración acumulada | U_DWORD | kWh |  |
| 169 | sensor | Consumo eléctrico refrigeración acumulado | U_DWORD | kWh |  |
| 171 | sensor | EER refrigeración acumulado | U_WORD |  |  |
| 172 | sensor | Energía ACS acumulada | U_DWORD | kWh |  |
| 174 | sensor | Energía renovable ACS acumulada | U_DWORD | kWh |  |
| 176 | sensor | Consumo eléctrico ACS acumulado | U_DWORD | kWh |  |
| 178 | sensor | COP ACS acumulado | U_WORD |  |  |
| 179 | sensor | Potencia frigorífica instantánea | U_WORD | kW |  |
| 180 | sensor | Potencia renovable refrigeración | U_WORD | kW |  |
| 181 | sensor | Consumo eléctrico refrigeración instantáneo | U_WORD | kW |  |
| 182 | sensor | EER instantáneo | U_WORD |  |  |
| 183 | sensor | Potencia ACS instantánea | U_WORD | kW |  |
| 184 | sensor | Potencia renovable ACS instantánea | U_WORD | kW |  |
| 185 | sensor | Consumo eléctrico ACS instantáneo | U_WORD | kW |  |
| 186 | sensor | COP ACS instantáneo | U_WORD |  |  |
| 187 | sensor | Versión protocolo Modbus | U_WORD |  |  |
| 188 | sensor | Código de error extendido | U_WORD |  |  |
| 189 | sensor | Status bit 2 (reg 189) | U_WORD |  |  |
| 190 | sensor | Submodelo hidráulico | U_WORD |  |  |
| 191 | sensor | TL tubería refrigerante ODU | S_WORD | °C |  |
| 192 | sensor | Pump_i PWM | U_WORD | % |  |
| 193 | sensor | T9i entrada segundo PHE | U_WORD | °C |  |
| 194 | sensor | T9o salida segundo PHE | U_WORD | °C |  |
| 195 | sensor | Apertura EXV2 | U_WORD | P |  |
| 196 | sensor | Apertura EXV3 | U_WORD | P |  |
| 197 | sensor | Velocidad ventilador 2 | U_WORD | rpm |  |
| 198 | sensor | Status bit 3 (reg 198) | U_WORD |  |  |
| 198 | binary_sensor | Operación refrigeración | mask 0x0008 |  |  |
| 198 | binary_sensor | Operación calefacción | mask 0x0010 |  |  |
| 198 | binary_sensor | Operación ACS | mask 0x0020 |  |  |
| 198 | binary_sensor | Contabilidad energética habilitada | mask 0x0100 |  |  |
| 198 | binary_sensor | IBH habilitado | mask 0x0400 |  |  |
| 198 | binary_sensor | TBH habilitado | mask 0x8000 |  |  |
| 199 | sensor | Modo bomba de calor (raw) | U_WORD |  |  |
| 201 | sensor | Límite superior T1s refrigeración (raw) | U_WORD |  |  |
| 202 | sensor | Límite inferior T1s refrigeración (raw) | U_WORD |  |  |
| 203 | sensor | Límite superior T1s calefacción (raw) | U_WORD |  |  |
| 204 | sensor | Límite inferior T1s calefacción (raw) | U_WORD |  |  |
| 205 | sensor | Límite superior Tas | U_WORD | °C |  |
| 206 | sensor | Límite inferior Tas | U_WORD | °C |  |
| 207 | sensor | Límite superior T5s ACS | U_WORD | °C |  |
| 208 | sensor | Límite inferior T5s ACS | U_WORD | °C |  |
| 209 | number | Duración bomba Pump_D | U_WORD | min | sí |
| 212 | sensor | dT5_On (histéresis ACS) | U_WORD | °C |  |
| 213 | sensor | dT1S5 | U_WORD | °C |  |
| 215 | sensor | T4 DHW máx | S_WORD | °C |  |
| 216 | sensor | T4 DHW mín | S_WORD | °C |  |
| 217 | sensor | Retardo TBH | U_WORD | min |  |
| 218 | sensor | dT5 apagado TBH | U_WORD | °C |  |
| 219 | sensor | T4 encendido TBH | S_WORD | °C |  |
| 220 | sensor | T5s desinfección | U_WORD | °C |  |
| 221 | sensor | Duración máxima desinfección | U_WORD | min |  |
| 222 | sensor | Duración a alta temp. desinfección | U_WORD | min |  |
| 224 | sensor | dT1 curva frío Z1 | U_WORD | °C |  |
| 225 | sensor | dT curva frío Z1 | U_WORD | °C |  |
| 226 | sensor | T4 máx curva frío | S_WORD | °C |  |
| 227 | sensor | T4 mín curva frío | S_WORD | °C |  |
| 229 | sensor | dT1 curva calor Z1 | U_WORD | °C |  |
| 230 | sensor | dT curva calor Z1 | U_WORD | °C |  |
| 231 | sensor | T4 máx curva calor | S_WORD | °C |  |
| 232 | sensor | T4 mín curva calor | S_WORD | °C |  |
| 233 | sensor | T4 encendido IBH | S_WORD | °C |  |
| 234 | sensor | dT1 encendido IBH | U_WORD | °C |  |
| 235 | sensor | Retardo IBH | U_WORD | min |  |
| 237 | sensor | T4 encendido AHS | S_WORD | °C |  |
| 238 | sensor | dT1 encendido AHS | U_WORD | °C |  |
| 240 | sensor | Retardo AHS | U_WORD | min |  |
| 241 | sensor | Duración máx. calentamiento ACS con bomba | U_WORD | min |  |
| 242 | sensor | Duración limitada calentamiento ACS con bomba | U_WORD | min |  |
| 243 | sensor | T4 auto mín frío | S_WORD | °C |  |
| 244 | sensor | T4 auto máx calor | S_WORD | °C |  |
| 245 | sensor | T1s modo vacaciones calor | U_WORD | °C |  |
| 246 | sensor | T5s modo vacaciones ACS | U_WORD | °C |  |
| 250 | sensor | Potencia IBH1 | U_WORD | W |  |
| 251 | sensor | Potencia IBH2 | U_WORD | W |  |
| 252 | sensor | Potencia TBH | U_WORD | W |  |
| 255 | sensor | Secado suelo · días subida (t_DRYUP) | U_WORD |  |  |
| 256 | sensor | Secado suelo · días pico (t_HIGHPEAK) | U_WORD |  |  |
| 257 | sensor | Secado suelo · días bajada (t_DRYDOWN) | U_WORD |  |  |
| 258 | sensor | Secado suelo · temperatura pico (t_DRYPEAK) | U_WORD |  |  |
| 259 | sensor | Precalentamiento suelo · horas (t_ARSTH) | U_WORD |  |  |
| 260 | sensor | T1s precalentamiento suelo | U_WORD | °C |  |
| 261 | sensor | Curva frío Z1 · T1SetC1 | U_WORD | °C |  |
| 262 | sensor | Curva frío Z1 · T1SetC2 | U_WORD | °C |  |
| 263 | sensor | Curva frío Z1 · T4C1 | S_WORD | °C |  |
| 264 | sensor | Curva frío Z1 · T4C2 | S_WORD | °C |  |
| 265 | sensor | Curva calor Z1 · T1SetH1 | U_WORD | °C |  |
| 266 | sensor | Curva calor Z1 · T1SetH2 | U_WORD | °C |  |
| 267 | sensor | Curva calor Z1 · T4H1 | S_WORD | °C |  |
| 268 | sensor | Curva calor Z1 · T4H2 | S_WORD | °C |  |
| 269 | sensor | Nivel limitación potencia de entrada | U_WORD |  |  |
| 270 | sensor | T4 renovación calor (t_T4_Fresh_H) | U_WORD mask 0x00FF | °C |  |
| 270 | sensor | T4 renovación frío (t_T4_Fresh_C) | U_WORD mask 0xFF00 | °C |  |
| 271 | sensor | Retardo bomba (t_Delay pump) | U_WORD |  |  |
| 272 | sensor | Tipo de emisión (raw) | U_WORD |  |  |
| 273 | sensor | Función solar | U_WORD mask 0x00FF |  |  |
| 273 | sensor | Deltatsol | U_WORD mask 0xFF00 | °C |  |
| 274 | binary_sensor | Conmutación AHS por PDC (EnSwitchPDC) | mask 0x0001 |  |  |
| 275 | sensor | Precio del gas | U_WORD |  |  |
| 276 | sensor | Precio de la electricidad | U_WORD |  |  |
| 277 | sensor | Resistencia SETHEATER mín | U_WORD mask 0x00FF | °C |  |
| 277 | sensor | Resistencia SETHEATER máx | U_WORD mask 0xFF00 | °C |  |
| 278 | sensor | Señal SIGHEATER mín | U_WORD mask 0x00FF | V |  |
| 278 | sensor | Señal SIGHEATER máx | U_WORD mask 0xFF00 | V |  |
| 279 | sensor | Antibloqueo válvula t2 (t2_Antilock SV) | U_WORD | s |  |
| 280 | sensor | Curva frío Z2 · T1SetC1 | U_WORD | °C |  |
| 281 | sensor | Curva frío Z2 · T1SetC2 | U_WORD | °C |  |
| 282 | sensor | Curva frío Z2 · T4C1 | S_WORD | °C |  |
| 283 | sensor | Curva frío Z2 · T4C2 | S_WORD | °C |  |
| 284 | sensor | Curva calor Z2 · T1SetH1 | U_WORD | °C |  |
| 285 | sensor | Curva calor Z2 · T1SetH2 | U_WORD | °C |  |
| 286 | sensor | Curva calor Z2 · T4H1 | S_WORD | °C |  |
| 287 | sensor | Curva calor Z2 · T4H2 | S_WORD | °C |  |
| 288 | sensor | Ajuste Ta (Ta_adj) | S_WORD | °C |  |
| 289 | binary_sensor | Función TBH habilitada (TBHEnFunc) | mask 0x0001 |  |  |
| 290 | sensor | Límite compresor tarifa cara | U_WORD | kW |  |
