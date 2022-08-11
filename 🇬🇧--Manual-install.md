# Create profiles and their files yourself
the file "<b><a href="https://github.com/OsmAnd-Rendering/Motorcycle/blob/main/enduro.render.xml">enduro.render.xml</a></b>" should be put in "<b>rendering</b>" folder under "<b>osmand</b>"

To make your life easier configure <b>OSMand</b> as follows to put all its folders at the first level of your device storage:
- from the <b>main menu</b> (the 3 horizontal lines), scroll down to "<b>Settings</b>"
- in "<b>OsmAnd Settings</b>" click on "<b>Storage Folder</b>"
- choose "<b>Multi-user storage 1</b>", validate the data movement request, restart <b>OsmAnd </b> as requested

OsmAnd and its folders is now at the first level of your "<b>Internal storage memory</b>" for Android<br>
(<b>Android/obb/net.osmand.xxxx</b>) and the "<b>rendering</b>" folder to put the styles is at the level below ;) .

<b>NOTE</b>: if you update the file to a previous version... <b>WARNING</b> you must delete the old one before copying the new one and worse if like me you have a <b>Samsung</b> with Android 12 you will have to go back to USB charging mode after deleting the old file before going back to USB file sharing mode...

create 3 profiles in OSMAND <span style="font-size: small;"><span style="font-weight: normal;"> (useless if you took the backups proposed above)
- create the first one by cloning the standard "**in car**" profile and name it "**big trail**"
- create the second one by cloning the standard "**bike**" profile and name it "**small trail**"
- create the third one by cloning the standard "**on foot**" profile and name it "**enduro**"

copy the <b>3 routing files</b> to the "<b>routing</b>" folder under "<b>osmand</b>" on your phone<br>
(same remarks as above when replacing older versions that already exist...)<br>

the link to download the routing
<a href="https://github.com/OsmAnd-Rendering/Motorcycle/blob/main/big_trail.xml" >big_trail</a>
<br>
the link to download the routing
<a href="https://github.com/OsmAnd-Rendering/Motorcycle/blob/main/petit_trail.xml" >petit_trail</a>
<br>
the link to download the routing
<a href="https://github.com/OsmAnd-Rendering/Motorcycle/blob/main/enduro.xml" >enduro</a>
<br>

<img src="https://1.bp.blogspot.com/-WsTN_IACzgw/YB1tEnebQZI/AAAAAAAAEdY/x0OgV2GC29k6a-CLtU9jx5Z7qtqIN_IfgCLcBGAsYHQ/w400-h305/routing.png" width="400" height="305" border="0 ">

assign each profile the dedicated routing<br>

<img src="https://1.bp.blogspot.com/-nwjhq6CkpUw/YB1tiHnPKEI/AAAAAAAAEdg/OYQxEb79QBcmiNdAKwGCRV3b4vwY3AoSQCLcBGAsYHQ/w400-h248/navigation1.png" width="400" height="248" border="0"> <br>

<img src="https://1.bp.blogspot.com/-QWUbLI80Bi4/YB1tiwf1JII/AAAAAAAAEdk/w0QucdLKOasAtrR-LZDsx9dN75bizyqiQCLcBGAsYHQ/s16000/navigation2.png" border="0"><br>
 
configure for each of the 3 profiles created these options<br>
<br>
go to "<b>configure profile"</b><br>
then "<b>guidance settings</b>"<br>
"<b>vehicle characteristics</b>"<br>
"<b>default speed</b>"<br>
and set the max speed to <b>90</b> (or less if needed)<br>be aware that the lower you lower it, the faster the calculation but the more roads it takes.<br>(do not prohibit highways or tolls, they are already disabled)<br>



more details here: [osmtopo](https://osmtopo.blogspot.com/2021/02/style-pour-osmand.html)