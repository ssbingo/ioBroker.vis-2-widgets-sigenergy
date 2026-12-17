![Logo](../../admin/vis-2-widgets-sigenergy.png)
# ioBroker.vis-2-widgets-sigenergy

[![Versión NPM](https://img.shields.io/npm/v/iobroker.vis-2-widgets-sigenergy.svg)](https://www.npmjs.com/package/iobroker.vis-2-widgets-sigenergy)
[![Descargas](https://img.shields.io/npm/dm/iobroker.vis-2-widgets-sigenergy.svg)](https://www.npmjs.com/package/iobroker.vis-2-widgets-sigenergy)
![Número de instalaciones](https://iobroker.live/badges/vis-2-widgets-sigenergy-installed.svg)
![Versión actual en el repositorio estable](https://iobroker.live/badges/vis-2-widgets-sigenergy-stable.svg)

[![NPM](https://nodei.co/npm/iobroker.vis-2-widgets-sigenergy.png?downloads=true)](https://nodei.co/npm/iobroker.vis-2-widgets-sigenergy/)

**Pruebas:** ![Prueba y publicación](https://github.com/ssbingo/ioBroker.vis-2-widgets-sigenergy/workflows/Test%20and%20Release/badge.svg)

## Adaptador vis-2-widgets-sigenergy para ioBroker

Conjunto de widgets VIS-2 para el adaptador de almacenamiento de energía Sigenergy (`ioBroker.sigenergy`).
Contiene 11 widgets para la visualización y el control del flujo de energía, la casa energética, el estado de la batería, la potencia en tiempo real, las estadísticas diarias, el cargador AC, el cargador DC, el inversor, la vista general de los microinversores SigenMicro, los strings fotovoltaicos y el nivel de carga del vehículo.

Desde la versión 2.0.0, los widgets son un conjunto de widgets React nativo de vis-2 (React 19, MUI 9).

## Requisitos

- ioBroker con el adaptador `sigenergy` instalado y configurado
- Adaptador ioBroker VIS-2 (≥ 2.20.0) — vis-2 2.20 es la primera versión basada en React 19 y MUI 9
- La VIS clásica (vis-1) no es compatible

## Actualización desde 1.x

- Los widgets existentes siguen funcionando sin tener que volver a colocarlos: los ID de widget y todos los ajustes (ID de objeto, títulos, modo oscuro, nombres) son los mismos que antes.
- Primero hay que actualizar vis-2 a la versión 2.20.0 o posterior. Las versiones anteriores de vis-2 funcionan con React 18 y no pueden cargar este conjunto de widgets.
- Todos los textos siguen el idioma de vis-2 (11 idiomas). Los títulos introducidos por el usuario se conservan; un título vacío muestra el título predeterminado en el idioma del usuario.
- Las explicaciones de estado (cargador AC/DC) se muestran como información emergente que ya no queda recortada por el widget y sigue siendo legible con cualquier tamaño de widget.

## Widgets

### Diagrama de flujo de energía
Muestra el flujo de energía actual entre los paneles solares, la batería, la red y el hogar como un diagrama SVG animado.
Las flechas animadas visualizan las conexiones activas en tiempo real.

**OIDs:** `pvPower`, `essPower`, `gridActivePower`, `housePower`, `essSoc`

![Diagrama de flujo de energía](../../img/widget-energiefluss.png)

#### Direcciones del flujo

| Punto de datos | Valor > 0 | Valor < 0 |
|---|---|---|
| `essPower` | Batería cargándose → flecha del centro a la batería | Batería descargándose → flecha de la batería al centro |
| `gridActivePower` | Consumo de red → flecha de la red al centro | Inyección a la red → flecha del centro a la red |
| `pvPower` | PV produciendo → flecha del PV al centro | — |
| `housePower` | Hogar consumiendo → flecha del centro al hogar | — |

### Casa energética
Muestra el flujo de energía como una casa isométrica con garaje, coche y los dispositivos Sigenergy: PV en el tejado, batería SigenStor y pasarela en la pared de la casa, wallbox AC en el garaje, cargador DC delante, una planta solar de balcón con SigenMicro en el tejado del garaje y la conexión a la red. Trazos animados recorren los cables en la dirección del flujo de energía, más rápido cuanto mayor es la potencia. El día y la noche siguen al sol en la ubicación de la configuración del sistema de ioBroker. Todo está dibujado con gráficos vectoriales, por lo que el widget se ve nítido en cualquier tamaño y conserva sus proporciones.

**OIDs:** `pvPower`, `housePower`, `essPower`, `essSoc`, `gridActivePower`, `acCharger.chargingPower`, `acCharger.systemState`, `dcCharger.outputPower`, `dcCharger.runningState`, `sigenmicro.totalPower`; opcional: temperatura exterior (`oid_temp`) y un texto de estado (`oid_status`)

![Casa energética de día](../../img/widget-energiehaus.png)
![Casa energética de noche](../../img/widget-energiehaus-nacht.png)
![Casa energética bajo la lluvia](../../img/widget-energiehaus-regen.png)

| Ajuste | Predeterminado | Descripción |
|---|---|---|
| sig_daynight | Automático | Automático (posición del sol), siempre día o siempre noche |
| sig_animation | activado | Flujo animado a lo largo de los cables |
| `sig_show_garage`, `sig_show_car`, `sig_show_ac`, `sig_show_dc`, `sig_show_micro` | activado | Mostrar u ocultar garaje, coche, cargador AC, cargador DC y planta de balcón. La planta de balcón requiere el garaje; sin garaje, la wallbox AC cuelga de la pared de la casa |

**Tiempo (opcional):** con un estado meteorológico el cielo sigue el tiempo real — sol, nubes, lluvia, nieve, niebla o tormenta; sin él permanece despejado. Se usa el código independiente del idioma del adaptador meteorológico; los textos meteorológicos en inglés también se reconocen.

| Adaptador | Condición meteorológica | Nubosidad (%) | Precipitación (mm/h) | Código meteorológico numérico |
|---|---|---|---|---|
| open-meteo-weather | `…weather.current.weather_code` | `…weather.current.cloud_cover` | `…weather.current.precipitation` | Automático |
| openweathermap | `forecast.current.icon` | `forecast.current.clouds` | `forecast.current.precipitation` | Automático |
| daswetter | `location_1.ForecastHourly.Current.symbol` | `…Current.clouds` | `…Current.rain` | Símbolo de DasWetter |

daswetter solo escribe el canal `Current` con la opción de copiar la hora actual; si no, use `ForecastHourly.Hour_1`. `symbol_URL` también funciona, con el código en Automático.

La nubosidad y la precipitación precisan la condición o la sustituyen; la precipitación a 1 °C o menos se dibuja como nieve.

### Estado de la batería y previsiones
Muestra SOC, SOH, potencia de carga y previsiones de tiempo de carga completa, autonomía restante, autoconsumo y tasa de autarquía.

**OIDs:** `essSoc`, `essSoh`, `essPower`, `batteryTimeToFull`, `batteryTimeRemaining`, `selfConsumptionRate`, `autarkyRate`

![Estado de la batería y previsiones](../../img/widget-batterie.png)

### Potencia en tiempo real
Vista de lista compacta de todos los valores de potencia actuales con indicadores de dirección codificados por colores.

**OIDs:** `pvPower`, `essPower`, `gridActivePower`, `housePower`, `essSoc`

![Potencia en tiempo real](../../img/widget-leistung.png)

### Estadísticas de energía
Resumen diario con tasa de autarquía, autoconsumo, historial de SOC, energía de carga/descarga y cobertura de la batería.

**OIDs:** `autarkyRate`, `selfConsumptionRate`, `dayMaxSoc`, `dayMinSoc`, `essDailyChargeEnergy`, `essDailyDischargeEnergy`, `batteryCoverageToday`, `batteryDailyChargeTime`

![Estadísticas de energía](../../img/widget-statistiken.png)

### Cargador AC (Sigen EVAC)
Monitorización y control del cargador AC Sigenergy (EVAC). Muestra la potencia de carga, el estado del sistema, la potencia nominal, la corriente nominal y el consumo total de energía. Las alarmas se resaltan con colores. La insignia de estado muestra el estado de carga simplificado según IEC 61851-1 (Inicialización, Libre, Conectado, Cargando, Error); al pasar el ratón por encima se muestra una explicación detallada del estado actual. La corriente de carga se puede ajustar directamente mediante un control deslizante (de 6 A hasta la corriente nominal del cargador); el límite superior se puede restringir adicionalmente con el ajuste del widget `sig_maxCurrent`. Durante una carga activa, el botón Start está bloqueado y el botón Stop se resalta.

**OIDs:** `acCharger.systemState`, `acCharger.chargingPower`, `acCharger.totalEnergyConsumed`, `acCharger.ratedPower`, `acCharger.ratedCurrent`, `acCharger.alarm1/2/3`, `acCharger.control.startStop`, `acCharger.control.outputCurrent`

![Cargador AC](../../img/widget-ac-charger.png)

### Cargador DC
Monitorización y control del cargador DC Sigenergy. Muestra la potencia de salida, el SOC del vehículo con barra de progreso, la tensión de la batería del vehículo, la corriente de carga y la energía y duración de la sesión de carga actual. La insignia de estado muestra el estado operativo de la estación de carga (`dcCharger.runningState`: libre, conectado/preparación, programado, cargando, descargando, finalizado, aviso, fallo/no disponible); al pasar el ratón por encima se muestra una explicación detallada. Durante una carga o descarga activa, el botón Start está bloqueado y el botón Stop se resalta. Si el OID de estado no está configurado, se deriva del OID de potencia de salida; sin valor de estado, la insignia recurre a la potencia de salida y la información emergente explica el motivo según la versión de protocolo detectada por el adaptador.

**OIDs:** `dcCharger.runningState`, `dcCharger.outputPower`, `dcCharger.vehicleSoc`, `dcCharger.vehicleBatteryVoltage`, `dcCharger.chargingCurrent`, `dcCharger.currentChargingCapacity`, `dcCharger.currentChargingDuration`, `dcCharger.control.startStop`, `info.protocolVersion` (`oid_protocol`)

![Cargador DC](../../img/widget-dc-charger.png)

### Inversor
Monitorización y control completos del inversor con navegación por pestañas. Muestra el estado operativo, los datos de potencia, las temperaturas de la batería, las tensiones de fase, los 5 registros de alarma y la información del dispositivo (modelo, número de serie, firmware).

| Pestaña | Contenido |
|---|---|
| **Potencia** | Potencia activa, potencia PV, potencia de carga/descarga de batería, control deslizante de cuota de potencia (de −100 % a +100 %) |
| **Batería** | SOC y SOH con barras, temperatura/tensión media de celdas, temperatura máx./mín. |
| **Red** | Tensiones de fase L1/L2/L3, frecuencia de red, factor de potencia, temperatura interna PCS |
| **Alarmas** | 5 registros de alarma (PCS ×2, ESS, pasarela, cargador DC) con código hex y marcado de color |
| **Info** | Tipo de modelo, número de serie, versión de firmware, interruptor Remote-EMS |

![Inversor](../../img/widget-inverter.png)

**OIDs:** `inverter.activePower`, `inverter.pvPower`, `inverter.essChargeDischargePower`, `inverter.runningState`, `inverter.essBatterySoc/Soh`, `inverter.essAvgCellTemperature/Voltage`, `inverter.phaseA/B/CVoltage`, `inverter.gridFrequency`, `inverter.pcsInternalTemp`, `inverter.alarm1–5`, `inverter.firmwareVersion`, `inverter.modelType`, `inverter.serialNumber`, `inverter.control.startStop`, `plant.control.remoteEmsEnable`, `inverter.control.activePowerPercent`

### PV Power
Visualización de hasta 3 strings PV con valores de potencia en vivo y flechas de flujo animadas hacia el inversor híbrido. Los colores de las flechas cambian dinámicamente según la potencia (naranja <1 kW, amarillo <2 kW, verde >2 kW).

#### Configuración del widget
| Parámetro | Tipo | Predeterminado | Descripción |
|---|---|---|---|
| oid_pv1 … oid_pv3 | OID | sigenergy.0.plant.pv1Power … pv3Power | OIDs de potencia por cadena PV |
| oid_pvtotal | OID | sigenergy.0.plant.pvPower | OID de potencia PV total |
| sig_title | texto | PV Power | Título del widget |
| sig_name1 … sig_name3 | texto | String 1 … String 3 | Nombres configurables por cadena |
| sig_darkmode | checkbox | true | Modo oscuro / claro |

![PV Power](../../img/PV-PowerOverview.png)

**OIDs:** `plant.pv1Power`, `plant.pv2Power`, `plant.pv3Power`, `plant.pvPower`

### Vista general SigenMicro
Vista general y detallada de los microinversores SigenMicro. Desde `ioBroker.sigenergy` 3.5.0 el adaptador los lee a través de la nube de Sigenergy (pestaña «SigenMicro (Cloud)» en los ajustes del adaptador) y crea un dispositivo por microinversor en `sigenergy.0.sigenmicro.<número de serie>`. **Requiere `ioBroker.sigenergy` ≥ 3.5.0 con la nube activada.** La nube se consulta cada 300 s (OpenAPI) o 60 s (interfaz de la app), por lo que el widget no puede actualizarse más rápido.

| Pestaña | Contenido |
|---|---|
| **Overview** | Todos los dispositivos como bus de CA animado con el estado de cada uno; mosaicos de potencia de CA (total del adaptador `sigenmicro.totalPower`, si no, la suma de los dispositivos), producción de hoy, producción total y dispositivos en línea |
| **una pestaña por dispositivo** | Imagen, nombre, potencia nominal, número de serie, firmware, hora de la última actualización de la nube, insignia de estado, todos los valores en tiempo real con unidad y OID, y las entradas FV pv1 … pv4 que comunica el adaptador |

#### Estado
| Estado | Condición | Visualización |
|---|---|---|
| Producing | `online` = true, `activePower` > 0 | verde, bus animado |
| Online | `online` = true, `activePower` = 0 | azul |
| Offline | `online` = false — normal por la noche | gris |
| No data | todavía no se ha recibido ningún valor | gris |

Si `info.cloudConnection` es `false`, el widget muestra el aviso «Cloud connection lost», ya que los valores pueden estar desactualizados.

#### Diseño dinámico
| Dispositivos | Filas | Tamaño imagen |
|---|---|---|
| 1–5 | 1 fila | 80 × 90 px |
| 6–10 | 1 fila | 52 × 60 px |
| 11–15 | 2 filas | 46 × 52 px |
| 16–20 | 2 filas | 40 × 46 px |

#### Ajustes del widget
| Parámetro | Tipo | Predeterminado | Descripción |
|---|---|---|---|
| micro_count | número (1–20) | 3 | Número de microinversores a mostrar |
| sig_title | texto | SigenMicro Micro-Inverter | Título del widget |
| sig_darkmode | checkbox | true | Modo oscuro / claro |
| micro_device1 … micro_device20 | selección | — | Microinversor de la lista de dispositivos SigenMicro de las instancias sigenergy (número de serie y nombre). El widget lee por sí mismo todos los estados del dispositivo. Los widgets de la 1.x conservan su selección de estado anterior |
| micro_take_all | botón | — | Adopta de una vez todos los dispositivos SigenMicro de la cuenta (número y selección) |
| micro_name1 … micro_name20 | texto | — | Nombre mostrado del dispositivo (predeterminado: Micro 01, Micro 02, …) |

![Vista general SigenMicro — Overview](../../img/widget-microinverter_01.png)

![Vista general SigenMicro — Detalle](../../img/widget-microinverter_02.png)

**Estados por dispositivo (`sigenergy.0.sigenmicro.<serial>`):**
online, activePower, reactivePower, pvPower, pv1…pv4.voltage / current / power, gridVoltage, gridCurrent, gridFrequency, powerFactor, temperature, insulationResistance, dailyYield, totalYield, serialNumber, firmware, ratedPower, lastUpdate

**Además:** `sigenergy.0.sigenmicro.totalPower`, `sigenergy.0.info.cloudConnection` — la instancia se toma del OID seleccionado

> **Actualización desde la 1.8.x:** los antiguos estados Modbus (`runningState`, `outputPower`, `mppt*`, `modelType` …) ya no existen en el adaptador. Vuelva a elegir los microinversores en los ajustes del widget — en la lista o con «Adoptar todos los SigenMicro».

### Nivel de carga del vehículo (EV SOC)
Muestra una imagen de vehículo configurable (p. ej. Fiat 500e) como elemento visual central. Un badge de color en la esquina superior derecha muestra un símbolo de rayo, el nivel de carga actual en porcentaje y la etiqueta «CARGA» (traducida). Una barra de progreso en la parte inferior refleja el SOC actual. Cuando el estado de carga opcional está activo, el badge emite un brillo verde pulsante.

#### Lógica de colores
| Nivel de carga | Color |
|---|---|
| ≤ 15 % | Rojo (#f87171) |
| ≤ 35 % | Amarillo (#fbbf24) |
| > 35 % | Verde (#4ade80) |

![EV SOC](../../img/widget-autoLadestand.png)

**OIDs:** `oid_ev_soc`, `oid_charging`

## Apariencia

Todos los widgets admiten un **modo claro y oscuro**, conmutable mediante el ajuste de widget `Modo oscuro`. Los widgets se escalan con su tamaño: el ancho y el alto siguen al widget de forma independiente, mientras que el texto mantiene sus proporciones.

## Changelog
### 2.2.1 (2026-12-17)
* (ssbingo) **Inversor: Remote EMS usa un estado existente.** `inverter.control.remoteEmsDispatchEnable` se eliminó del protocolo Modbus (V2.8) y del adaptador; el valor predeterminado es ahora `plant.control.remoteEmsEnable`, que cambia el modo de funcionamiento de toda la planta. En los widgets existentes el interruptor queda oculto hasta que se elija este estado en los ajustes del widget
* (ssbingo) Vista general de SigenMicro: elegir un dispositivo ahora elimina realmente el estado antiguo (p. ej. `sigenmicro.11.outputPower`) del widget. Los restos de versiones anteriores se eliminan al seleccionar el widget en el editor y abrir el grupo de ajustes
* (ssbingo) Inversor: el botón Parar de un inversor en marcha siempre envía Parar; antes podía enviar Iniciar
* (ssbingo) Dependencias actualizadas

### 2.2.0 (2026-11-18)
* (ssbingo) **La casa energética muestra el tiempo real:** con un estado meteorológico (código WMO de open-meteo-weather, icono o id de OpenWeatherMap, símbolo de DasWetter, icono de AccuWeather o un texto en inglés), opcionalmente nubosidad y precipitación, el cielo muestra sol, nubes, lluvia, nieve, niebla o tormenta en lugar de siempre el sol; el símbolo junto a la temperatura sigue el tiempo

### 2.1.0 (2026-11-18)
* (ssbingo) **Nuevo widget "Casa energética":** el flujo de energía como casa isométrica con garaje, coche, PV en el tejado, SigenStor y pasarela en la pared, wallbox AC, cargador DC, una planta de balcón con SigenMicro en el tejado del garaje y la conexión a la red; cables animados en la dirección del flujo, día y noche según la posición del sol, temperatura exterior y texto de estado opcionales, cada parte se puede ocultar

### 2.0.2 (2026-11-18)
* (ssbingo) SigenMicro: nueva barra de pestañas — "Resumen" mantiene su ancho, las pestañas de los dispositivos se reparten el resto en columnas iguales y ya no se salen del widget; hasta 3 dispositivos las pestañas muestran los nombres, con más dispositivos números compactos 01, 02 … (como en los nodos, nombre como información emergente); más de 10 dispositivos en dos filas como los nodos
* (ssbingo) SigenMicro: las etiquetas quedan exactamente debajo de sus nodos, cada fila de etiquetas justo debajo de su fila de nodos; un clic en un nodo o una etiqueta abre la pestaña de detalle del dispositivo; mejor contraste de los textos de los mosaicos; si varios dispositivos seleccionados informan el mismo nombre, se muestra el número de serie
* (ssbingo) Widgets estirados: los textos ya no se comprimen dos veces, los textos centrados permanecen centrados y los títulos de los cargadores AC/DC, del inversor y de la batería, así como la insignia de estado y el encabezado de sección de SigenMicro, conservan sus proporciones

### 2.0.1 (2026-11-17)
* (ssbingo) Capturas de pantalla del README renovadas: todos los widgets tal como los muestra el conjunto de widgets React en vis-2 2.20, con textos en inglés
* (ssbingo) Dependencias actualizadas (vite 7.3.8, `@iobroker/gui-components` 10.4.6, `@iobroker/testing` 6.3.2)

### 2.0.0 (2026-11-17)
* (ssbingo) **Breaking:** los widgets son ahora un conjunto de widgets React nativo de vis-2 (React 19, MUI 9) y requieren vis-2 2.20.0 o posterior. La VIS clásica (vis-1) ya no es compatible
* (ssbingo) Los widgets existentes siguen funcionando sin tener que volver a colocarlos: los ID de widget y todos los ajustes no han cambiado
* (ssbingo) Todos los textos están traducidos a los 11 idiomas de ioBroker (antes mayoritariamente en alemán). Los títulos introducidos se conservan; un título vacío muestra el título predeterminado en el idioma del usuario
* (ssbingo) Cargador AC/DC: la explicación del estado es una información emergente de MUI que ya no queda recortada por el widget; la corriente de carga y la cuota de potencia EMS son controles deslizantes de MUI que escriben el valor al soltarlos
* (ssbingo) El editor de vis-2 ya no envía comandos; un clic allí solo selecciona el widget
* (ssbingo) Flujo de energía: el ajuste «Flujo animado» ahora tiene efecto
* (ssbingo) SigenMicro: la pestaña de detalles muestra los valores en tres columnas y el ID de objeto en una sola línea
* (ssbingo) SigenMicro: los microinversores se eligen en el editor por dispositivo (número de serie y nombre) entre los dispositivos SigenMicro de las instancias sigenergy; el widget lee por sí mismo todos los estados. Nuevo botón «Adoptar todos los SigenMicro» que adopta todos los dispositivos de una vez. Los widgets de la 1.x siguen funcionando con su selección de estado anterior
* (ssbingo) Compilación con Vite y federación de módulos; los widgets se probaron en vis-2 2.20.11

### 1.9.1 (2026-11-17)
* (ssbingo) vis-2 2.20.x: los widgets vuelven a aplicar ellos mismos `box-sizing: border-box` a su contenido. vis-2 2.20 ya no carga el `CssBaseline` de MUI, que antes cambiaba todo el documento a border-box, por lo que tarjetas, mosaicos y botones con relleno podían quedar más anchos de lo previsto. La regla solo afecta a este conjunto de widgets; el conjunto no contiene código React/MUI y funciona como conjunto de widgets vis clásico en vis-2 2.20 (React 19, MUI 9)

### 1.9.0 (2026-11-17)
* (ssbingo) **Vista general SigenMicro rehecha para la nueva conexión a la nube de `ioBroker.sigenergy` 3.5.0.** El widget lee ahora `sigenergy.0.sigenmicro.<número de serie>.*` (online, activePower, pvPower, entradas FV pv1…pv4, valores de red, temperatura, resistencia de aislamiento, producción, firmware, potencia nominal, última actualización), el total de la cuenta `sigenmicro.totalPower` e `info.cloudConnection`. Se elimina el antiguo modelo de registros Modbus (`runningState`, `outputPower`, `mppt*`, `modelType`)
* (ssbingo) SigenMicro: estado derivado de `online` y de la potencia de CA (Producing / Online / Offline / No data), aviso al perderse la conexión con la nube, hora de la última actualización de la nube y potencia nominal en la pestaña de detalle, entradas FV solo si se comunican, nuevo nombre opcional por dispositivo (`micro_nameN`), todos los textos del widget en inglés
* (ssbingo) SigenMicro: el OID de anclaje puede ser cualquier estado del microinversor; los estados derivados se suscriben ahora mediante `vis.conn.subscribe` (VIS solo suscribe los OID de atributos) y se liberan al eliminar el widget. **Tras la actualización, vuelva a seleccionar para cada `oid_microN` un estado en `sigenergy.0.sigenmicro.<número de serie>`**
* (ssbingo) CI: workflow de fusión automática de Dependabot actualizado desde la plantilla de ioBroker — usa `pull_request` en lugar de `pull_request_target` (#46, #47); `@iobroker/testing` actualizado de 6.2.1 a 6.3.1

### 1.8.11 (2026-09-12)
* (ssbingo) CI: las pruebas del paquete se ejecutan ahora con Node.js 22, 24 y 26 (nuevo trabajo `adapter-tests`, comprobador de repositorio #41); `@iobroker/testing` actualizado de 5.3.0 a 6.2.1

### 1.8.10 (2026-09-07)
* (ssbingo) Eliminada la entrada `admin` de `globalDependencies`: un conjunto de widgets no tiene interfaz de administración, por lo que no es necesario exigir ninguna versión de admin (comprobador de repositorio S1091)

### 1.8.9 (2026-09-07)
* (ssbingo) Cargador DC: una estación que marca su registro de estado operativo como no válido ya no muestra una insignia roja «Unbekannt». El protocolo Sigenergy señala «registro no válido» poniendo todos los bits a uno, y un SigenStor EC **con** cargador DC responde así para el registro 31513 mientras los registros vecinos (potencia nominal, producción FV, contadores) se leen con normalidad. En ese caso la insignia se deriva de la potencia de salida y la información emergente aclara que no se trata de un problema del adaptador ni de configuración
* (ssbingo) Cargador DC: también se reconoce el valor bruto 65535, por lo que la insignia es correcta igualmente con versiones del adaptador anteriores a 3.3.1, que transmiten el valor en lugar de no informar ninguno
* (ssbingo) Cargador DC: nuevo ajuste de OID `oid_protocol` (predeterminado `sigenergy.0.info.protocolVersion`). Antes la versión del protocolo se derivaba solo del prefijo de la instancia; VIS no suscribe tal OID, `vis.states` quedaba vacío y la información emergente afirmaba «versión de protocolo aún no detectada» aunque el adaptador había detectado V2.9 al arrancar. Declarada como atributo `/id` normal se suscribe como cualquier otro OID
* (ssbingo) Cargador DC: cuando la versión del protocolo no se puede leer, la información emergente ya no afirma que no se detectó ninguna, sino que indica que aquí no es legible y remite al nuevo ajuste
* (ssbingo) Cargador DC: reformulada la información emergente que aparece cuando el adaptador no informa estado aunque el dispositivo anuncia protocolo V2.8 o superior; ya no afirma que haga falta actualizar el adaptador, pues la propia estación puede marcar el registro como no válido

### 1.8.8 (2026-09-07)
* (ssbingo) Cargador DC: si no se ha configurado el OID de estado, se deriva del OID de potencia de salida (…dcCharger.outputPower → …dcCharger.runningState), de modo que los widgets colocados antes de 1.8.7 muestran el estado operativo sin editarlos
* (ssbingo) Cargador DC: si no hay estado operativo disponible, la información emergente explica el motivo según la versión de protocolo detectada por el adaptador (`info.protocolVersion` / `info.protocolLevel`): el registro 31513 requiere el protocolo Sigenergy V2.8; con V2.8 o superior remite al registro del adaptador o a una actualización del adaptador; la potencia de salida negativa se muestra como descarga

### 1.8.7 (2026-09-07)
* (ssbingo) Cargador DC: nuevo OID de estado `dcCharger.runningState` (predeterminado): la insignia de estado muestra ahora el estado operativo de la estación de carga (libre, conectado/preparación, programado, cargando, descargando, finalizado, aviso, fallo/no disponible) con una explicación detallada como información emergente; sin el OID, la insignia se deriva de la potencia de salida como antes
* (ssbingo) Cargador DC: durante una carga o descarga activa, el botón Start está bloqueado y el botón Stop se resalta; la potencia de salida negativa (descarga) se muestra en morado

### 1.8.6 (2026-09-07)
* (ssbingo) Cargador AC: la información emergente de la insignia de estado se muestra ahora como un popup independiente con tamaño de letra fijo y fondo opaco, por lo que es legible independientemente del tamaño del widget y ya no queda cubierta por el contenido del widget
* (ssbingo) Cargador AC: durante una carga activa, el botón Start está bloqueado y el botón Stop se resalta
* (ssbingo) El conjunto de widgets ahora informa la versión correcta en la consola del navegador

### 1.8.5 (2026-09-07)
* (ssbingo) Cargador AC: el control deslizante de corriente de carga ahora está limitado a la corriente nominal del cargador; nuevo ajuste del widget `sig_maxCurrent` para un límite superior manual (evita errores Modbus al ajustar más que la corriente nominal)
* (ssbingo) Cargador AC: el estado del sistema cubre ahora todos los estados IEC 61851-1 (0–7: inicialización, libre, conectado, cargando, error); al pasar el ratón sobre la insignia de estado se muestra una explicación detallada

### 1.8.4 (2026-09-04)
* (ssbingo) Requisito mínimo de admin reducido a >=7.8.23 (admin 8 ya no es necesario)
* (ssbingo) CI: ioBroker/testing-action-deploy fijado a la versión mayor v1; corregido el workflow de auto-merge de Dependabot
* (ssbingo) Dependencias actualizadas: @tsconfig/node22 22.0.6, @alcalzone/release-script-plugin-license 5.2.2

### 1.8.3 (2026-08-05)
* (ssbingo) Requisitos mínimos declarados: js-controller >=6.0.11, admin >=8.0.0, Node.js >=22
* (ssbingo) Dependencias actualizadas: actions/checkout 7.0.1, ioBroker/testing-action-deploy 1.5.2, @iobroker/testing 5.3.0

### 1.8.2 (2026-06-28)
* (ssbingo) Acciones CI actualizadas: actions/checkout a v7.0.0, ioBroker/testing-action-deploy a v1.5.0

### 1.8.1 (2026-06-08)
* (ssbingo) Corregido error de sintaxis JSON en io-package.json; captura de pantalla del widget añadida a la documentación

### 1.8.0 (2026-06-08)
* (ssbingo) Nuevo widget: "Nivel de carga del vehículo" — muestra una imagen EV configurable con barra SOC animada, nivel de carga en color (rojo/amarillo/verde) y badge de carga parpadeante opcional

### 1.7.9 (2026-05-27)
* (ssbingo) Eliminados .eslintrc.json y .prettierignore obsoletos

### 1.7.8 (2026-05-27)
* (ssbingo) ESLint añadido, CI actualizado a Node.js 24; el adaptador requiere node.js >= 22

### 1.7.7 (2026-04-20)
* (ssbingo) El texto ya no se distorsiona con el escalado no uniforme — las letras mantienen sus proporciones mientras los contenedores siguen ocupando el área del widget

### 1.7.6 (2026-04-20)
* (ssbingo) El escalado ahora es no uniforme: ancho y alto reaccionan de forma independiente a los cambios del contenedor, ambos ejes siguen siendo ajustables por separado

### 1.7.5 (2026-04-20)
* (ssbingo) El escalado de los widgets ahora también reacciona a los cambios de altura — el contenido se escala proporcionalmente en ambos ejes y se centra en el widget

### 1.7.4 (2026-04-20)
* (ssbingo) Los 9 widgets ahora escalan su contenido de forma adaptable al tamaño del widget (fuentes, espaciados, SVG, imágenes)

### 1.7.3 (2026-04-20)
* (ssbingo) Los 9 widgets ahora comparten un fondo unificado basado en el diseño del widget PV-Power

## Licencia
MIT License

Copyright (c) 2026 ssbingo <s.sternitzke@online.de>

Por la presente se concede permiso, de forma gratuita, a cualquier persona que obtenga
una copia de este software y de los archivos de documentación asociados (el «Software»),
para utilizar el Software sin restricciones, incluyendo sin limitación los derechos a usar,
copiar, modificar, fusionar, publicar, distribuir, sublicenciar y/o vender copias del Software,
y para permitir a las personas a quienes se les proporcione el Software que lo hagan,
sujeto a las siguientes condiciones:

El aviso de copyright anterior y este aviso de permiso se incluirán en todas las copias
o partes sustanciales del Software.

EL SOFTWARE SE PROPORCIONA «TAL CUAL», SIN GARANTÍA DE NINGÚN TIPO, EXPRESA O IMPLÍCITA,
INCLUYENDO PERO NO LIMITADO A LAS GARANTÍAS DE COMERCIABILIDAD, IDONEIDAD PARA UN PROPÓSITO
PARTICULAR Y NO INFRACCIÓN.

## Documentación

- 🇪🇸 [Español](../../doc/es/README.md) — este archivo
- 🇩🇪 [Deutsch](../../doc/de/README.md)
- 🇬🇧 [English](../../README.md)
- 🇷🇺 [Русский](../../doc/ru/README.md)
- 🇳🇱 [Nederlands](../../doc/nl/README.md)
- 🇫🇷 [Français](../../doc/fr/README.md)
- 🇮🇹 [Italiano](../../doc/it/README.md)
- 🇵🇱 [Polski](../../doc/pl/README.md)
- 🇵🇹 [Português](../../doc/pt/README.md)
