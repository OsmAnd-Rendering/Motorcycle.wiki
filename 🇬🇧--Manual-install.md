# Create profiles and their files yourself
the file "<b><a href="https://github.com/OsmAnd-Rendering/Motorcycle/blob/main/enduro.render.xml">enduro.render.xml</a></b>" should be put in "<b>rendering</b>" folder under "<b>osmand</b>"

To make your life easier configure <b>OSMand</b> as follows to put all its folders at the first level of your device storage:
- from the <b>main menu</b> (the 3 horizontal lines), scroll down to "<b>Settings</b>"
- in "<b>OsmAnd Settings</b>" click on "<b>Data storage Folder</b>"
- choose "<b>Multiuser storage 1</b>", validate the data movement request, restart <b>OsmAnd </b> as requested

OsmAnd and its folders is now at the first level of your "<b>Internal storage memory</b>" for Android<br>
(<b>Android/obb/net.osmand.xxxx</b>) and the "<b>rendering</b>" folder to put the styles is at the level below ;) .

<b>NOTE</b>: if you update the file to a previous version... <br>
<b>WARNING</b> you must delete the old one before copying the new one and worse if like me you have a <b>Samsung</b> with Android 12 you will have to go back to USB charging mode after deleting the old file before going back to USB file sharing mode...

create 3 profiles in OSMAND <span style="font-size: small;"><span style="font-weight: normal;"
- create the first one by cloning the standard "**Driving**" profile and name it "**big trailbike**"
- create the second one by cloning the standard "**Cycling**" profile and name it "**small trailbike**"
- create the third one by cloning the standard "**Walking**" profile and name it "**endurobike**"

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

<img src="https://1.bp.blogspot.com/-WsTN_IACzgw/YB1tEnebQZI/AAAAAAAAEdY/x0OgV2GC29k6a-CLtU9jx5Z7qtqIN_IfgCLcBGAsYHQ/w400-h305/routing.png" width="400" height="305" border="0">

assign each profile the dedicated routing<br>

<img src="https://user-images.githubusercontent.com/83398215/184103324-c93ab757-819a-408e-b827-b48374a4876a.png" width="400"><br>

<img src="https://user-images.githubusercontent.com/83398215/184104249-e4d7383d-4203-4b6d-93cc-0a72279137a9.png" width="400"><br>

configure for each of the 3 profiles created these options<br>
<br>
go to "<b>Configure profile"</b><br>
then "<b>Navigation settings</b>"<br>
"<b>Vehicle parameters</b>"<br>
"<b>Default speed</b>"<br>
and set the "Max. speed" to <b>90</b> (or less if needed)<br>
be aware that the lower you lower it, the faster the calculation but the more roads it takes.<br>
(do not prohibit highways or tolls, they are already disabled)<br>



more details here: [osmtopo](https://osmtopo.blogspot.com/2021/02/style-pour-osmand.html)