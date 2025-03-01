## Configure MariaDB connection
_➢ Using https://github.com/abratchik/script.unlock.advancedsettings_
  * Install the add-on via `Add-on`/`Install from zip file`
    * Open `File Manager`/`Add source`/`Browse`/`Add network location`
    * Choose WebDAV (HTTP)
    * Type your NAS ip
    * Type the specific Jellygrail port for webdav : 8085
    * Open folder `actual`/`kodi`/`software` 
    * Open `script.unlock.advancedsettings-1.0.3.zip`
  * Open the plugin via `Add-on`/`My Add-ons`/`Programs` (or `All`) and hit `Run`
    * Go in video library section
    * set database : 'kodi_video'
    * set user : 'kodi'
    * set password : 'kodi'
    * set database type : `mysql`
    * set host : your-nas-ip
    * set port : 6503
    * answer `yes` when asked to save in advancedsettings.xml
  * ...restart Kodi

_➢ or in userdata/advancedsettings.xml:_

```
<advancedsettings>
  <videodatabase>
    <type>mysql</type>
    <host>your-nas-ip</host>
    <port>6503</port>
    <user>kodi</user>
    <pass>kodi</pass>
    <name>kodi_video</name>
  </videodatabase> 
</advancedsettings>
```
...and then Restart Kodi

## Configure medias

> [!CAUTION]
Make sure you've restarted Kodi before going further.

* In `Settings`/`Medias`
  * Go to `manage sources`/`Videos...`/`Add videos`
    * Then go to `Browse`/`Add network location` (if not already done in above section)
      * Choose WebDAV (HTTP)
      * Type your NAS ip
      * Type the specific Jellygrail port for webdav : 8085
![image](https://github.com/user-attachments/assets/6620ee5d-b9c4-4fe9-9abe-767a00fbc057)

    * fetch webdav path : virtual/movies
    * Use local scrapper
    * `This directory contains` : Movies
    * **Hit NO when asked for the first scan**
![image](https://github.com/user-attachments/assets/eab07c05-13e9-43e9-a862-be87fd404661)
  * Go to `manage sources`/`Videos...`/`Add videos`
    * fetch webdav path : virtual/shows
    * Use local scrapper
    * `This directory contains` : TV Shows
    * **Hit NO when asked for the first scan**
  * use the http://your-nas-ip:6502/kodi_scan call to force a first scan if needed
  * Disable the scan on startup:
![image](https://github.com/user-attachments/assets/bec83de3-3c33-4a6e-af63-81818d05b7b7)

## Jellygrail communication

This is important so that Jellygrail can trigger scans and send metadata to Kodi.

![image](https://github.com/user-attachments/assets/a0742c80-a6e9-4bc6-b890-830ad7d2803a)

- Go to `Settings` / `Services`
- set password to be 'kodi'
- and the Enable these 3 settings:
  - `Allow remote control via HTTP`
  - `Allow remote control from applications on this system`
  - `Allow remote control from application on other systems`


> [!TIP]
You should make sure that your Kodi device has a fixed IP in your network.

> [!CAUTION]
You should make sure that your Kodi device IP is not exposed to the Internet (through any ports).
