Welcome to the Nucleo-G431RB_FDCAN_Filter wiki!

## Description
Preliminary set up of the STM32.
We are going to need some Bit timing values when we enable the FDCAN controller. Follow the steps below.


### 1. CAN Bit Timing Calculator
* Go to [CAN Bit Timing Calculator](http://www.bittiming.can-wiki.info/)
  * Select ST from the dropdown.
  * The PLCK1 clock rate for this project is 85MHz.
  * We'll use 500 kbit/s for this demonstration.
  * Click the `Request Table` button.

<img width="892" height="312" alt="Image" src="https://github.com/user-attachments/assets/42b95519-2a55-43c7-9b4c-8547e7a64398" />

***

### 2. Choose parameters from table
* In the table below, you'll see something like this.
  * You'll need the Prescaler, Seg1 and Seg2 values.

<img width="587" height="97" alt="Image" src="https://github.com/user-attachments/assets/f67067da-47f8-46d1-ade1-2c49b4be1cc2" />

***

### 3. CAN bit timing setup in CubeMX
* Enable the FDCAN controller.
* For Frame Format, select `Classic Mode`
* I'm using `Internal Loopback Mode` for this demo. Change to `Normal Mode` when you want to communicate with other CAN nodes.
* Be sure to allocate filters for STD and EXT ID's. 
  * You can have up to 28 STD ID filters.
  * You can have up to 8 EXT ID filters.
* With the calculated values, fill in the Prescaler, SEG1 and SEG2 values. 
* Generate Code.

<img width="708" height="705" alt="Image" src="https://github.com/user-attachments/assets/fc3562e4-7c84-4d31-968d-5a91a4ac32fb" />

*** 

### 4. Adding code to stm32g4xx_it.c file.
Add `TimerCallbackTick` code to `SysTick_Handler` function
```
void SysTick_Handler(void)
{
  /* USER CODE BEGIN SysTick_IRQn 0 */

  /* USER CODE END SysTick_IRQn 0 */
  HAL_IncTick();
  /* USER CODE BEGIN SysTick_IRQn 1 */
  TimerCallbackTick(&timerCallback);
  /* USER CODE END SysTick_IRQn 1 */
}
```

---

### 5. Build and program Nucleo board.
* From here you should be able to build the project and program the Nucleo board.
* Open the VCP port with something like Docklight and monitor the messages.


