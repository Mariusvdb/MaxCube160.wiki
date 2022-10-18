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

WARNING: This project includes making connections to AC220 voltage. 

# Hardware
## Parts List
1. Beetle ESP32 Microcontroller - https://www.dfrobot.com/product-1798.html 
2. HATCHBOX 1.75mm Black PLA 3D Printer Filament, 1 KG Spool - https://www.amazon.com/HATCHBOX-3D-Filament-Dimensional-Accuracy/dp/B00J0ECR5I 
3. DC5V 4A Switch LED Power Supply Transformers Adapter - https://www.aliexpress.com/item/32670505021.html
4. DC 8020 Fan 5V 80x80x20MM Compressor fan 4800RPM 0.2A -  https://www.aliexpress.com/item/4001287277056.html 
5. ESC Power Distribution Board for APM/CC3D/MWC MultiCopter Quadcopter - https://www.aliexpress.com/item/1005002345777756.html 
6. RGB LED Digital Flexible Individually Addressable Panel WS2812 16x16 - https://www.aliexpress.com/item/1005003901833984.html 
7. 10 Pairs JST SM 3 Pin Connectors for WS2812B LED Strip Female Male 15cm 20awg Wire - https://www.aliexpress.com/item/1005001842910717.html

8. and a selection of M4 5-20mm Cross Recessed Pan Round Head 304 Screws Stainless Steel


## Overall design
Extremely tight fitting internal design while at the same time creating two sealed voids with cooling fan to escavate hot air past power convertors.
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

# User Interface 
User interface is provided by https://kno.wled.ge/
![image](https://user-images.githubusercontent.com/111562616/195979012-e556c528-4a72-4744-affd-0a19fb8ae206.png)


