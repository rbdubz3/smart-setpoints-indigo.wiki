### Plugin Config

* Setpoint Automation Interval - The number of minutes in between setpoint automation checks. The smart setpoint average will be compared to the current setpoint value. If there is any delta the smart setpoint value will be used.
* Manual Pause Interval - The number of minutes following manual thermostat updates to pause setpoint automation. Effectively it will hold the setpoint at the recent value for this length of time.
* Change Capture Interval - The number of minutes following manual thermostat updates for capturing setpoint changes. This accounts for users who make multiple changes in a short span of time, trying to determine a preferred setpoint value. Hence if the capture interval is 5 minutes, the last manual setpoint change during a 5 minute period will be captured.
	

### Device Config

Thermostat - the desired device. This must be of the type Indigo Thermostat. This plugin has been tested with Insteon thermostats as well as those exposed via the Unistat plugin
Temperature Units - Fahrenheit or Celcius

Learn Cool Setpoint - Whether to automatically learn and update cool setpoints for this thermostat. 
Initial Cool Setpoint - The initial value for cool setpoints 
Learn Heat Setpoint - Whether to automatically learn and update heat setpoints for this thermostat. 
Initial Heat Setpoint - The initial value for heat setpoints 
