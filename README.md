# AstroWeather<!-- omit in toc -->

![GitHub release](https://img.shields.io/badge/Release-v0.85.0-blue)
[![hacs_badge](https://img.shields.io/badge/HACS-Default-orange.svg)](https://github.com/custom-components/hacs)
![hacs installs](https://img.shields.io/badge/dynamic/json?color=41BDF5&logo=home-assistant&label=Installs&cacheSeconds=15600&url=https://analytics.home-assistant.io/custom_integrations.json&query=$.astroweather.total)

This is a *Custom Integration* for [Home Assistant](https://www.home-assistant.io/) 2023.9+. It uses the forecast data from [Met.no](https://api.met.no/weatherapi/locationforecast/2.0/documentation) and [Open-Meteo](https://open-meteo.com/en/docs) to generate sensor data for an astronomical condiditions forecast in Home Assistant.

![alt text](images/lovelace.png "Live")

There is currently support for the following entity types within Home Assistant:

* Sensor
* Binary Sensor
* Weather

There is also a custom weather card available [here](https://github.com/mawinkler/astroweather-card) as seen in the screenshot above.

> ***Other Peojects by me***:
> 
> [AstroLive](https://github.com/mawinkler/astrolive) - Monitor your observatory from within Home Assistant.
>
> [UpTonight](https://github.com/mawinkler/uptonight) - Calculate the best astro photography targets (deep sky objects, planets, and comets) for the night at a given location.

## Table of Content<!-- omit in toc -->

- [How It Works](#how-it-works)
- [Usage](#usage)
  - [HACS installation](#hacs-installation)
  - [Manual Installation](#manual-installation)
  - [Configuration](#configuration)
  - [Refreshing manually](#refreshing-manually)
  - [Imaging window and dew risk](#imaging-window-and-dew-risk)
  - [Sunrise, sunset and twilight](#sunrise-sunset-and-twilight)
  - [Lovelace](#lovelace)
- [UpTonight (optional)](#uptonight-optional)

## How It Works

- The AstroWeather integration has a dependency to [pyastroweatherio](https://github.com/mawinkler/pyastroweatherio) which is in charge to retrieve the forecast data and do the required calculations.
- During setup of the integration you're asked for some location info via a config flow.
- AstroWeather will then create a couple of sensors, binary sensors and a weather component to integrate with Home Assistant.
- For Lovelace you can either build your own configuration or use the [AstroWeather Card](https://github.com/mawinkler/astroweather-card). The card does provide a config editor for customization.
- All data is updated within a configurable interval in between 1 minute to 4 hours. Instances are spread over the interval, so several of them do not fetch at the same moment. An interval of `0` disables automatic updates, see [Refreshing manually](#refreshing-manually).
- It is possible to use multiple instances of AstroWeather at the same time, even within different timezones.

## Usage

### HACS installation

This Integration is part of the default HACS store, so go to the HACS page and search for *AstroWeather* within the integrations.

### Manual Installation

To add AstroWeather to your installation, create this folder structure in your /config directory:

`custom_components/astroweather`.

Then drop the following files into that folder:

```yaml
__init__.py
binary_sensor.py
config_flow.py
const.py
entity.py
manifest.json
sensor.py
strings.json
weather.py
translation (Directory with all files)
```

### Configuration

To add AstroWeather to your installation, go to the Integration page inside the configuration panel and AstroWeather.

During installation you will have the option to:

- verify the longitude and latitude for the forecast
- set the elevation
- set the timezone
- set the interval for updating forecast data
- set the weightings for for the condition calculation
- set the minimum condition for the imaging window (default 60 %, see [Imaging window and dew risk](#imaging-window-and-dew-risk))
- (optional) set the path pointing to your `/conf/www`-directory. Required only for UpTonight (see below)
- (optional) enable one of the supported Open-Meteo services.

The interval for updating forecast data and the weightings can also be changed after you add the Integration, by using the *Options* link on the Integration widget.

### Refreshing manually

The `astroweather.refresh` service fetches fresh data right away. Target one or more AstroWeather entities or devices, or leave the target empty to refresh every instance (one after the other). Together with an interval of `0` (automatic updates off) this lets you schedule the updates yourself, for example to stagger many instances:

```yaml
automation:
  - alias: Refresh AstroWeather
    triggers:
      - trigger: time_pattern
        minutes: "/30"
    actions:
      - repeat:
          for_each:
            - weather.astroweather_home
            - weather.astroweather_cabin
          sequence:
            - action: astroweather.refresh
              target:
                entity_id: "{{ repeat.item }}"
            - delay: "00:00:20"
```

### Imaging window and dew risk

AstroWeather plans the coming night for you, so automations get a start time instead of you reading the chart.

**Imaging window**: the longest stretch of the coming astronomical night (from now on, if it is already dark) in which the condition stays at or above the *Minimum condition for the imaging window*. The window starts and ends at astronomical dusk and dawn at the latest. The condition already includes the Moon and dew penalties, so a bright Moon high in the sky shortens the window by itself.

| Entity | Meaning |
| --- | --- |
| `sensor.<name>_imaging_window_start` / `_end` | Start and end of the window, unknown if the night has none |
| `sensor.<name>_imaging_window_duration` | Length of the window in hours |
| `sensor.<name>_imaging_window_condition` | Average condition in the window in % |
| `binary_sensor.<name>_imaging_window_active` | On while the window is running |

**Dew risk**: dew forms when the temperature drops close to the dew point.

| Entity | Meaning |
| --- | --- |
| `sensor.<name>_dew_point_spread` | Temperature minus dew point in °C |
| `binary_sensor.<name>_dew_risk` | On while the spread is below 3 °C |
| `sensor.<name>_dew_risk_from` | When the spread first drops below 3 °C during the coming night, unknown if it does not |

> Telescope optics and camera windows radiate heat to the clear sky and become 1–3 °C colder than the air. Dew forms on them earlier than the spread suggests, so switch your dew heaters on with some margin.

Example: cool the camera one hour before the window starts.

```yaml
automation:
  - alias: Cool camera before the imaging window
    triggers:
      - trigger: time
        at:
          entity_id: sensor.astroweather_backyard_imaging_window_start
          offset: "-01:00:00"
    actions:
      - action: switch.turn_on
        target:
          entity_id: switch.camera_cooler
```

### Sunrise, sunset and twilight

| Entity | Meaning |
| --- | --- |
| `sensor.<name>_sun_next_sunset` / `_sun_next_sunrise` | Actual sunset and sunrise, when the upper limb of the Sun touches the horizon |
| `sensor.<name>_sun_next_setting` / `_sun_next_rising` | End and start of civil twilight (Sun 6° below the horizon) |
| `sensor.<name>_sun_next_setting_nautical` / `_sun_next_rising_nautical` | End and start of nautical twilight (12°) |
| `sensor.<name>_sun_next_setting_astronomical` / `_sun_next_rising_astronomical` | End and start of astronomical twilight (18°), the astronomical night lies in between |

> `sun_next_setting` and `sun_next_rising` are the civil twilight, not the sunset and sunrise. Near the equator they are about 25 minutes, in Central Europe 40 to 50 minutes away from the actual sunset and sunrise.

### Lovelace

There is a custom weather card available [here](https://github.com/mawinkler/astroweather-card), as seen in the screenshot above. It shows the coming night on one bar with the twilight, the Moon, the imaging window, the dew risk and the clouds, the deep sky forecast for tonight and tomorrow as colored cells, the Moon phase and an hourly chart. The card has a config editor, and `layout: classic` keeps the look of earlier versions.

The weather entity contains some of the sensor values as additional state attributes for use in the custom Lovelace card.

## UpTonight (optional)

[![astropy](https://img.shields.io/badge/powered%20by-AstroPy-orange.svg?style=flat)](http://www.astropy.org/)
[![skyfield](https://img.shields.io/badge/powered%20by-Skyfield-orange.svg?style=flat)](https://rhodesmill.org/skyfield/)

Ever wanted to know tonights best possible targets? Astroweather in combination with [UpTonight](https://github.com/mawinkler/uptonight) is here to help. UpTonight calculates the best astro photography targets for the night at a given location. The default built in deep sky object list is a merge of Gary Imm's [My Top 100 Astrophotography Targets](https://www.astrobin.com/uc8p37/) and the top 200 taken from his incredible [Deep Sky Compendium](http://www.garyimm.com/compendium). In addition, UpTonight calculates the observability of the solar system bodies. Finally, it can calculate the brightest visible comets based on the [Minor Planet Center](https://www.minorplanetcenter.net/data) database.

UpTonight uses AstroPy which cannot be used asynchronously, so it needs to be separated from Home Assisntant.

Please refer to the documentation of [UpTonight](https://github.com/mawinkler/uptonight) on how to get it running. Below is the setup I'm using:

I run Home Assistant as a Container. It's `config`-directory is mapped to `/home/markus/smarthome/homeassistant`. Ideally run UpTonight via docker-compose.yaml. Example:

```yaml
version: "3.2"
services:
  homeassistant:
    container_name: homeassistant
    image: homeassistant/home-assistant:2023.10
    depends_on:
      - influxdb
      - mqtt
    volumes:
      - /home/markus/smarthome/homeassistant:/config
      - /etc/localtime:/etc/localtime:ro
      - /etc/timezone:/etc/timezone:ro
    ports:
      - 8123:8123
    restart: always
    network_mode: host

  uptonight:
    image: mawinkler/uptonight:latest
    container_name: uptonight
    environment:
      - LONGITUDE=48d7m36.804s
      - LATITUDE=11d34m38.352s
      - ELEVATION=519
      - TIMEZONE=Europe/Berlin
      - PRESSURE=1.022
      - TEMPERATURE=18
      - RELATIVE_HUMIDITY=0.7
    volumes:
      - /home/markus/smarthome/homeassistant/www:/app/out
```

The UpTonight container is not continuously running. When started it does the calculation, drops the output to the file system, and the exits. This just takes a couple of seconds.

To update the targets on a daily basis I run UpTonight every lunch time via cron:

```cron
0 12 * * * /usr/local/bin/docker-compose -f /home/markus/docker-compose.yaml up uptonight
```

For Home Assistant two files are relevant:

- `uptonight-report.json` - The calculated deep sky objects.
- `uptonight-bodies-report.json` - The calculated solar system bodies (planets).
- `uptonight-comets-report.json` - The calculated comets.
- `uptonight-plot.png` - A plot of the astronomical night.

To embed the list of targets into my Lovelace I use the markdown card. In the below example Astrobin search links and links to the altitude vs. time diagrams are embedded.

```yaml
type: markdown
content: |-
  <h2>
    <ha-icon icon='mdi:creation-outline'></ha-icon>
    UpTonight DSO
  </h2>
  <hr>
  {%- if states('sensor.astroweather_backyard_uptonight')|is_number %}
    {%- for item in state_attr("sensor.astroweather_backyard_uptonight", "objects") %}
      {%- if loop.index <= 20 %}
        {%- if item.foto >= 0.95 %}
  <table><tr>
    {%- set astrobin = '%22' + item.id | regex_replace('\s', '%20') + '%22' %}
    {%- set alttime = item.id | regex_replace('\s', '-') | lower %}
    <a href="https://astrobin.com/search/?q={{ astrobin }}">{{ item.name }}</a><br>{{ item.type }} in {{ item.constellation }},
    <a href="https://astrobin.com/search/?q={{ astrobin }}&d=i&subject=&telescope=&camera=&integration_time_min=0&integration_time_max=16&telescope_focal_length_min=600&telescope_focal_length_max=850&color_or_mono=C&telescope_diameter_min=100&telescope_diameter_max=130&sort=-likes">Esprit</a>,
    <a href="http://192.168.1.129:8123/local/uptonight-alttime-{{ alttime }}.png" target="_blank" rel="noopener noreferrer">Graph</a>
        {%- endif %}
      {%- endif %}
    {%- endfor %}
  {%- else %}
    Waiting for AstroWeather
  {%- endif %}
  </tr></table>
```

The resulting list is sorted top down according to the fraction of time obeservable during astronomical darkness down to 95%. It shows only the top 20 targets including [AstroBin](https://www.astrobin.com/) search links.

If you're interested in our solar system bodies you can list them similarily:

```yaml
type: markdown
content: |-
  <h2>
    <ha-icon icon='mdi:creation-outline'></ha-icon>
    UpTonight Bodies
  </h2>
  <hr>
  {%- if states('sensor.astroweather_backyard_uptonight')|is_number %}
    {%- for item in state_attr("sensor.astroweather_backyard_uptonight", "bodies") %}
      <table><tr>
      {{ loop.index }}. {{ item.name }}, Alt: {{ item.max_altitude | round}}°, Az: {{ item.azimuth | round }}° at {{ item.max_altitude_time | as_local | as_timestamp | timestamp_custom('%H:%M') }}, Mag: {{ item.visual_magnitude | round(1) }},
      <a href="http://homeassistant.local/local/uptonight-alttime-{{ item.name | lower }}.png" target="_blank" rel="noopener noreferrer">Graph</a>
    {%- endfor %}
  {%- else %}
    Waiting for AstroWeather
  {%- endif %}
  </tr></table>
```

Are you looking for comets?:

```yaml
type: markdown
content: |-
  <h2>
    <ha-icon icon='mdi:creation-outline'></ha-icon>
    UpTonight Comets
  </h2>
  <hr>
  {%- if states('sensor.astroweather_backyard_uptonight')|is_number %}
    {%- for item in state_attr("sensor.astroweather_backyard_uptonight", "comets") %}
      <table><tr>
      {{ loop.index }}. {{ item.designation }}, Mag: {{ item.visual_magnitude | round(1) }}, Rise time: {{ item.rise_time | as_local | as_timestamp | timestamp_custom('%H:%M') }}, Distance: {{ item.distance_au_earth | round(2) }}au,
      <a href="http://homeassistant.local/local/uptonight-alttime-{{ item.designation | lower | replace('/', '-') }}.png" target="_blank" rel="noopener noreferrer">Graph</a>
    {%- endfor %}
  {%- else %}
    Waiting for AstroWeather
  {%- endif %}
  </tr></table>
```

For the plot, a picture-entity card showing a template image does the trick for me. I'm using [browser_mod](https://github.com/thomasloven/hass-browser_mod) from @thomasloven for the tap_action to get a zoomed view.

Template Image:

```yaml
template:
  - trigger:
    - platform: time_pattern
      # This will update every ten minutes
      minutes: /10
  - image:
    - name: UpTonight
      url: http://192.168.1.115:8123/local/uptonight-plot.png
```

Picture entity:

```yaml
type: picture-entity
entity: image.uptonight
camera_view: live
show_state: false
show_name: false
tap_action:
  action: fire-dom-event
  browser_mod:
    service: browser_mod.popup
    data:
      title: UpTonight
      size: wide
      content:
        type: picture-entity
        entity: image.uptonight
```

Result:

![alt text](images/lovelace-uptonight-01.png "Uptonight")
