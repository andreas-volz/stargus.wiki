Intention is to link available information for file format details.

## Dat Files Architecture
[Edit in Draw.io](https://app.diagrams.net/?mode=github#Handreas-volz%2Fstargus%2Fmaster%2Fdoc%2Fsc_dat_architecture)
![](https://github.com/andreas-volz/stargus/blob/master/doc/sc_dat_architecture.drawio.png)

## Main Database Format
* CASC -> Content Addressable Storage Container ([Link](http://www.zezula.net/en/casc/main.html))
* MPQ -> MoPaQ ([Link](http://www.zezula.net/en/mpq/main.html))

## Extracted Sub-File Format
[Overview](http://www.staredit.net/wiki/index.php?title=Modding_Files_Overview)
* .chk -> ([Link](https://www.starcraftai.com/wiki/CHK_Format) / [Link](http://www.staredit.net/wiki/index.php/Scenario.chk))
* .scm -> StarCraft Map (a MPQ encoded .chk file that contains the maps)
* .scx -> StarCraft maps, but modified from original game. There're some with brood Wars.
* .grp -> Sprite Image Format ([Link](http://www.staredit.net/wiki/index.php?title=GRP_Image_Format))
* .grp -> https://sourceforge.net/p/stratlas/wiki/GRP/
* .fnt -> Font files [Link](http://www.stormcoast-fortress.net/cntt/formats/font/) / [Link](https://bitbucket.org/ilwar2/fontblizzard/src/master/fontBlizzard/)
* Tilesets (CV5, VF4, VR4, VX4, WPE) -> [Link](http://www.staredit.net/wiki/index.php?title=Modding_Files_Overview#Tileset_Files)
* http://www.stormcoast-fortress.net/ -> File Specs chapter
* https://sourceforge.net/p/stratlas/wiki/browse_pages/
* [Starcraft Editing Bible](http://web.archive.org/web/20060619041013/http://campaigncreations.org/starcraft/bible/)
* [Starcraft Editing Bible - Forum](https://www.campaigncreations.org/forum/viewtopic.php?t=1184)
* https://github.com/toshok/scsharp/wiki/FileSpecs

## Maybe helpfull tools
* http://kaitai.io/
* [Mapeditor](https://www.mapeditor.org/) could be used while development for tileset definition
* [IceCC](https://sfsrealm.hopto.org/downloads/IceCC.html)
* https://www.dbml.org/home/
* https://dbdiagram.io/home
* https://dbdocs.io/