# ![HA icon](assets/HA_100x100.png) HA_configuration

My home assistant configuration YAML files and some screenshots.

This repository contains a comprehensive Home Assistant setup for smart home automation, energy monitoring, and device control.

## Features

- Automations: Extensive YAML-based automations for heating, lighting, ventilation, leak detection, and more.
- Energy Dashboard: Custom Lovelace dashboards for real-time and historical energy data, including solar generation, battery status, and smart meter readings.
- Device Integrations:
  - SAX battery via Modbus TCP
  - Tibber electricity price integration
  - Solarman PV sensors
  - Generic thermostat for infrared heating
- Sensors & Templates: Advanced template sensors for energy, humidity, dew point, and cost calculations.
- Input Selects: Dynamic controls for battery charge/discharge limits.
- Notifications: Mobile and persistent notifications for events and alerts.

## Directory Structure

```yaml
config/
  automations.yaml      # All automations and triggers
  configuration.yaml    # Main configuration, integrations, sensors
  input_select.yaml     # Input selects for battery control
  modbus.yaml           # Modbus integration for SAX battery
  sensors.yaml          # Integration sensors for energy tracking
  templates.yaml        # Template sensors for advanced calculations
dashboard/
  EnergyCustom.yml      # Custom Lovelace dashboard for energy
  Experiment.yml        # Experimental dashboard views
assets/
  *.png                 # Dashboard and device icons
```

## Dashboards

EnergyCustom

- Real-time graphs for solar, battery, smart meter, and grid power
- Historical data visualization (36 hours)
- Solarman sensor overview
- Energy balance and cumulative battery stats

Experiment

- Room-based views (Home, Technikraum, Gästezimmer, etc.)
- Live energy flows and balances
- Device and pump controls
- Subviews for garden, garage, hobby room, and more

## Integrations (HA)

- Modbus: SAX battery control and monitoring (experimental branch:  [support-sun-spec](https://github.com/Bertk/sax_battery_ha/tree/support-sun-spec))
- Generic Thermostat: Infrared heating automation
- Binary Sensors: Night mode, leak detection

## My actual startup screen

This dashboard provides an overview of various views for configurations and devices within my home. It includes real-time data visualizations, control panels for different devices, and status indicator for room climate conditions.

![My dash board](assets/dashboard.png)

### Rooms (Climate)

- Living Room: Temperature, Humidity, HVAC status
- Bedrooms: Temperature, Humidity, HVAC status, Lights
- Kitchen: Temperature, Humidity, HVAC status
- Bathrooms: Temperature, Humidity, HVAC status
- Office: Temperature, Humidity, HVAC status
- Stairs: Lights, Motion detector
- Hobbyroom: Temperature, Humidity, HVAC status, Radon detector
- "Werkstatt": Temperature, Humidity
- Technic room: Temperature, Humidity, Home battery, Heating pump
- Garage: Wallbox, PV

### Device States

- Lights: On/Off status, Brightness levels
- Security Cameras: Live feed, Recording status
- Smart Plugs: On/Off status, Power consumption

### Weather Forecast

- Current Weather: Temperature, Humidity, Wind speed
- 3-Day Forecast: Daily high/low temperatures, Precipitation chances

### Actual Power Costs

- Daily Usage: kWh consumed, Cost in currency
- Monthly Summary: Total kWh, Total cost

## Devices and HA integrations

### Custom integration installed using Marketplace

|integration|comment|
|---|:---:|
|[Cowboy](https://github.com/elsbrock/cowboy-ha)|e-bike|
|[Deutscher Wetterdienst](https://github.com/FL550/dwd_weather)||
|[DWD Pollenflug](https://github.com/mampfes/hacs_dwd_pollenflug)||
|[Easee EV charger](https://github.com/nordicopen/easee_hass)||
|[Meross LAN](https://github.com/krahabb/meross_lan)||
|[rd200v2](https://github.com/jdeath/rd200v2)||
|[SAX Power Home battery management](https://github.com/matfroh/sax_battery_ha)||
|[Solarman](https://github.com/StephanJoubert/home_assistant_solarman)||
|[Tibber Prices & Planning](https://github.com/jpawlowski/hass.tibber_prices)||
|[Weishaupt WBB](https://github.com/OStrama/weishaupt_modbus)||

|cards name|comment|
|---|:---:|
|[Weather Chart Card](https://github.com/mlamberts78/weather-chart-card)||
|[mini-graph-card](https://github.com/kalkih/mini-graph-card)||
|[card-mod 3](https://github.com/thomasloven/lovelace-card-mod)||
|[auto-entities](https://github.com/thomasloven/lovelace-auto-entities)||
|[Power Flow Card Plus](https://github.com/flixlix/power-flow-card-plus)||
|[Horizon Card](https://github.com/rejuvenate/lovelace-horizon-card)||
|[DWD Pollenprognos Card](https://github.com/bhuebschen/dwd-pollenprognos-card)||

### HA integrations

|integration name| comment|
|---|:---:|
|[Apple TV](https://www.home-assistant.io/integrations/apple_tv)||
|[Bluetooth](https://www.home-assistant.io/integrations/bluetooth)||
|[Deutscher Wetterdienst (DWD) Weather Warnings](https://www.home-assistant.io/integrations/dwd_weather_warnings)||
|[Easee Wallbox](https://github.com/nordicopen/easee_hass)||
|[Home Assistant iOS](https://www.home-assistant.io/integrations/ios)||
|[Home Connect](https://www.home-assistant.io/integrations/home_connect)||
|[HomeKit Device](https://www.home-assistant.io/integrations/homekit_controller/)| replaced Tado|
|[Mobile-App](https://www.home-assistant.io/integrations/mobile_app)||
|[MusicCast](https://www.home-assistant.io/integrations/yamaha_musiccast)||
|[Oral-B](https://www.home-assistant.io/integrations/oralb)||
|[Reolink](https://www.home-assistant.io/integrations/reolink)||
|[Roborock](https://www.home-assistant.io/integrations/roborock/)||
|[Sonne](https://www.home-assistant.io/integrations/sun)||
|[~~Tado~~](https://www.home-assistant.io/integrations/tado)|free users limits 100 requests/day|
|[Tibber](https://www.home-assistant.io/integrations/tibber)||
|[Zigbee Home Automation](https://www.home-assistant.io/integrations/zha)||

> [!NOTE]  
> I used information from several sources e.g.
>
> - [Einbindung Speicher über Modbus TCP](https://community.simon42.com/t/einbindung-speicher-ueber-modbus-tcp/13450)
> - [Weishaupt Heatpump integration via modbus](https://community.home-assistant.io/t/weishaupt-heatpump-integration-via-modbus/436823)
>
> I used  for my Home Assistant first steps (German language)
>
> - [Home Assistant Template Sensoren & Hilfsentitäten (Helfer) 101](https://www.simon42.com/home-assistant-template-sensoren-hilfsentitaten/)
> - [Home Assistant Dashboard mit Abschnitten (neue Methode 2024)!](https://www.simon42.com/home-assistant-dashboards/)
> - [Home Assistant Automation Tutorial – Komplett & verständlich erklärt](https://www.simon42.com/home-assistant-automation-tutorial/)

> [!TIP]
> Description for HA (custom) integration development
>
> - [Set up development environment](https://developers.home-assistant.io/docs/development_environment/)
> - [Mount custom_components to devcontainer](https://samrambles.com/guides/writing-home-assistant-integrations/index.html#development-environment-setup)
> - [integration blueprint](https://github.com/ludeeus/integration_blueprint)
