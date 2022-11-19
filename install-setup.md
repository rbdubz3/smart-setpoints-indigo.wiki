### Plugin Config

* Setpoint Automation Interval - The number of minutes in between setpoint automation checks. The smart setpoint average will be compared to the current setpoint value. If there is any delta the smart setpoint value will be used.
* Manual Pause Interval - The number of minutes following manual thermostat updates to pause setpoint automation. Effectively it will hold the setpoint at the recent value for this length of time.
* Change Capture Interval - The number of minutes following manual thermostat updates for capturing setpoint changes. This accounts for users who make multiple changes in a short span of time, trying to determine a preferred setpoint value. Hence if the capture interval is 5 minutes, the last manual setpoint change during a 5 minute period will be captured.
	

### Device Config

* Thermostat - the desired device. This must be of the type Indigo Thermostat. This plugin has been tested with Insteon thermostats as well as those exposed via the Unistat plugin
* Temperature Units - Fahrenheit or Celcius
* Learn Cool Setpoint - Whether to automatically learn and update cool setpoints for this thermostat. 
* Initial Cool Setpoint 12am-6am: - The initial value for cool setpoints for 12am-6am
* Initial Cool Setpoint 6am-12pm: - The initial value for cool setpoints for 6am-12pm
* Initial Cool Setpoint 12pm-6pm: - The initial value for cool setpoints for 12pm-6pm
* Initial Cool Setpoint 6pm-12am: - The initial value for cool setpoints for 6pm-12am
* Learn Heat Setpoint - Whether to automatically learn and update heat setpoints for this thermostat. 
* Initial Heat Setpoint 12am-6am: - The initial value for heat setpoints for 12am-6am
* Initial Heat Setpoint 6am-12pm: - The initial value for heat setpoints for 6am-12pm
* Initial Heat Setpoint 12pm-6pm: - The initial value for heat setpoints for 12pm-6pm
* Initial Heat Setpoint 6pm-12am: - The initial value for heat setpoints for 6pm-12am

The 'Reset Setpoints' button will remove any of the existing 'learned' setpoint values and replace them with the hourly 'Initial' values. I find this useful when switching seasons.
