<p align="center"><img src="docs/img/banner.svg" alt="Midea R290 · ESPHome" width="100%"></p>

<p align="center">
  <a href="https://github.com/munozherranzalberto-code/Midea-r290-esphome/releases"><img src="https://img.shields.io/github/v/release/munozherranzalberto-code/Midea-r290-esphome?style=flat-square&color=0a84ff" alt="Versión"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/munozherranzalberto-code/Midea-r290-esphome?style=flat-square" alt="Licencia MIT"></a>
  <img src="https://img.shields.io/badge/ESPHome-2026.12-000?style=flat-square&logo=esphome" alt="ESPHome">
  <img src="https://img.shields.io/badge/Home%20Assistant-listo-41BDF5?style=flat-square&logo=homeassistant&logoColor=white" alt="Home Assistant">
  <a href="https://github.com/munozherranzalberto-code/Midea-r290-esphome/stargazers"><img src="https://img.shields.io/github/stars/munozherranzalberto-code/Midea-r290-esphome?style=flat-square&color=f5a623" alt="Estrellas"></a>
</p>

<p align="center">
  <a href="https://munozherranzalberto-code.github.io/Midea-r290-esphome/"><img src="https://img.shields.io/badge/⚡_Instalar_en_1_clic-0a84ff?style=for-the-badge" alt="Instalar en 1 clic"></a>
</p>

Integración **local** de la aerotermia **Midea R290** (Nature / Nature Plus / M-Thermal) en Home Assistant mediante **ESPHome y Modbus RTU** (RS-485). Sin nube, sin pasarelas de pago y con el mando cableado **120L** que ya tienes.

*[English summary at the bottom](#english-summary).*

## ✨ Qué consigues

- 🌡️ **Todo a la vista:** temperaturas, caudal, presiones, frecuencia del compresor, PWM de la bomba, alarmas con su texto.
- ⚡ **Energía y rendimiento:** potencia y consumo instantáneos, acumulados y COP/SCOP de calefacción, ACS y refrigeración.
- 🎛️ **Control:** encendido por zonas, modo, consignas, curvas climáticas, ACS forzada, modo silencioso.
- 🧩 **Por módulos:** zona 2, kit solar, cascada, Smart Grid; activa solo lo que tengas.
- 🖱️ **Instalar en 1 clic** desde el navegador y **panel listo** sin HACS.
- 🔁 Lecturas cada 8-30 s, sin depender de internet.

> ⭐ Si te resulta útil, **dale una estrella**: ayuda a que otros lo encuentren.

## 📦 Qué incluye

| Carpeta | Contenido |
|---|---|
| `esphome/midea-r290.yaml` | Paquete ESPHome principal: todo lo común (temperaturas, caudal, energía, COP, presiones, alarmas, consignas, modos…) |
| `esphome/midea-r290-*.yaml` | Módulos opcionales según tu instalación: zona 2, solar, cascada, Smart Grid, parámetros |
| `firmware/` y `web/` | Firmware listo para instalar y página del instalador web (los publica GitHub Actions) |
| `esphome/aerotermia-ejemplo.yaml` | Dispositivo de ejemplo (Seeed XIAO ESP32-C6) |
| `homeassistant/packages/aerotermia_midea.yaml` | Códigos de error traducidos a texto y helpers para el blueprint |
| `homeassistant/blueprints/automation/` | Blueprint: cortar la bomba de radiadores si el depósito de inercia está frío |
| `homeassistant/dashboards/aerotermia.yaml` | Panel completo de 6 vistas |
| `docs/registros.md` | Mapa de registros Modbus |
| `docs/120L-modbus-mapping-0052003044313-V-H.pdf` | Tabla Modbus oficial de Midea (mando cableado 120L, rev. V-H) |
| `CHANGELOG.md` | Historial de versiones |

Probado en una **Midea R290 Nature Plus 14 kW monofásica** con módulo hidráulico monozona y depósito de inercia.

## ✅ Compatibilidad

El mapa de registros es el del **mando cableado Midea 120L** (tabla *0052003044313*). Esa tabla es común a muchas aerotermias fabricadas por Midea, también de otras marcas (Clivet, Immergas…).

Midea publica dos revisiones de la tabla:

- **V-G**: para la **Midea R290 Nature**.
- **V-H**: para la **Midea R290 Nature Plus**. Es la que sigue este paquete ([PDF en `docs/`](docs/120L-modbus-mapping-0052003044313-V-H.pdf), [fuente oficial](https://www.emhbt.com/content/dam/functional-site/emhbt/manual/m-thermal/r290-nature/modbus-mapping-table-120l/120L-modbus-mapping-0052003044313-V-H.pdf)).

Con una Nature (no Plus), compara antes los registros con la tabla V-G. Las primeras versiones de este paquete se hicieron a partir de la V-G y tenían estos desajustes en una Nature Plus:

- Bombas, válvulas y resistencias: reg **129** en V-H (se leían del 128).
- Parámetros 261-271 y precios de gas/electricidad: desplazados un registro.
- Registros 130-146 y 273-288: identificados en V-H.

Requisitos:

- El Modbus lo da el **mando cableado** por H1/H2: tiene que estar conectado.
- La dirección esclava es la de *HMI Address for BMS* (menú FOR SERVICEMAN).

## 🔌 Hardware

- Un ESP32 cualquiera. El ejemplo usa una **Seeed XIAO ESP32-C6**.
- Un transceptor **RS-485 a TTL de 3,3 V**. Lo más cómodo es uno con control de dirección automático; si usas un MAX485 con DE/RE, mira `flow_control_pin` en el paquete.
- Alimentación de 5 V para el ESP32.

### Cableado

```
ESP32 TX (GPIO16 / D6) ──► DI  ┐
ESP32 RX (GPIO17 / D7) ◄── RO  │ transceptor RS-485
3V3 / GND ─────────────────────┘
                  A (+) ──► H2 del módulo hidráulico
                  B (−) ──► H1 del módulo hidráulico
```

Bus: **9600 baudios, 8N1, esclavo 1**. Comprueba los bornes en el manual de tu unidad antes de conectar nada. Si ves errores de CRC, invierte A/B o revisa la masa.

## 🚀 Instalación

### Opción rápida: pulsar e instalar

Si tienes una **Seeed XIAO ESP32-C6** o un **ESP32 DevKit** y una aerotermia Midea con mando cableado **120L**:

1. Abre el **[instalador web](https://munozherranzalberto-code.github.io/Midea-r290-esphome/)** en Chrome o Edge.
2. Conecta el ESP32 por USB y pulsa **Instalar**.
3. Elige tu wifi al terminar.
4. En Home Assistant, pulsa **Configurar** cuando aparezca *aerotermia*.

El firmware incluye el paquete principal y todos los módulos. Para cambiar pines o módulos, adopta el dispositivo en el dashboard de ESPHome: se crea una configuración que apunta a este repositorio y puedes editarla.

Después sigue con los pasos 2-4 (paquete de Home Assistant, blueprint y panel).

### 1. ESPHome (configuración manual)

1. Copia `esphome/aerotermia-ejemplo.yaml` a tu carpeta de ESPHome.
2. Crea los secretos indicados en `esphome/secrets.example.yaml`.
3. Ajusta los pines en `substitutions` si no usas la XIAO ESP32-C6.
4. El bloque `packages` ya apunta a este repositorio. Para que no cambie sin avisar, fija una versión con `ref: v2.2.0` en lugar de `ref: main`. Si prefieres no depender de GitHub, usa la opción B (copia local).
5. Compila, flashea y adopta el dispositivo en Home Assistant.

Deja el nombre `aerotermia`: así las entidades quedan como `sensor.aerotermia_*` y el panel y el paquete funcionan sin tocar nada.

### Módulos opcionales

Activa en `files:` solo los que correspondan a tu instalación. Con todos activos tienes la tabla V-H completa (~240 puntos).

| Módulo | Actívalo si… |
|---|---|
| `midea-r290-zona2.yaml` | tienes instalación **bizona** (consigna, encendido y curva de la zona 2, Tw2, Pump_c) |
| `midea-r290-solar.yaml` | tienes **kit solar térmico** (Tsolar, función solar, Deltatsol) |
| `midea-r290-cascada.yaml` | tienes **varias unidades en cascada** |
| `midea-r290-smartgrid.yaml` | usas **SG Ready / EVU** o tarifas con límite de compresor |
| `midea-r290-parametros.yaml` | quieres ver la **configuración del mando** (funciones habilitadas, TBHEnFunc…) |

Si activas un módulo y tu unidad no tiene algún registro, en los logs verás `exception: 2` para ese registro y el resto seguirá funcionando. Cada registro opcional va en su propia petición Modbus.

> **Frecuencia de lectura.** Estado cada 8 s, energías cada 20 s y parámetros cada 30 s. Se cambian con las sustituciones `intervalo_rapido`, `intervalo_medio` e `intervalo_lento`.

> **Escala de temperaturas.** Lee el registro 189 (sensor *Status bit 2*). Si su BIT8 = 1, tu unidad trabaja en décimas: cambia las sustituciones a `temp_scale: "0.1"`, `mult_t1s: "2"`, `mult_tas: "2"`, `mult_t5s: "10"`.

### 2. Paquete de Home Assistant

1. En `configuration.yaml`, si aún no lo tienes:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

2. Copia `homeassistant/packages/aerotermia_midea.yaml` a `/config/packages/` y reinicia.

Esto crea:
- `sensor.aerotermia_descripcion_error`: el código de error en texto (E0, P1, H6…).
- `sensor.aerotermia_codigo_extendido_decodificado`
- Los helpers del blueprint: `input_number.aerotermia_tbt1_minima_bomba`, `input_number.aerotermia_tbt1_histeresis_bomba` e `input_boolean.aerotermia_deposito_frio`.

### 3. Blueprint de corte de bomba (opcional)

Si tienes una bomba de circulación propia (por ejemplo, un relé que mueve el agua del depósito de inercia a los radiadores), este blueprint la apaga cuando **Tbt1** (sonda superior del depósito) baja de la mínima. No la deja encender hasta que el depósito llega a **mínima + histéresis**.

[![Importar blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fmunozherranzalberto-code%2FMidea-r290-esphome%2Fblob%2Fmain%2Fhomeassistant%2Fblueprints%2Fautomation%2Fcorte_bomba_deposito_inercia.yaml)

- Sin dato de la sonda, por defecto **no bloquea**. Es configurable.
- Mientras bloquea, `input_boolean.aerotermia_deposito_frio` está en `on`. Añádelo como condición en tu automatización de la bomba, para que no intente encenderla y el blueprint tenga que apagarla otra vez.

### 4. Panel

No necesita nada de HACS: solo usa tarjetas de Home Assistant.

1. [![Abrir paneles](https://my.home-assistant.io/badges/lovelace_dashboards.svg)](https://my.home-assistant.io/redirect/lovelace_dashboards/) → **Añadir panel** → **Nuevo panel desde cero** → ábrelo.
2. **Editar** (lápiz) → **⋮** → **Editor de configuración en bruto**.
3. Borra lo que haya y pega el contenido de [`aerotermia.yaml`](https://raw.githubusercontent.com/munozherranzalberto-code/Midea-r290-esphome/main/homeassistant/dashboards/aerotermia.yaml). **Guardar.**

Vistas: Resumen · Circuitos · Rendimiento · Frigorífico · Diagnóstico · Configuración avanzada.

Si tu dispositivo ESPHome no se llama `aerotermia`, sustituye `aerotermia_` por el prefijo de tus entidades antes de pegarlo.

## 🛠️ Solución de problemas

- **Un grupo entero de sensores sale *unknown*.** El paquete pide los registros seguidos en una sola petición. Si tu unidad no tiene alguno, responde con *exception 2* y se pierde toda la petición. En los logs del ESP32 verás `Modbus error function code: 0x3 register NNN exception: 2`: el registro NNN es el inicio de la petición que falla. Los registros 273-288 ya van en peticiones separadas; si alguno falla en tu unidad, bórralo del paquete. En la Nature Plus 14 kW monozona no existen el 289 ni el 290 (módulos `smartgrid` y `parametros`).
- **Errores de CRC o *timeouts*.** Invierte A/B, revisa la masa común o, con un MAX485, configura `flow_control_pin`.
- **No responde nada.** Comprueba que el mando cableado está conectado y la dirección *HMI Address for BMS*.
- **Temperaturas ×10 o /10.** Revisa la escala de temperaturas (registro 189).

## ⚠️ Avisos

- **Escribir registros cambia la configuración real de la unidad.** Los `number`, `select` y `switch` escriben en la bomba de calor. Úsalos con cabeza.
- Las direcciones siguen la tabla **V-H** del mando 120L. Si tu unidad usa otra revisión, compara antes los registros.
- Sin kit solar térmico, Tsolar (reg 141) devuelve basura; por eso no se incluye.
- La tabla es genérica: no todos los registros existen en todos los modelos (segundo circuito, zona 2, solar…).
- Proyecto no oficial, sin relación con Midea. Úsalo bajo tu responsabilidad.

## 🤝 Contribuir

Si tienes otro modelo o potencia (4-16 kW, trifásica, bizona…), abre un *issue* o un *pull request* con las lecturas que te difieran y los registros que tu unidad no admita (*exception 2* en los logs).

## 🙌 Créditos

Proyecto de [@munozherranzalberto-code](https://github.com/munozherranzalberto-code), hecho con la ayuda de conocidos que han aportado pruebas, ideas y conocimientos, y con la asistencia de [Claude](https://claude.ai) (Anthropic) para el código y la documentación.

## 💬 ¿Dudas?

Si tienes cualquier duda, pregunta sin problema: abre un [*issue*](https://github.com/munozherranzalberto-code/Midea-r290-esphome/issues) y te respondo en cuanto pueda.

## 📄 Licencia

MIT. Ver [LICENSE](LICENSE).

---

## English summary

**One-click install:** open the [web installer](https://munozherranzalberto-code.github.io/Midea-r290-esphome/) (Chrome/Edge), plug the ESP32 over USB and press *Instalar*.

Local Home Assistant integration for **Midea R290** heat pumps (Nature Plus / M-Thermal R290) using **ESPHome over Modbus RTU** (RS-485, 9600 8N1, slave 1, terminals H1/H2).

- `esphome/midea-r290.yaml`: reusable ESPHome package with ~200 registers. Include it through `packages:` (remote GitHub package, pin `ref: v2.2.0`, or local copy) and set `tx_pin` / `rx_pin`. Polling: 8 s / 20 s / 30 s.
- `esphome/midea-r290-*.yaml`: optional modules, enable the ones matching your installation: `zona2` (dual zone), `solar` (solar thermal kit), `cascada` (cascade), `smartgrid` (SG Ready / EVU / tariffs), `parametros` (controller configuration bits). With all of them you get the full V-H table.
- `homeassistant/packages/`: error codes decoded to text, plus the helpers used by the blueprint.
- `homeassistant/blueprints/`: stops a circulation pump when the buffer tank top temperature (Tbt1) drops below a configurable threshold, with hysteresis.
- `homeassistant/dashboards/`: full 6-view dashboard, native cards only (no HACS). Create an empty dashboard, open the raw configuration editor and paste the file.

Register map: Midea **120L wired controller** Modbus table 0052003044313 (PDF in `docs/`), shared by many Midea-built heat pumps. Entity names and documentation are in Spanish. Follows table revision V-H (Nature Plus); revision V-G is for the Nature. Tested on a Nature Plus 14 kW, single phase. Unofficial project, use at your own risk.

**Credits.** Built by [@munozherranzalberto-code](https://github.com/munozherranzalberto-code) with help from friends who contributed testing, ideas and know-how, and with assistance from [Claude](https://claude.ai) (Anthropic) for the code and documentation.

**Questions?** Feel free to ask: open an [issue](https://github.com/munozherranzalberto-code/Midea-r290-esphome/issues) and I will answer as soon as I can.
