### Thermal Runaway error
**problem :** The Thermal Runaway error is caused by a drop in the hot-end temperature and triggers a disconnection of the OctoPi software from the printer. A possible cause of the temperature drop might be the excessive cooling in the firsts layers of the print (in particular when printing with cold bed).  

see https://github.com/MarlinFirmware/Marlin/issues/5341 

**solution :** Adjust the slicer cooling configuration to start the print with none or little cooling and to reach full speed around layer 5.  