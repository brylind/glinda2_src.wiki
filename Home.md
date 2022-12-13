## GLINDA 2.0 is the second iteration of the Ground-based Local Infrasound Data Acquisition system. 

## Motivation:

Evidence suggests that during tornadogenesis and through the life a tornado, acoustic waves at frequencies below human hearing (i.e. infrasound) are produced. To date, data required to identify the fluid mechanism responsible for this infrasound has been extremely limited. To expand the number of samples, the design and deployment of the Ground-based Local Infrasound Data Acquisition (GLINDA) system was completed at Oklahoma State University in 2019. GLINDA was deployed alongside storm chasers based out of Oklahoma in May 2020, and has returned data over multiple severe weather events. While the first GLINDA campaign was considered a success, the 2nd iteration of this unit, GLINDA 2.0, has been developed and was deployed alongside storm chasers in April, 2022. On April 29, 2022, GLINDA 2.0 collected infrasound data emitted from a tornado event in Andover, KS. Ultimately, GLINDA 2.0 further optimizes the physical footprint of the system, reduces the total cost of the constituent components, and improves the stability of the automated operations, all while continuing to remotely collect crucial tornado-induced infrasound in the field.

The system consists of:
1. RaspberryPi 4B 
2. Adafruit Ultimate GPS Breakout
3. 0.5 INCH-D-MV Pressure Transducer (All Sensors, Inc.)
4. Custom PCB (signal conditioning, filtering, and digitization) with ADS1115 ADC
5. (optional) 4G LTE USB module. However, the GLINDA 2.0 prototype uses the existing WiFi hotspot in the storm chasing vehicle for network connectivity

\* **GLINDA 2.0 is autonomous. All scripts required to collect acoustic pressure and GPS data, as well as continuously push data to a Google Drive via rclone, are initiated on boot by Systemd services.**

## Layout/Configuration

### GLINDA 2.0 in Val and Amy Castor's storm chasing vehicle:

![GLINDA 2.0 inside the storm chasing vehicle](https://github.com/brylind/glinda2_misc/blob/main/GLINDA2_vals_truck_annoted.jpeg)


### GLINDA 2.0 internal components

![GLINDA 2.0 compoentns](https://github.com/brylind/glinda2_misc/blob/main/GLINDA2_internal_annotated.jpeg)

### Sample data

On April 29, 2022, GLINDA 2.0 collecting infrasound data during a tornado event in Andover, KS. Below is the frequency decomposition of the data collected during, before, and after the event.
![Andover, KS tornado data collected by GLINDA 2.0](https://github.com/brylind/glinda2_misc/blob/main/andover_torn_freqanal.jpg)

The radar signature and picture of the tornado that produced this data (picture taken from the dash camera of the storm chaser's vehicle):
![Radar and picture of Andover, KS tornado](https://github.com/brylind/glinda2_misc/blob/main/radar_and_tornpic.jpg)