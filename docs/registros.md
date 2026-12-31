# Mapa de registros Modbus

Generado a partir de `esphome/midea-r290.yaml`. Dirección = registro holding (base 0) según la tabla Midea 0052003044313 V-G.

> Los registros marcados como *probable / verificar* en su nombre tienen la dirección deducida de la tabla del fabricante y no están confirmados en una unidad real.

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
| 14 | switch | Zona 2 (agua) | bit 0x1 |  | sí |
| 15 | switch | ACS | bit 0x1 |  | sí |
| 16 | switch | Zona 1 (agua) | bit 0x1 |  | sí |
| 17 | switch | Zonas 1 y 2 (temperatura ambiente) | bit 0x1 |  | sí |
| 18 | select | Curva climática zona 1 | U_WORD |  | sí |
| 19 | select | Curva climática zona 2 | U_WORD |  | sí |
| 20 | select | Nivel modo silencioso | U_WORD |  | sí |
| 21 | binary_sensor | Desinfección en curso | bit 0x10 |  |  |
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
| 128 | binary_sensor | Alarma | bit 0x1000 |  |  |
| 128 | binary_sensor | Bomba externa Pump_o | bit 0x40 |  |  |
| 128 | binary_sensor | Bomba interna Pump_i | bit 0x8 |  |  |
| 128 | binary_sensor | Bomba recirculación ACS Pump_d | bit 0x80 |  |  |
| 128 | binary_sensor | Bomba zona 2 Pump_c | bit 0x100 |  |  |
| 128 | binary_sensor | Desescarche (sin verificar) | bit 0x2000 |  |  |
| 128 | binary_sensor | IBH1 resistencia circuito | bit 0x1 |  |  |
| 128 | binary_sensor | IBH2 resistencia circuito | bit 0x2 |  |  |
| 128 | binary_sensor | SV1 válvula 3 vías | bit 0x10 |  |  |
| 128 | binary_sensor | SV2 | bit 0x20 |  |  |
| 128 | binary_sensor | TBH resistencia ACS | bit 0x4 |  |  |
| 128 | sensor | Status bit 1 (reg 128) | U_WORD |  |  |
| 129 | sensor | Carga (load output) | U_WORD |  |  |
| 130 | sensor | DIAG reg 130 (opcional) | U_WORD |  |  |
| 131 | sensor | DIAG reg 131 (opcional) | U_WORD |  |  |
| 132 | sensor | DIAG reg 132 (opcional) | U_WORD |  |  |
| 133 | sensor | DIAG reg 133 (opcional) | U_WORD |  |  |
| 134 | sensor | DIAG reg 134 (opcional) | U_WORD |  |  |
| 135 | sensor | DIAG reg 135 (opcional) | S_WORD |  |  |
| 136 | sensor | DIAG reg 136 (opcional) | U_WORD |  |  |
| 137 | sensor | DIAG reg 137 (opcional) | U_WORD |  |  |
| 138 | sensor | DIAG reg 138 (opcional) | U_WORD |  |  |
| 139 | sensor | DIAG reg 139 (opcional) | U_WORD |  |  |
| 140 | sensor | DIAG reg 140 (opcional) | U_WORD |  |  |
| 141 | sensor | DIAG reg 141 (opcional) | S_WORD |  |  |
| 142 | sensor | DIAG reg 142 (opcional) | U_WORD |  |  |
| 143 | sensor | DIAG reg 143 (opcional) | U_WORD |  |  |
| 144 | sensor | DIAG reg 144 (opcional) | U_WORD |  |  |
| 145 | sensor | DIAG reg 145 (opcional) | U_WORD |  |  |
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
| 188 | sensor | Código de error extendido | U_WORD |  |  |
| 189 | sensor | Status bit 2 (reg 189) | U_WORD |  |  |
| 190 | sensor | Versión protocolo Modbus | U_WORD |  |  |
| 191 | sensor | Submodelo hidráulico | U_WORD |  |  |
| 192 | sensor | TL tubería refrigerante ODU | S_WORD | °C |  |
| 193 | sensor | Pump_i PWM | U_WORD | % |  |
| 194 | sensor | T9i entrada segundo PHE | U_WORD | °C |  |
| 195 | sensor | T9o salida segundo PHE | U_WORD | °C |  |
| 196 | sensor | Apertura EXV2 | U_WORD | P |  |
| 197 | sensor | Apertura EXV3 | U_WORD | P |  |
| 198 | binary_sensor | Contabilidad energética habilitada | bit 0x100 |  |  |
| 198 | binary_sensor | IBH habilitado | bit 0x400 |  |  |
| 198 | binary_sensor | Operación ACS | bit 0x20 |  |  |
| 198 | binary_sensor | Operación calefacción | bit 0x10 |  |  |
| 198 | binary_sensor | Operación refrigeración | bit 0x8 |  |  |
| 198 | binary_sensor | TBH habilitado | bit 0x8000 |  |  |
| 198 | sensor | Status bit 3 (reg 198) | U_WORD |  |  |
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
| 215 | sensor | T4 DHW máx | U_WORD | °C |  |
| 216 | sensor | T4 DHW mín | U_WORD | °C |  |
| 217 | sensor | Retardo TBH | U_WORD | min |  |
| 218 | sensor | dT5 apagado TBH | U_WORD | °C |  |
| 219 | sensor | T4 encendido TBH | U_WORD | °C |  |
| 220 | sensor | T5s desinfección | U_WORD | °C |  |
| 221 | sensor | Duración máxima desinfección | U_WORD | min |  |
| 222 | sensor | Duración a alta temp. desinfección | U_WORD | min |  |
| 224 | sensor | dT1 curva frío Z1 | U_WORD | °C |  |
| 225 | sensor | dT curva frío Z1 | U_WORD | °C |  |
| 226 | sensor | T4 máx curva frío | U_WORD | °C |  |
| 227 | sensor | T4 mín curva frío | U_WORD | °C |  |
| 229 | sensor | dT1 curva calor Z1 | U_WORD | °C |  |
| 230 | sensor | dT curva calor Z1 | U_WORD | °C |  |
| 231 | sensor | T4 máx curva calor | U_WORD | °C |  |
| 232 | sensor | T4 mín curva calor | U_WORD | °C |  |
| 233 | sensor | T4 encendido IBH | U_WORD | °C |  |
| 234 | sensor | dT1 encendido IBH | U_WORD | °C |  |
| 235 | sensor | Retardo IBH | U_WORD | min |  |
| 237 | sensor | T4 encendido AHS | U_WORD | °C |  |
| 238 | sensor | dT1 encendido AHS (probable, verificar) | U_WORD | °C |  |
| 240 | sensor | Retardo AHS (probable, verificar) | U_WORD | min |  |
| 241 | sensor | Duración máx. calentamiento ACS con bomba (probable, verificar) | U_WORD | min |  |
| 242 | sensor | Duración limitada calentamiento ACS con bomba (probable, verificar) | U_WORD | min |  |
| 243 | sensor | T4 auto mín frío (probable, verificar) | U_WORD | °C |  |
| 244 | sensor | T4 auto máx calor (probable, verificar) | U_WORD | °C |  |
| 245 | sensor | T1s modo vacaciones calor (probable, verificar) | U_WORD | °C |  |
| 246 | sensor | T5s modo vacaciones ACS (probable, verificar) | U_WORD | °C |  |
| 250 | sensor | Potencia IBH1 (probable, verificar) | U_WORD | W |  |
| 251 | sensor | Potencia IBH2 (probable, verificar) | U_WORD | W |  |
| 252 | sensor | Potencia TBH (probable, verificar) | U_WORD | W |  |
| 255 | sensor | Parámetro modo seco 1 (probable t_DRYUP, verificar) | U_WORD |  |  |
| 256 | sensor | Parámetro modo seco 2 (probable t_HIGHPEAK, verificar) | U_WORD |  |  |
| 257 | sensor | Parámetro modo seco 3 (probable t_DRYDOWN, verificar) | U_WORD |  |  |
| 258 | sensor | Parámetro modo seco 4 (probable t_DRYPEAK, verificar) | U_WORD |  |  |
| 259 | sensor | Parámetro modo seco 5 (probable t_ARSTH, verificar) | U_WORD |  |  |
| 260 | sensor | T1s precalentamiento suelo (probable, verificar) | U_WORD | °C |  |
| 261 | sensor | Nivel limitación potencia de entrada (probable, verificar) | U_WORD |  |  |
| 262 | sensor | Curva frío Z1 · T1SetC1 (probable, verificar) | U_WORD | °C |  |
| 263 | sensor | Curva frío Z1 · T1SetC2 (probable, verificar) | U_WORD | °C |  |
| 264 | sensor | Curva frío Z1 · T4C1 (probable, verificar) | U_WORD | °C |  |
| 265 | sensor | Curva frío Z1 · T4C2 (probable, verificar) | U_WORD | °C |  |
| 266 | sensor | Curva calor Z1 · T1SetH1 (probable, verificar) | U_WORD | °C |  |
| 267 | sensor | Curva calor Z1 · T1SetH2 (probable, verificar) | U_WORD | °C |  |
| 268 | sensor | Curva calor Z1 · T4H1 (probable, verificar) | U_WORD | °C |  |
| 269 | sensor | Curva calor Z1 · T4H2 (probable, verificar) | U_WORD | °C |  |
| 270 | sensor | Retardo bomba (probable t_Delay pump, verificar) | U_WORD |  |  |
| 271 | sensor | Parámetro avanzado reg 271 (sin identificar) | U_WORD |  |  |
| 272 | sensor | Tipo de emisión (raw) | U_WORD |  |  |
| 274 | sensor | Precio del gas | U_WORD |  |  |
| 275 | sensor | Precio de la electricidad | U_WORD |  |  |
