# Firmware
## Mongoose OS
The OpenAir device firmware is based on Mongoose OS [Mongoose]. The firmware source code is available [OpenAir Firmware] under the Apache 2 Open Source License.
## Initial Provisioning
The OpenAir board boots automatically as soon as it is powered. Power is delivered to the board via the onboard micro USB connector. In case no WIFI Access Point (AP) to connect to is configured, the device itself will deploy an Access Point. The SSID of the AP will be OpenAir_XXXXXXXXXXXX (Xs will be replaced by the devices MAC address). Connecting an external device to this AP will allow you to connect to web interface of the OpenAir board via HTTP using the url:

    http://192.168.4.1/config.html 

The web interface is a rudimentary interface that allows for configuration of the device as well as access to the last values read by the sensors. The OpenAir specific configuration values are described in the Configuration section below.

# TODO add image

The configuration page of the web interface allows configuration of all the system’s properties. The “cancel” button resets the current state of the interface (i.e. it does not revert to factory settings!). Most configurations require a reset to take effect (of the OpenAir entries, only the fan_speed setting is honored immediately.) Check the ‘reboot’ box in case the device should automatically reboot after saving the configuration.

By default only the configuration sections wifi, openair and quadsense are displayed in order to reduce clutter. The search string “advanced” may be appended to the interface URL to allow access to allow configuration entries:

    http://192.168.4.1/config.html?advanced

## WiFi Configuration

Once the SSID and password of an external access point have been configured, the device is capable of general IP based access. The IP address assigned to the device should be resolvable via using the device.id , i.e. `esp32_XXXXXX` (with X being the final digits of the mac address) configuration value as the hostname. This is highly dependant on the configuration of the access point the device is connected to. At the moment the device remains in dual AP and station mode. While this is practical for local testing, it is not suitable for production use. All endpoints described in this document refer to `http://192.168.4.1/xyz.html` but would be available in the local network using the assigned IP address.

Up to three different SSIDs may be configured for the device in station mode.

## Configuration
### OpenAir Specific Configuration
| Configuration Name | Type | Default | Comment | 
|-|-|-|-|
| eeprom_en | bool | false | Indicate whether EEPROM is available on board | 
| fan_speed | number | 255 | Speed of fan 0=off 255=full | 
| mics_4514_en | bool | false | Indicate whether a MICS sensor is available on the board | 
| mics4514_interval | number | 1000 | Number of milliseconds between subsequent mics measurements | 
| quadsense_en | bool | true | Indicate availability of quadsense expansion board. | 
| quadsense_interval | number | 1000 | Number of milliseconds between subsequent gas sensor measurements | 
| quadsense_idx | number | 2 | The expansion port the quadsense module is installed on | 
| quadsense_bme0_en | bool | true | Enable first bme temp/humidity/pressure sensor on quadsense | 
| quadsense_bme1_interval | number | 1000 | Number of milliseconds between subsequent BME measurements | 
| quadsense_bme1_en | bool | true | Enable second bme temp/humidity/pressure sensor on quadsense | 
| quadsense_bme1_interval | number | 1000 | Number of milliseconds between subsequent BME measurements | 
| rfm95_en | bool | false | Indicate whether RFM95w is available on board. | 
| sds011_en | bool | true | Indicate whether SDS011 particulate sensor is installed. | 
| sds011_interval | number | 1000 | Number of milliseconds between subsequent SDS measurements | 
| si_7006_en | bool | false | Indicate whether a the Silicon Labs humidity & temperature sensor is installed | 
| si7006_interval | number | 1000 | Number of milliseconds between subsequent SI7006 measurements | 
| tick_interval | number | 150 | Tick interval in ms, internal config | 
| firehose_en | bool | true | Whether to dump all sensor readings to the network. See Host Software below | 
| firehose_addr | string | 192.168.4.2:7531 | The IP address of the host to send sensor readings to. The default is the first address assigned to connected host if operating in AP mode. This may be updated to correspond to a local ip or dns name if connecting as STA |

### General Configuration
The following table contains an extract of available configuration entries for the Mongoose operating system that are particularly relevant. Please refer to [Mongoose] for a full description of all configuration entries.

| Configuration Name | Type | Default | Comment | 
|-|-|-|-|
| debug.level | number | 2 | The log level describing the granularity of console logs:<br>  LL_NONE = -1,<br>LL_ERROR = 0,<br> LL_WARN = 1,<br>  LL_INFO = 2,<br>  LL_DEBUG = 3,  <br>LL_VERBOSE_DEBUG = 4 | 
| wifi.ap.pass | string | openair123 | The password of the access point opened by the OpenAir board. | 
| wifi.ap.keep_enablled | bool | true | Whether to keep AP enabled when station is on | 
| wifi.staX | | | Up to 3 external APs can be configured to be used in station mode. The configuration of each is identical. Configuration is in order of priority: STA then STA1 then STA2. <br>  Apart from the SSID and password, general IP information can be configured. | 
| wifi.staX.enable | bool | false | Whether to use this configuration. | 
| wifi.staX.ssid | string | empty | SSID of AP to attempt to connect to. | 
| wifi.staX.pass | string | empty | Password of AP. | 

## Interface
The OpenAir device currently support three main functional interface: retrieval of sensor data, configuration of settings and finally firmware updates. Each functional group has an http endpoint assigned to it, as well as automated mechanisms:

| Function | URL | Comment | 
|-|-|-|
| sensor data | http://192.169.4.1/index.html | Retrieval of the last read sensor values | 
| configuration | http://192.169.4.1/config.html | Configuration page, described above. | 
| firmware update | http://192.169.4.1/fw.html | Firmware upload. | 

Mongoose OS provides a tool called mos that is available for Windows, macOS and Linux which may be used to access the device directly. The mos tool is beyond the scope of this documentation. Instructions to install the tool may be found at [mos tool]. 

### Sensor Data
Sensor data may be retrieved via the web interface (/index.html):

# TODO insert graphic

Furthermore a REST endpoint exists to retrieve data in machine readable form. This endpoint can be called via the URL: 
    http://192.168.4.1/rpc/openair.current

Calls to this URL contain JSON, as follows:

    $ curl http://192.168.4.1/rpc/openair.current
    {
       "device_id" : "esp32_0AAEAC",
       "ts" : 2537,
       "entries" : [
          {
             "ts" : 0,
             "tag" : 0,
             "value" : 0
          },
          {
             "value" : 6938,
             "ts" : 2536,
             "tag" : 1
          },
    (...)
        {
             "value" : 0,
             "ts" : 0,
             "tag" : 16
          }
       ]
    }
 
Values reflect the last performed measurement. The ts value is the number of seconds since the device was booted. The tags value are described in the following table (NOTE THIS IS A TEMPORARY ASSIGNMENT, data formats are likely to change in future revisions):

| Tag Value | Tag Name | Description  | 
|-|-|-| 
| 0 | oa_time | Reserved for time (retrieved from server) | 
| 1 | oa_alpha_1 | Alphasense 1.1 (depends on configuration of sensors on the Quadsense board) | 
| 2 | oa_alpha_2 | Alphasense 1.2 | 
| 3 | oa_alpha_3 | Alphasense 2.1 | 
| 4 | oa_alpha_4 | Alphasense 2.2 | 
| 5 | oa_alpha_5 | Alphasense 3.1 | 
| 6 | oa_alpha_6 | Alphasense 3.2 | 
| 7 | oa_alpha_7 | Alphasense 4.1 | 
| 8 | oa_alpha_8 | Alphasense 4.2 | 
| 9 | oa_bme0_pressure_raw |  | 
| 10 | oa_bme0_pressure | Derived PA value | 
| 11 | oa_bme0_temp_raw |  | 
| 12 | oa_bme0_temp | Derived millikelvin value | 
| 13 | oa_bme0_humidity_raw |  | 
| 14 | oa_bme0_humidity | Per mille rh | 
| 15 | oa_bme1_pressure_raw |  | 
| 16 | oa_bme1_pressure | Derived PA value | 
| 17 | oa_bme1_temp_raw |  | 
| 18 | oa_bme1_temp | Derived millikelvin value | 
| 19 | oa_bme1_humidity_raw |  | 
| 20 | oa_bme1_humidity | Per mille rh | 
| 21 | oa_sds_pm25 | PM2.5 in ng/m3 | 
| 22 | oa_sds_pm10 | PM10 in ng/m3 | 
| 23 | oa_si7006_temp_raw | Temperature measurement of on board si7006 sensor | 
| 24 | oa_si7006_temp |  | 
| 25 | oa_si7006_rh_raw | humidity measurement of on board si7006 sensor | 
| 26 | oa_si7006_rh |  | 
| 27 | oa_mics4514_vred | Mics 4514 raw vred measurement | 
| 28 | oa_mics4514_vox | Mics 4514 raw vox measurement | 

Tag values are extracted from their definition in `src/broker.h` of the firmware source code [OpenAir firmware].

Finally, an option exists to dump all sensor values onto a tcp stream. See Host Software section, below.


### Configuration
Configuration via web interface is described in the Provisioning section above. Configuration is maintained via the [Mongoose] configuration system and may be modified by http calls or using the mos tool. (mos get-config and mos set-config)

### Firmware Updates
Firmware updates can be applied to the device via http using the url:
    http://192.168.4.1/fw.html

# TODO insert picture

New firmware images will be supplied in the form of a zip archive, select the archive using the file chooser and upload it. In case of a successful update, the page displays a notice (after roughly 1 minute). In case the upload was not success, the device “hangs”, currently the upload mechanism seems to be less reliable than is desirable. In case the upload does not complete reboot the device, the update mechanism ensures that the current firmware remains available until the next version has been successfully installed.

Alternatively, the new firmware may be uploaded manually:

    $ curl -i -F filedata=@./build/fw.zip  http://192.168.4.1/update
    HTTP/1.1 200 OK
    Server: Mongoose/6.10
    Content-Type: text/plain
    Connection: close
 
    Update applied, finalizing

or using the mos tool: `mos flash fw.zip`






