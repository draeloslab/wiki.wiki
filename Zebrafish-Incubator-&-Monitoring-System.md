Product Description: Isotemp Peltier Low Temparature Incubator -- 178L 120V

## Instruction Manual
Find the Instruction Manual [here](https://drive.google.com/file/d/1UVm5WWrkpjynBZwG1FqhVpfHOVwE4rQg/view?usp=drive_link)

## Incubator Monitoring System

See the [zebrafish-monitoring Github repo](https://github.com/draeloslab/zebrafish-monitoring) to see the code for the monitoring system for continuously tracking incubator temperature via RS-232 serial communication on _lentis_. This sytem logs hourly temperature readings to a monthly CSV file and will place an automated phone call when the temperature goes outside a threshold or there is a suspected power loss.

### Editing `config.py`
Edit the `config.py` to set the:
- Serial port and baud rate 
- Temperature thresholds
- Logging intervals
- Alert cooldown times
- Twilio account SID and Authorization Token
- Twilio call number

### Running the monitor
```
python main.py
```
This script will:
- continuously query the incubator (every 60 s)
- logs hourly temperature readings
- place phone call alert when abnormal conditions occur

### Logging
Log files are writen to `log/incubator_log_YYYY_MM.csv`
Each row includes:
- timestamp
- temperature values in &deg;C (T1 = setpoint, T2 = current temp, T3 = reference temp, T4 = sample temp (for optional probe))
- system status (e.g. OK, LOW TEMP, HIGH TEMP, SUSPECTED POWER LOSS)


