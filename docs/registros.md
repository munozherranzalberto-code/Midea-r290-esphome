# Mapa de registros Modbus

Generado a partir de los archivos de `esphome/`. Dirección = registro holding (base 0) según la tabla Midea 0052003044313 **V-H** del mando cableado 120L, revisión para la Nature Plus (la V-G corresponde a la Nature) ([PDF](120L-modbus-mapping-0052003044313-V-H.pdf)).

Módulo `principal` = `midea-r290.yaml`; el resto son los módulos opcionales `midea-r290-<módulo>.yaml`.

| Reg | Módulo | Tipo | Nombre | Formato | Unidad | Escritura |
|---:|---|---|---|---|---|---|
| 1 | principal | select | Modo de funcionamiento | U_WORD |  | sí |
| 3 | principal | number | Consigna Tas ambiente | U_WORD | °C | sí |
| 4 | principal | number | Consigna T5s ACS | U_WORD | °C | sí |
| 5 | principal | sensor | Function setting (reg 5) | U_WORD |  |  |
| 7 | principal | select | Forzar ACS | U_WORD |  | sí |
| 8 | principal | select | Forzar TBH | U_WORD |  | sí |
| 9 | principal | select | Forzar IBH | U_WORD |  | sí |
| 10 | smartgrid | binary_sensor | Señal SG1 (SG Ready) | mask 0x0002 |  |  |
| 10 | smartgrid | binary_sensor | Señal SG2 (EVU) | mask 0x0004 |  |  |
| 11 | principal | number | Consigna T1s zona 1 | U_WORD | °C | sí |
| 12 | zona2 | number | Consigna T1s zona 2 | U_WORD | °C | sí |
| 13 | parametros | sensor | t_antilock SV1 y SV4 | U_WORD | s |  |
| 14 | zona2 | switch | Zona 2 (agua) | mask 0x0001 |  | sí |
| 15 | principal | switch | ACS | mask 0x0001 |  | sí |
| 16 | principal | switch | Zona 1 (agua) | mask 0x0001 |  | sí |
| 17 | principal | switch | Zonas 1 y 2 (temperatura ambiente) | mask 0x0001 |  | sí |
| 18 | principal | select | Curva climática zona 1 | U_WORD |  | sí |
| 19 | zona2 | select | Curva climática zona 2 | U_WORD |  | sí |
| 20 | principal | select | Nivel modo silencioso | U_WORD |  | sí |
| 21 | principal | binary_sensor | Desinfección en curso | mask 0x0010 |  |  |
| 100 | principal | sensor | Frecuencia compresor | U_WORD | Hz |  |
| 101 | principal | sensor | Modo actual (raw) | U_WORD |  |  |
| 102 | principal | sensor | Velocidad ventilador | U_WORD | rpm |  |
| 103 | principal | sensor | Apertura EXV1 | U_WORD | P |  |
| 104 | principal | sensor | Tw_in entrada PHE | S_WORD | °C |  |
| 105 | principal | sensor | Tw_out salida PHE | S_WORD | °C |  |
| 106 | principal | sensor | T3 condensador | S_WORD | °C |  |
| 107 | principal | sensor | T4 exterior | S_WORD | °C |  |
| 108 | principal | sensor | Tp descarga compresor | S_WORD | °C |  |
| 109 | principal | sensor | Th aspiración compresor | S_WORD | °C |  |
| 110 | principal | sensor | T1 impulsión total | S_WORD | °C |  |
| 111 | zona2 | sensor | Tw2 zona 2 | S_WORD | °C |  |
| 112 | principal | sensor | T2 líquido refrigerante | S_WORD | °C |  |
| 113 | principal | sensor | T2B gas refrigerante | S_WORD | °C |  |
| 114 | principal | sensor | Ta ambiente interior | S_WORD | °C |  |
| 115 | principal | sensor | T5 depósito ACS | S_WORD | °C |  |
| 116 | principal | sensor | P1 alta presión | U_WORD | kPa |  |
| 117 | principal | sensor | P2 baja presión | U_WORD | kPa |  |
| 118 | principal | sensor | Corriente ODU | U_WORD | A |  |
| 119 | principal | sensor | Tensión ODU | U_WORD | V |  |
| 120 | principal | sensor | Tbt1 depósito inercia sup | S_WORD | °C |  |
| 121 | principal | sensor | Tbt2 depósito inercia inf | S_WORD | °C |  |
| 122 | principal | sensor | Horas compresor | U_WORD | h |  |
| 123 | principal | sensor | Capacidad unidad | U_WORD | kW |  |
| 124 | principal | sensor | Código de error | U_WORD |  |  |
| 128 | principal | sensor | Status bit 1 (reg 128) | U_WORD |  |  |
| 128 | principal | binary_sensor | Desescarche | mask 0x0002 |  |  |
| 128 | principal | binary_sensor | Antihielo | mask 0x0004 |  |  |
| 128 | principal | binary_sensor | Retorno de aceite | mask 0x0008 |  |  |
| 128 | principal | binary_sensor | Encendido remoto válido | mask 0x0010 |  |  |
| 128 | principal | binary_sensor | Termostato ambiente calor (HT) | mask 0x0040 |  |  |
| 128 | principal | binary_sensor | Termostato ambiente frío (CL) | mask 0x0080 |  |  |
| 128 | principal | binary_sensor | Antihielo depósito ACS | mask 0x0200 |  |  |
| 129 | principal | sensor | Carga (load output) | U_WORD |  |  |
| 129 | principal | binary_sensor | IBH1 resistencia circuito | mask 0x0001 |  |  |
| 129 | principal | binary_sensor | IBH2 resistencia circuito | mask 0x0002 |  |  |
| 129 | principal | binary_sensor | TBH resistencia ACS | mask 0x0004 |  |  |
| 129 | principal | binary_sensor | Bomba interna Pump_i | mask 0x0008 |  |  |
| 129 | principal | binary_sensor | SV1 válvula 3 vías | mask 0x0010 |  |  |
| 129 | principal | binary_sensor | SV2 | mask 0x0020 |  |  |
| 129 | principal | binary_sensor | Bomba externa Pump_o | mask 0x0040 |  |  |
| 129 | principal | binary_sensor | Bomba recirculación ACS Pump_d | mask 0x0080 |  |  |
| 129 | zona2 | binary_sensor | Bomba zona 2 Pump_c | mask 0x0100 |  |  |
| 129 | principal | binary_sensor | SV3 | mask 0x0200 |  |  |
| 129 | principal | binary_sensor | Resistencia cárter | mask 0x0400 |  |  |
| 129 | principal | binary_sensor | Alarma | mask 0x1000 |  |  |
| 129 | principal | binary_sensor | Salida RUN | mask 0x2000 |  |  |
| 129 | principal | binary_sensor | Fuente auxiliar AHS | mask 0x4000 |  |  |
| 129 | principal | binary_sensor | Salida desescarche | mask 0x8000 |  |  |
| 130 | principal | sensor | Versión software módulo hidráulico | U_WORD |  |  |
| 132 | principal | sensor | Frecuencia objetivo compresor | U_WORD | Hz |  |
| 133 | principal | sensor | Corriente bus DC | U_WORD | A |  |
| 134 | principal | sensor | Tensión bus DC | U_WORD | V |  |
| 135 | principal | sensor | Temperatura módulo TF | S_WORD | °C |  |
| 136 | principal | sensor | T1s calculada curva Z1 | U_WORD | °C |  |
| 137 | zona2 | sensor | T1s calculada curva Z2 | U_WORD | °C |  |
| 138 | principal | sensor | Caudal de agua | U_WORD | m³/h |  |
| 139 | principal | sensor | Código límite corriente unidad exterior | U_WORD |  |  |
| 140 | principal | sensor | Capacidad módulo hidráulico | U_WORD | kW |  |
| 141 | solar | sensor | Tsolar panel solar | S_WORD | °C |  |
| 142 | cascada | sensor | Estado unidades esclavas (raw) | U_WORD |  |  |
| 143 | principal | sensor | Consumo eléctrico total (143-144) | U_DWORD | kWh |  |
| 145 | principal | sensor | Energía producida total (145-146) | U_DWORD | kWh |  |
| 148 | principal | sensor | Potencia calorífica instantánea | U_WORD | kW |  |
| 149 | principal | sensor | Potencia renovable calefacción | U_WORD | kW |  |
| 150 | principal | sensor | Consumo eléctrico calefacción instantáneo | U_WORD | kW |  |
| 151 | principal | sensor | COP calefacción instantáneo | U_WORD |  |  |
| 152 | cascada | sensor | Energía calefacción sistema (cascada) | U_DWORD | kWh |  |
| 154 | cascada | sensor | Energía renovable sistema (cascada) | U_DWORD | kWh |  |
| 156 | cascada | sensor | Consumo eléctrico sistema (cascada) | U_DWORD | kWh |  |
| 158 | principal | sensor | Energía calefacción acumulada | U_DWORD | kWh |  |
| 160 | principal | sensor | Energía renovable calefacción acumulada | U_DWORD | kWh |  |
| 162 | principal | sensor | Consumo eléctrico calefacción acumulado | U_DWORD | kWh |  |
| 164 | principal | sensor | SCOP calefacción acumulado | U_WORD |  |  |
| 165 | principal | sensor | Energía refrigeración acumulada | U_DWORD | kWh |  |
| 167 | principal | sensor | Energía renovable refrigeración acumulada | U_DWORD | kWh |  |
| 169 | principal | sensor | Consumo eléctrico refrigeración acumulado | U_DWORD | kWh |  |
| 171 | principal | sensor | EER refrigeración acumulado | U_WORD |  |  |
| 172 | principal | sensor | Energía ACS acumulada | U_DWORD | kWh |  |
| 174 | principal | sensor | Energía renovable ACS acumulada | U_DWORD | kWh |  |
| 176 | principal | sensor | Consumo eléctrico ACS acumulado | U_DWORD | kWh |  |
| 178 | principal | sensor | COP ACS acumulado | U_WORD |  |  |
| 179 | principal | sensor | Potencia frigorífica instantánea | U_WORD | kW |  |
| 180 | principal | sensor | Potencia renovable refrigeración | U_WORD | kW |  |
| 181 | principal | sensor | Consumo eléctrico refrigeración instantáneo | U_WORD | kW |  |
| 182 | principal | sensor | EER instantáneo | U_WORD |  |  |
| 183 | principal | sensor | Potencia ACS instantánea | U_WORD | kW |  |
| 184 | principal | sensor | Potencia renovable ACS instantánea | U_WORD | kW |  |
| 185 | principal | sensor | Consumo eléctrico ACS instantáneo | U_WORD | kW |  |
| 186 | principal | sensor | COP ACS instantáneo | U_WORD |  |  |
| 187 | principal | sensor | Versión protocolo Modbus | U_WORD |  |  |
| 188 | principal | sensor | Código de error extendido | U_WORD |  |  |
| 189 | principal | sensor | Status bit 2 (reg 189) | U_WORD |  |  |
| 190 | principal | sensor | Submodelo hidráulico | U_WORD |  |  |
| 191 | principal | sensor | TL tubería refrigerante ODU | S_WORD | °C |  |
| 192 | principal | sensor | Pump_i PWM | U_WORD | % |  |
| 193 | principal | sensor | T9i entrada segundo PHE | U_WORD | °C |  |
| 194 | principal | sensor | T9o salida segundo PHE | U_WORD | °C |  |
| 195 | principal | sensor | Apertura EXV2 | U_WORD | P |  |
| 196 | principal | sensor | Apertura EXV3 | U_WORD | P |  |
| 197 | principal | sensor | Velocidad ventilador 2 | U_WORD | rpm |  |
| 198 | principal | sensor | Status bit 3 (reg 198) | U_WORD |  |  |
| 198 | principal | binary_sensor | Operación refrigeración | mask 0x0008 |  |  |
| 198 | principal | binary_sensor | Operación calefacción | mask 0x0010 |  |  |
| 198 | principal | binary_sensor | Operación ACS | mask 0x0020 |  |  |
| 198 | principal | binary_sensor | Contabilidad energética habilitada | mask 0x0100 |  |  |
| 198 | principal | binary_sensor | IBH habilitado | mask 0x0400 |  |  |
| 198 | principal | binary_sensor | TBH habilitado | mask 0x8000 |  |  |
| 199 | principal | sensor | Modo bomba de calor (raw) | U_WORD |  |  |
| 201 | principal | sensor | Límite superior T1s refrigeración (raw) | U_WORD |  |  |
| 202 | principal | sensor | Límite inferior T1s refrigeración (raw) | U_WORD |  |  |
| 203 | principal | sensor | Límite superior T1s calefacción (raw) | U_WORD |  |  |
| 204 | principal | sensor | Límite inferior T1s calefacción (raw) | U_WORD |  |  |
| 205 | principal | sensor | Límite superior Tas | U_WORD | °C |  |
| 206 | principal | sensor | Límite inferior Tas | U_WORD | °C |  |
| 207 | principal | sensor | Límite superior T5s ACS | U_WORD | °C |  |
| 208 | principal | sensor | Límite inferior T5s ACS | U_WORD | °C |  |
| 209 | principal | number | Duración bomba Pump_D | U_WORD | min | sí |
| 210 | parametros | sensor | Parameter setting 1 (raw) | U_WORD |  |  |
| 210 | parametros | binary_sensor | Prioridad ACS | mask 0x0001 |  |  |
| 210 | parametros | binary_sensor | Termostato ambiente doble zona | mask 0x0002 |  |  |
| 210 | parametros | binary_sensor | Termostato ambiente fija modo | mask 0x0004 |  |  |
| 210 | parametros | binary_sensor | Función termostato ambiente | mask 0x0008 |  |  |
| 210 | parametros | binary_sensor | Función temperatura ambiente | mask 0x0010 |  |  |
| 210 | parametros | binary_sensor | Modo silencioso Pump_i habilitado | mask 0x0020 |  |  |
| 210 | parametros | binary_sensor | T1s calor alta temperatura | mask 0x0040 |  |  |
| 210 | parametros | binary_sensor | Calefacción habilitada | mask 0x0080 |  |  |
| 210 | parametros | binary_sensor | T1s frío alta temperatura | mask 0x0100 |  |  |
| 210 | parametros | binary_sensor | Refrigeración habilitada | mask 0x0200 |  |  |
| 210 | parametros | binary_sensor | Desinfección con Pump_d | mask 0x0400 |  |  |
| 210 | parametros | binary_sensor | Prioridad ACS habilitada | mask 0x0800 |  |  |
| 210 | parametros | binary_sensor | Pump_d habilitada | mask 0x1000 |  |  |
| 210 | parametros | binary_sensor | Desinfección habilitada | mask 0x2000 |  |  |
| 211 | parametros | sensor | Parameter setting 2 (raw) | U_WORD |  |  |
| 211 | parametros | binary_sensor | Función Tbt habilitada | mask 0x0002 |  |  |
| 211 | parametros | binary_sensor | Doble zona habilitada | mask 0x0008 |  |  |
| 211 | parametros | binary_sensor | Zona 2 calor alta temperatura | mask 0x0010 |  |  |
| 211 | parametros | binary_sensor | Zona 2 frío alta temperatura | mask 0x0020 |  |  |
| 211 | smartgrid | binary_sensor | Smart grid habilitado | mask 0x0080 |  |  |
| 211 | parametros | binary_sensor | M1M2 controla TBH | mask 0x0100 |  |  |
| 211 | solar | binary_sensor | Kit solar habilitado | mask 0x0200 |  |  |
| 211 | solar | binary_sensor | Control solar por SL1L2 | mask 0x0400 |  |  |
| 211 | parametros | binary_sensor | Tubería F ≥ 10 m | mask 0x0800 |  |  |
| 211 | parametros | binary_sensor | Función Tbt1 habilitada | mask 0x1000 |  |  |
| 211 | parametros | binary_sensor | T1T2 por RT o Ta_PCB | mask 0x2000 |  |  |
| 211 | parametros | binary_sensor | M1M2 AHS habilitado | mask 0x4000 |  |  |
| 211 | parametros | binary_sensor | Función ACS habilitada | mask 0x8000 |  |  |
| 212 | principal | sensor | dT5_On (histéresis ACS) | U_WORD | °C |  |
| 213 | principal | sensor | dT1S5 | U_WORD | °C |  |
| 215 | principal | sensor | T4 DHW máx | S_WORD | °C |  |
| 216 | principal | sensor | T4 DHW mín | S_WORD | °C |  |
| 217 | principal | sensor | Retardo TBH | U_WORD | min |  |
| 218 | principal | sensor | dT5 apagado TBH | U_WORD | °C |  |
| 219 | principal | sensor | T4 encendido TBH | S_WORD | °C |  |
| 220 | principal | sensor | T5s desinfección | U_WORD | °C |  |
| 221 | principal | sensor | Duración máxima desinfección | U_WORD | min |  |
| 222 | principal | sensor | Duración a alta temp. desinfección | U_WORD | min |  |
| 224 | principal | sensor | dT1 curva frío Z1 | U_WORD | °C |  |
| 225 | principal | sensor | dT curva frío Z1 | U_WORD | °C |  |
| 226 | principal | sensor | T4 máx curva frío | S_WORD | °C |  |
| 227 | principal | sensor | T4 mín curva frío | S_WORD | °C |  |
| 229 | principal | sensor | dT1 curva calor Z1 | U_WORD | °C |  |
| 230 | principal | sensor | dT curva calor Z1 | U_WORD | °C |  |
| 231 | principal | sensor | T4 máx curva calor | S_WORD | °C |  |
| 232 | principal | sensor | T4 mín curva calor | S_WORD | °C |  |
| 233 | principal | sensor | T4 encendido IBH | S_WORD | °C |  |
| 234 | principal | sensor | dT1 encendido IBH | U_WORD | °C |  |
| 235 | principal | sensor | Retardo IBH | U_WORD | min |  |
| 237 | principal | sensor | T4 encendido AHS | S_WORD | °C |  |
| 238 | principal | sensor | dT1 encendido AHS | U_WORD | °C |  |
| 240 | principal | sensor | Retardo AHS | U_WORD | min |  |
| 241 | principal | sensor | Duración máx. calentamiento ACS con bomba | U_WORD | min |  |
| 242 | principal | sensor | Duración limitada calentamiento ACS con bomba | U_WORD | min |  |
| 243 | principal | sensor | T4 auto mín frío | S_WORD | °C |  |
| 244 | principal | sensor | T4 auto máx calor | S_WORD | °C |  |
| 245 | principal | sensor | T1s modo vacaciones calor | U_WORD | °C |  |
| 246 | principal | sensor | T5s modo vacaciones ACS | U_WORD | °C |  |
| 250 | principal | sensor | Potencia IBH1 | U_WORD | W |  |
| 251 | principal | sensor | Potencia IBH2 | U_WORD | W |  |
| 252 | principal | sensor | Potencia TBH | U_WORD | W |  |
| 255 | principal | sensor | Secado suelo · días subida (t_DRYUP) | U_WORD |  |  |
| 256 | principal | sensor | Secado suelo · días pico (t_HIGHPEAK) | U_WORD |  |  |
| 257 | principal | sensor | Secado suelo · días bajada (t_DRYDOWN) | U_WORD |  |  |
| 258 | principal | sensor | Secado suelo · temperatura pico (t_DRYPEAK) | U_WORD |  |  |
| 259 | principal | sensor | Precalentamiento suelo · horas (t_ARSTH) | U_WORD |  |  |
| 260 | principal | sensor | T1s precalentamiento suelo | U_WORD | °C |  |
| 261 | principal | sensor | Curva frío Z1 · T1SetC1 | U_WORD | °C |  |
| 262 | principal | sensor | Curva frío Z1 · T1SetC2 | U_WORD | °C |  |
| 263 | principal | sensor | Curva frío Z1 · T4C1 | S_WORD | °C |  |
| 264 | principal | sensor | Curva frío Z1 · T4C2 | S_WORD | °C |  |
| 265 | principal | sensor | Curva calor Z1 · T1SetH1 | U_WORD | °C |  |
| 266 | principal | sensor | Curva calor Z1 · T1SetH2 | U_WORD | °C |  |
| 267 | principal | sensor | Curva calor Z1 · T4H1 | S_WORD | °C |  |
| 268 | principal | sensor | Curva calor Z1 · T4H2 | S_WORD | °C |  |
| 269 | principal | sensor | Nivel limitación potencia de entrada | U_WORD |  |  |
| 270 | principal | sensor | T4 renovación calor (t_T4_Fresh_H) | U_WORD mask 0x00FF | °C |  |
| 270 | principal | sensor | T4 renovación frío (t_T4_Fresh_C) | U_WORD mask 0xFF00 | °C |  |
| 271 | principal | sensor | Retardo bomba (t_Delay pump) | U_WORD |  |  |
| 272 | principal | sensor | Tipo de emisión (raw) | U_WORD |  |  |
| 273 | solar | sensor | Función solar | U_WORD mask 0x00FF |  |  |
| 273 | solar | sensor | Deltatsol | U_WORD mask 0xFF00 | °C |  |
| 274 | principal | binary_sensor | Conmutación AHS por PDC (EnSwitchPDC) | mask 0x0001 |  |  |
| 275 | principal | sensor | Precio del gas | U_WORD |  |  |
| 276 | principal | sensor | Precio de la electricidad | U_WORD |  |  |
| 277 | principal | sensor | Resistencia SETHEATER mín | U_WORD mask 0x00FF | °C |  |
| 277 | principal | sensor | Resistencia SETHEATER máx | U_WORD mask 0xFF00 | °C |  |
| 278 | principal | sensor | Señal SIGHEATER mín | U_WORD mask 0x00FF | V |  |
| 278 | principal | sensor | Señal SIGHEATER máx | U_WORD mask 0xFF00 | V |  |
| 279 | principal | sensor | Antibloqueo válvula t2 (t2_Antilock SV) | U_WORD | s |  |
| 280 | zona2 | sensor | Curva frío Z2 · T1SetC1 | U_WORD | °C |  |
| 281 | zona2 | sensor | Curva frío Z2 · T1SetC2 | U_WORD | °C |  |
| 282 | zona2 | sensor | Curva frío Z2 · T4C1 | S_WORD | °C |  |
| 283 | zona2 | sensor | Curva frío Z2 · T4C2 | S_WORD | °C |  |
| 284 | zona2 | sensor | Curva calor Z2 · T1SetH1 | U_WORD | °C |  |
| 285 | zona2 | sensor | Curva calor Z2 · T1SetH2 | U_WORD | °C |  |
| 286 | zona2 | sensor | Curva calor Z2 · T4H1 | S_WORD | °C |  |
| 287 | zona2 | sensor | Curva calor Z2 · T4H2 | S_WORD | °C |  |
| 288 | principal | sensor | Ajuste Ta (Ta_adj) | S_WORD | °C |  |
| 289 | parametros | binary_sensor | Función TBH habilitada (TBHEnFunc) | mask 0x0001 |  |  |
| 290 | smartgrid | sensor | Límite compresor tarifa cara | U_WORD | kW |  |
