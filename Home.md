## Functionality comparison

Functionnalities/Solutions       | Plex w/ rclone_rd   | Jellyfin w/ rclone_rd + Kodi  |  File-System share + Kodi | Streamio      | JellyGrail + Kodi
------------------------- | ------------- | -------------- | ---------------------------- | --------------| -------------------
Play on request           | 🟠           | 🟠             | ❌                          | ✔️            | 🟠within few minutes  
Video variants grouping         | ✔️           | ❌             | ❌                          | ✔️            | ✔️
On-the-fly RAR extract.   | ❌           | ❌             | ❌                          | N/A            | ✔️
File-System share fallback | ❌Media library / DLNA access only           | ❌Media library / DLNA access only             | N/A                         | ❌            | ✔️
Subtitle management       | ✔️ | ✔️  | ✔️w/ kodi add-on or Bazarr  | 🟠            | ✔️with jellyfin add-on or kodi add-on
Mobile streaming transcoding        | ✔️           | ✔️Including DoVi profile 5*              | ❌                          | N/A            | ✔️Including DoVi profile 5* 
Remote&local storages merging  | ✔️           | ✔️   | ❌                          | N/A            | ✔️WebDAV share + Kodi Sync
Open Source                | ❌           | ✔️             | ✔️                          | ❌            | ✔️
Plays nearly every formats including BDMV & DVD ISOs  | ❌           | 🟠             | ✔️                       | ❌            | ✔️ WebDAV + Kodi Sync
Own curated library with unlimited storage | ✔️           | ✔️   | ❌                          | ❌            | ✔️
High-Quality audio passthrough to Soundbars etc. | 🟠           | ✔️**   | ✔️**                          | ❌            | ✔️**

🟠 = "more or less"
> \* See requirements here: https://jellyfin.org/docs/general/administration/hardware-acceleration/#hardware-accelerated-tone-mapping

> \** At least AC3+ (Atmos) and DTS with most Kodi platform versions and up to TrueHD DTS-MA with CoreELEC Kodi