Welcome to the Toyota-RAV4 wiki!

- 2021 model year does not respond to the 2129 FLI parameter, but 2014 model year does. 2021 model year does respond to FLI though on service 01.

The following PIDs so far seem pre-5th gen:

- 2103: RAV4_TS_*
- 2129: RAV4_FLI_VOL
- 2151: RAV4_PREV_TRIP_DST, RAV4_VVTOT, RAV4_EOT
- 2185: RAV4_GEAR

Other potential pre-5th gen pids include:

- 213C: Injected volume, 2 byte value at offset 0, mul 2.047 div 65535
- 2121: bit 18? cruise control active