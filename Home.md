### Max Cube 160
ESP32 Arduino controlled 160 x 160cm colour changing cube with Wi-Fi connected web and Mobile UI (powered by WLED: https://kno.wled.ge/).

![image](https://user-images.githubusercontent.com/111562616/195977136-edab0cb9-1dfb-4c4c-845e-1ae98bbdfc65.png)

## Stats For nerds
* 1280 LEDS
* 256 LED per side.
* Max Amps (6 X 4A @ 5V) 
* 100 Special effects
* 50 colour Palets
* 5 segments 
* Internal cooling fan

## System Diagram

![image](https://user-images.githubusercontent.com/111562616/195977055-f66a9337-ea2c-4da3-8998-df0b72445ad3.png)

# Hardware
## Overall design
Extreamly tight fitting design while at the same time creating two sealed voids with cooling fan to escavate hot air past power convertors.
![image](https://user-images.githubusercontent.com/111562616/195977752-7ea9ea1d-cc07-41da-a376-249152f36fc9.png)


## Side Panel Design
Lightweight yet ridgit to support the weight of the power converter and mounting holes to create sealbetween sides.
![image](https://user-images.githubusercontent.com/111562616/195977954-d5b78f23-b905-4681-ae26-b896577ecf2e.png)
![image](https://user-images.githubusercontent.com/111562616/195977969-79e6d3a2-6680-440f-be5e-81dd831c732f.png)

## Power Management
### Power Supply
Power is managed by 6 x DC5V 4A Switching Power Supply Transformers Adapter. 
https://www.aliexpress.com/item/32670505021.html

1x DC5V 4A Switching PSU: Cooling Fan + Powering Microcontroller (base of cube)
5x DC5V 4A Switching PSU: Drives 256 LED Panel'each.

Close quarters of LED PSU
![2022-10-09 18 13 26](https://user-images.githubusercontent.com/111562616/195978450-298452ef-7941-47ad-97c9-a763ad0e95b1.jpg)

Base of cube with Controller and fan PSU and panel mount AC connector.
![2022-10-07 23 52 54](https://user-images.githubusercontent.com/111562616/195978515-76ef95cd-9ac8-46b0-b0e2-79258f029498.jpg)

### Power Distribution
Distribution is performed by ESC Power Distribution Board for APM/CC3D/MWC multiwii/KK MultiCopter Quadcopter and high amp T-Plug connectors.
https://www.aliexpress.com/item/1005002345777756.html 

Power and cooling fan stack/core.
![2022-10-09 18 15 15](https://user-images.githubusercontent.com/111562616/195978668-fa4243c3-dba1-4509-93e4-8d0e156057a5.jpg)


