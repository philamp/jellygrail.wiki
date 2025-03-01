## Configure mysql db in kodi (WIP DRAFT!!!)
_➢ Using https://github.com/abratchik/script.unlock.advancedsettings_
  * Go in video library section
  * set database as "kodi_video"
  * set user as kodi
  * set password as kodi
  * set database type as mysql
  * yes to save in to advancedsettings.xml
  * ...restart kodi

_➢ or in userdata/advancedsettings.xml:_

```
<advancedsettings>
  <videodatabase>
    <type>mysql</type>
    <host>172.22.2.2</host>
    <port>6503</port>
    <user>kodi</user>
    <pass>kodi</pass>
    <name>kodi_video</name>
  </videodatabase> 
</advancedsettings>
```


## Configure medias
* In kodi settings > Medias
![image](https://github.com/user-attachments/assets/eab07c05-13e9-43e9-a862-be87fd404661)
  * Go to `manage sources` / `Videos...` / `Add videos`
    * fetch webdav path : virtual/movies
    * Use local scrapper
    * `This directory contains` : Movies
    * Hit NO when asked for the first scan
  * Go to `manage sources` / `Videos...` / `Add videos`
    * fetch webdav path : virtual/shows
    * Use local scrapper
    * `This directory contains` : TV Shows
    * Hit NO when asked for the first scan
  * use the http://your-nas-ip:6502/kodi_scan call to force a first scan if needed
  * Disable the scan on startup:
![image](https://github.com/user-attachments/assets/bec83de3-3c33-4a6e-af63-81818d05b7b7)
