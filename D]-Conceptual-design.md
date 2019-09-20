# PROBLEM DEFINITION:
# Design an automated snacks masala mixing machine which is easy to use and portable machine.It performs the task of mixing masala in prepared snacks.The machine should be compatible having dimensions such as 2*2(ft) having work load of 3 hours efficiently.it should cost at Rs.3000 maximum and get prepared in 3 months maximum.The machine should function with tasks as collection of snacks,adding variety of masalas and finally dispensing it.The additional features includes a message after a snack is ready,to the customer.


# List of inputs and outputs

|INPUTS|OUTPUTS|
|--|--|
|Battery supply(Energy)|Sound of machine|
|Masalas,Snacks(Material)|Snacks with masala mixed|
|Choose the type of masala(Data)|Final message of product preparation|



# Black box model
![Black box](https://github.com/f-division-2019-2020-odd/Repo-04/blob/master/black%20box.jpeg)

## FUNCTIONS:
* Selection of masala type. 
* Collection,Mixing,Storing.
* Dispensing the snacks.
* Message after product is ready.

INTERACTION BETWEEN SYSTEM AND USER

>SWITCHING ON THE SYSTEM

|USER ACTION|SYSTEM ACTION|
|-----------|-------------|
|Connect the plug to the socket	||
|Switch on the system|	Machine starts|
||Gives signal to add the mixing components|

>MIXING

|USER ACTION|SYSTEM ACTION|
|-----------|-------------|
|User adds the unmixed snack|Sensing the maximum weight|
|User sets the ratio of spices|	Analysis the input|
||Mixes the spices as the command given|
||Separates the unmixed spices|

>OUT-TAKE PROCESS

|USER ACTION|SYSTEM ACTION|
|-----------|-------------|
||Gives signal after mixing|
||Mixed snacks comes out|
|Collects the snack||	
|Shuts down the machine	|Machine gets off|
|Cleans the machine||


## Function Tree:

![](https://github.com/f-division-2019-2020-odd/Repo-04/blob/master/123.png?raw=true)

## GLASS BOX
![](https://github.com/f-division-2019-2020-odd/Repo-04/blob/master/2%20-%20Paint%2015-09-2019%2002_11_16%20(2).png?raw=true)

# MORPHOLOGICAL CHART:
|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|--|--|--|--|--|
|Mixing|![Curved blade turbine](http://febchem.in/images/resource/Curved-Blade-Turbine.jpg) CURVE BLADE|![](http://www.pharmatech.co.uk/images/products/asymmetric_coneblender.jpg) CONE BLENDER|![Mixing pan](https://5.imimg.com/data5/OV/OE/MY-4477428/potato-chips-masala-mixing-seasoning-machine-500x500.jpg) ROLLER|![Ribbon blender](https://i.ytimg.com/vi/tpt5VerLSsg/hqdefault.jpg)RIBBON BLENDER|
|storage of snacks|![Glass jar](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRPFq6OnTtjY6o8oO-qLcHVaC_1txjiQb8SveGZoN-4zw4ZWEST)|![Wide container](https://www.dhresource.com/0x0s/f2-albu-g6-M01-7E-15-rBVaR1vcWIuAOpFAAAJmXpSh7i8707.jpg/popcorn-container-silicone-bucket-creative.jpg)|![Tall container](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS0lfWaqVYxPFrrlDas5hOK6Sc8AuWfEch4fLgISwVCqOzzXfsh)|![](https://target.scene7.com/is/image/Target/GUEST_c90f60d1-9ce8-4d72-83c9-66aac3360885?wid=488&hei=488&fmt=pjpeg)|
|dispensing of spices|![Masala containrs](https://images-na.ssl-images-amazon.com/images/I/712kc-N78uL._SL1500_.jpg) MANUALLY|![Mini containers](https://i5.walmartimages.com/asr/136cda41-9c70-41d0-b98e-f3c8f250c343_1.02bd657d09ef4da11c8f08bd402e3f88.jpeg?odnHeight=450&odnWidth=450&odnBg=FFFFFF) DROP BY DROP METHOD|![](https://www.seriouseats.com/images/20100121-gadgets.jpg)AUTOMATIC DISPENCOR |![]![](https://www.camlab.co.uk/images/thumbs/0009551.jpeg)SPRAYER|![Multi-masala storing containers](https://ealpha.com/30645-thickbox_default/9-jar-red-spice-container.jpeg) SPRAYER|![container](https://cdn.ezmall.com/0/images/product/136129/easy_flow_10pc_kitchen_storage_masala_rack_01_zoom.jpg)|![dispenser](https://i.ebayimg.com/images/g/WbQAAOSwKqNcrIPG/s-l300.jpg)
|Display message|![Sound message](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTnJKTQA34wwCEdeqsLrl7tZuUS4lKEDuoKBjkCwHICh63Zyf1F)|![Led blink](https://www.solidrop.net/photo-1/new-led-three-color-signal-indicator-lamp-24v-3-color-in-1-layer-smart-warning-light-for-cnc-machine-alarm-fold-rod-optional.jpg)|![](https://previews.123rf.com/images/tor00722/tor007221404/tor00722140400048/27628486-the-paper-cut-of-alarm-bell-with-signal-is-alert-symbol-icon-on-red-circle-button-for-safety-in-emer.jpg) | ![]![](https://5.imimg.com/data5/VM/VM/MY-1819667/led-scrolling-display-500x500.jpg)| |![isd1820](https://rarecomponents.com/store/image/cache/data/0-2054-500x500.jpg)|led01.jpg&imgrefurl=https%3A%2F%2Fwww.superbrightleds.com%2Fmoreinfo%2Fthrough-hole%2Frgb-fast-color-changing|![LED BLINK](https://d114hh0cykhyb0.cloudfront.net/images/uploads/rgb-fast-color-changing-led01.jpg)|
|Selecting options|![Touch screen](https://electronicsforu.com/wp-contents/uploads/2017/01/main-photo72.jpg)|buttons![](https://i.pinimg.com/originals/32/b6/03/32b6034f035cef2a509f21924d7b64a8.jpg)|![IR remote](https://cdn.sparkfun.com//assets/parts/1/3/1/4/0/14865-Infrared_Remote_Control-01.jpg)|![Switch](https://images-na.ssl-images-amazon.com/images/I/51qmZ%2BNAxOL._SX425_.jpg)|

### CONCEPTUAL DESIGNS:



DESIGN 1:



![](https://github.com/f-division-2019-2020-odd/Repo-04/blob/master/WhatsApp%20Image%202019-09-20%20at%2010.28.59%20AM.jpeg?raw=true)


* Vas container.
* Switch.
* Blinking of light.

DESIGN2:

![DESIGN2](https://github.com/f-division-2019-2020-odd/Repo-04/blob/master/IMG_20190914_175523.jpg)

* curved turbine.
* glass jar.
* touch screen.
* sound/audio message.

Design3:
![d3](https://raw.githubusercontent.com/f-division-2019-2020-odd/Repo-04/master/IMG_3198.jpg)
* Remote control.
* Led's.
* Masala containers.
* Coating pan

DESIGN 4

![](https://github.com/f-division-2019-2020-odd/Repo-04/blob/master/WhatsApp%20Image%202019-09-15%20at%2007.38.23.jpeg?raw=true)

* Cone blender.
* storage in a bowl
* dispensing through sprayer
* Buttons