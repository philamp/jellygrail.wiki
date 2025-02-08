## Configure mysql db in kodi (WIP DRAFT!!!)
* Using https://github.com/abratchik/script.unlock.advancedsettings
  * Go in video library section
  * set database as "kodi_video"
  * set user as kodi
  * set password as kodi
  * set database type as mysql
  * yes to save in to advancedsettings.xml
  * ...restart kodi

or in userdata/advancedsettings.xml:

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
  * Add movies -> fetch webdav path : virtual/movies
    * Use local scrapper
    * Hit NO when asked for the first scan
  * Add shows-> fetch webdav path : virtual/shows
    * Use local scrapper
    * Hit NO when asked for the first scan
  * use the http://your-nas-ip:6502/kodi_scan call



![image](https://github.com/user-attachments/assets/eab07c05-13e9-43e9-a862-be87fd404661)

When asked, 