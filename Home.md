Welcome to the Nucleo-G431RB_FDCAN_Filter wiki!






### CAN bit timing
* Be sure to allocate filters for STD and EXT ID's. 
  * You can have up to 28 STD ID filters.
  * You can have up to 8 EXT ID filters.

<img width="708" height="705" alt="Image" src="https://github.com/user-attachments/assets/fc3562e4-7c84-4d31-968d-5a91a4ac32fb" />

* Go to [CAN Bit Timing Calculator](http://www.bittiming.can-wiki.info/)
  * Select ST from the dropdown.
  * The PLCK1 clock rate for this project is 85MHz.
  * We'll use 500 kbit/s for this demonstration.
  * Click the `Request Table` button.

* In the table below, you'll see something like this.



<img width="892" height="312" alt="Image" src="https://github.com/user-attachments/assets/42b95519-2a55-43c7-9b4c-8547e7a64398" />