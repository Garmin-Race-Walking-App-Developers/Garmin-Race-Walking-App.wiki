# Unable to connect to simulator

<img width="1225" alt="Untitled" src="https://github.com/Garmin-Race-Walking-App-Developers/Garmin-Race-Walking-App/assets/94511816/6d26b66c-c28f-4a83-bc02-1a7109697a28">

*   **When**: Trying to run Garmin Simulator using *VSCode > Run*
*   **Why**: The CIQ Simulator does not know which USB port the NRF52 board is on
*   **Solution**:
    
    *   In CIQ Simulator, select *Settings > BLE Settings*
        <img width="1600" alt="Untitled-1" src="https://github.com/Garmin-Race-Walking-App-Developers/Garmin-Race-Walking-App/assets/94511816/c406e696-62fe-4225-aa29-84e34b694232">
    *   Open new terminal window and use the command **ls /dev/tty.usbmodem\*** Copy the first result and paste it inside the BLE Settings box. Select *OK* and close the CIQ Simulator window.
        <img width="928" alt="Untitled" src="https://github.com/Garmin-Race-Walking-App-Developers/Garmin-Race-Walking-App/assets/94511816/1938ba9f-9c03-45ff-9505-e6d544c77464">