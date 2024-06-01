# Import data from SolarEdge

## How to download CSV files

- Files have to be exported from https://monitoring.solaredge.com/solaredge-web/p/site/<YOURSITE>/#/charts
- On the left, select "Auswerten" an then add all datasources, that shall be exported
- In this case select: <YOUR_SOLAR-PLANT_NAME>/Energie, Zähler/Bezugs-Zähler/Energie and Zähler/Einspeise-Zähler/Energie
- In the top right corner of the chart window, there is the button for csv export

Attention: You might need to ask your installer/solarplant-admin to give you the necessary privileges to do exports.                       
During export, select the suitable time window and choose "Täglich" for "Auflösung" (different timespans allow different max. resolutions) 

## Expected column header

```
Time,Energie (Wh),ZählerBezugs-Zähler E (Wh),ZählerEinspeise-Zähler E (Wh)                                         
```
