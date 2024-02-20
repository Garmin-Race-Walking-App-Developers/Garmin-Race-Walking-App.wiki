**When:** Inside the CIQ Simulator from VSCode, when you go to **Connect** from **Main Menu**, the watch goes for a long time without finding any nearby RWECS devices and eventually return back to the Main Menu.
<img width="389" alt="Untitled" src="https://github.com/Garmin-Race-Walking-App-Developers/Garmin-Race-Walking-App/assets/94511816/0b4fbb6c-d6cb-48fd-b08f-6bb974999fa1">
<img width="384" alt="Untitled-1" src="https://github.com/Garmin-Race-Walking-App-Developers/Garmin-Race-Walking-App/assets/94511816/62969927-e7a8-4acd-b221-a8bcc714ee8b">

**Why:** The RWECS devices are on low-power or you have not set the COM port inside the simulator so it is not using the nRF52 board to search.
**Solution:** Same solution for [this issue](https://github.com/Garmin-Race-Walking-App-Developers/Garmin-Race-Walking-App/wiki/Unable-to-connect-to-simulator#unable-to-connect-to-simulator)

It may also help to restart the simulator, and the NRF52-DK board