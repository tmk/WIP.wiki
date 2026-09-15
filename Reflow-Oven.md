# Arduino-based Projects
## Tiny Reflow Controller
ATMega328P + MAX31856 + OLED(SSD1306_128x64_I2C), temp plotting
 
- https://github.com/rocketscream/TinyReflowController

## Smallish Reflow Controller
based on TinyReflowController. This seems to have a better temperature control.

- https://github.com/clytle374/Smallish-Reflow-Controller

## reflowOvenController
graph on LCD

- https://github.com/estechnical/reflowOvenController
- https://github.com/0xPIT/reflowOvenController

## ReflowOven
ATMega32u4 + SSD1306
- https://github.com/ohararp/ReflowOven

## Reflow-Oven-Controller
MAX31855 + LCD 8x2
- https://github.com/rocketscream/Reflow-Oven-Controller

## Reflowduino
ATMega32U4 + Bluetooth(or ESP32) with Mobile App

- https://github.com/botletics/Reflowduino

## ReflowMaster 
- https://github.com/UnexpectedMaker/ReflowMaster


# Solder Paste
## ChipQuik SMD291AX/TS391AX(Sn63/Pb37)                                                         
https://www.chipquik.com/datasheets/SMD291AX50T3.pdf                                         
```
  Temperature (Degree Celcius)                                                                 
      |                                                                                        
  235-|                                         x x x                                          
      |                                       x   |   x                                        
  183-|                                     x     |     x                                      
      |                                   x |     |     | x                                    
      |                                 x   |     |     |   x                                  
  150-|                               x     |     |     |    x                                 
      |                       x x x x |     |     |     |     x                                
  100-|               x x x x         |     |     |     |      x                               
      |             x |               |     |     |     |      x                               
      |           x   |               |     |     |     |       x                              
      |         x     |               | 30s | 60s | 30s |       x                              
      |       x       |               |     |     |     |        x                             
      |     x         |               |           |              x                             
      |   x   2.5C/s  |    0.55C/s    |  0.94C/s  |  -1.7C/s                                   
  25 -| x             |               |           |                                            
      |      30s      |      90s      |           |                                            
      |     Preheat   |     Soaking   |   Reflow  |    Cool                                    
   0  |_ _ _ _ _ _ _ _|_ _ _ _ _ _ _ _|_ _ _ _ _ _|_ _ _ _ _ _ _ _ _ _ _                       
                                                                 Time (Seconds)  
```


##  ChipQuik SMD291NSL/TS391SNL(Sn96.5/Ag3.0/Cu0.5)                                              
https://www.chipquik.com/datasheets/SMD291SNL50T3.pdf
```                                    
  Temperature (Degree Celcius)                                                                 
  249-|                                         x x x                                          
      |                                       x   |   x                                        
  217-|                                     x     |     x                                      
      |                                   x |     |     | x                                    
      |                                 x   |     |     |   x                                  
  175-|                               x     |     |     |    x                                 
      |                       x x x x |     |     |     |     x                                
  150-|               x x x x         |     |     |     |      x
      |             x |               |     |     |     |      x
      |           x   |               |     |     |     |       x
      |         x     |               | 30s | 30s | 30s |       x
      |       x       |               |     |     |     |        x
      |     x         |               |           |              x
      |   x   1.4C/s  |    0.28C/s    |  1.25C/s  |  -1.1C/s
  25 -| x             |               |           |
      |      90s      |      90s      |           |
      |     Preheat   |     Soaking   |   Reflow  |    Cool
   0  |_ _ _ _ _ _ _ _|_ _ _ _ _ _ _ _|_ _ _ _ _ _|_ _ _ _ _ _ _ _ _ _ _
                                                                 Time (Seconds)
```

## Kester
- https://www.kester.com/DesktopModules/Bring2mind/DMX/API/Entries/Download?Command=Core_Download&EntryId=61938&language=en-US&PortalId=0&TabId=96
- https://www.kester.com/DesktopModules/Bring2mind/DMX/API/Entries/Download?Command=Core_Download&EntryId=61924&language=en-US&PortalId=0&TabId=96
- https://www.kester.com/DesktopModules/Bring2mind/DMX/API/Entries/Download?Command=Core_Download&EntryId=61932&language=en-US&PortalId=0&TabId=96


## MG Chemicals
- [4900P – SAC305 Solder Paste – No-Clean](https://mgchemicals.com/downloads/tds/tds-4900p.pdf)
- [4860P – Sn63/Pb37 Solder Paste – No-Clean](https://mgchemicals.com/downloads/tds/tds-4860p.pdf)