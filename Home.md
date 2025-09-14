Welcome to the Nucleo-G431RB_FDCAN_Filter wiki!

## Hardware
I'm using a NUCLEO-G431RB for this demo but other Nucleo boards will work just as well. 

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
  * The row highlighted yellow, is the best to choose from.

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

<img width="724" height="604" alt="Image" src="https://github.com/user-attachments/assets/aa95e348-20e2-46cd-a440-f2282b87cbff" />

*** 

### 4. Adding code to stm32g4xx_it.c file.
Add `TimerCallbackTick` code to `SysTick_Handler` function. This will will TimerCallback driver to send CAN messages every 1 second. 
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

### 5. Creating Filters
* For the First filter, I only want ID 0x100 to pass.
* For FilterType, I'm using `FDCAN_FILTER_MASK`. This will use FilerID2 as the mask.
* By setting the mask to 0x7FF, this tells the CAN controller that I want all bits in FilterID1 to match.
* I Repeat for other CAN ID's
* For a range of 0x400 ID's to pass, I will set FilterID2 with the 2 lsb to don't care (zeros).
  * So that means All ID's in the range of 0x400 to 0x403 will pass, but all others are blocked by the CAN controller.
```
void FDCAN_Filter_Init()
{
	FDCAN_FilterTypeDef sFilterConfig;

	// Only 8 filters allocated for Standard ID
	/* Configure Rx filter for ID 0x100*/
	sFilterConfig.IdType = FDCAN_STANDARD_ID;
	sFilterConfig.FilterIndex = 1;
	sFilterConfig.FilterType = FDCAN_FILTER_MASK;
	sFilterConfig.FilterConfig = FDCAN_FILTER_TO_RXFIFO0;
	sFilterConfig.FilterID1 = 0x100;
	sFilterConfig.FilterID2 = 0x7FF;
	FDCAN_Filter(&fdcan1_msg, &sFilterConfig);

	/* Configure Rx filter for ID 0x200*/
	sFilterConfig.IdType = FDCAN_STANDARD_ID;
	sFilterConfig.FilterIndex = 2;
	sFilterConfig.FilterType = FDCAN_FILTER_MASK;
	sFilterConfig.FilterConfig = FDCAN_FILTER_TO_RXFIFO0;
	sFilterConfig.FilterID1 = 0x200;
	sFilterConfig.FilterID2 = 0x7FF;
	FDCAN_Filter(&fdcan1_msg, &sFilterConfig);

	/* Configure Rx filter for ID 0x3AB*/
	sFilterConfig.IdType = FDCAN_STANDARD_ID;
	sFilterConfig.FilterIndex = 3; // increment index as more STD ID's are added
	sFilterConfig.FilterType = FDCAN_FILTER_MASK;
	sFilterConfig.FilterConfig = FDCAN_FILTER_TO_RXFIFO0;
	sFilterConfig.FilterID1 = 0x3AB;
	sFilterConfig.FilterID2 = 0x7FF;
	FDCAN_Filter(&fdcan1_msg, &sFilterConfig);

	// This will allow a range of ID's to pass.
	/* Configure Rx filter for ID 0x40x*/
	sFilterConfig.IdType = FDCAN_STANDARD_ID;
	sFilterConfig.FilterIndex = 4; // increment index as more STD ID's are added
	sFilterConfig.FilterType = FDCAN_FILTER_MASK;
	sFilterConfig.FilterConfig = FDCAN_FILTER_TO_RXFIFO0;
	sFilterConfig.FilterID1 = 0x400;
	sFilterConfig.FilterID2 = 0x7FC; // last 2 bits are don't care. We will allow ID's 400-403 to pass.
	FDCAN_Filter(&fdcan1_msg, &sFilterConfig);

	// Only 8 filters allocated for Extended ID
	/* Configure Rx filter for ID 0x10044080*/
	sFilterConfig.IdType = FDCAN_EXTENDED_ID;
	sFilterConfig.FilterIndex = 0; // first EXT ID, so we can start at zero
	sFilterConfig.FilterType = FDCAN_FILTER_MASK;
	sFilterConfig.FilterConfig = FDCAN_FILTER_TO_RXFIFO0;
	sFilterConfig.FilterID1 = 0x10044080;
	sFilterConfig.FilterID2 = 0x1FFFFFFF;
	FDCAN_Filter(&fdcan1_msg, &sFilterConfig);
}
```

### 6. Transmitting CAN messages
I have a timer that will call this function every 1 second and send all these messages.
Based on the Filters, only some ID's will be passed to the buffer by the CAN controller.
```
void FDCAN1_TxMessage(void)
{
	FDCAN_Tx_t txMsg = {0};

	// send ID's that match the filters
	// send ID 0x100

	txMsg.txHeader.Identifier = 0x100;
	txMsg.txHeader.DataLength = 1;
	txMsg.txHeader.IdType = FDCAN_STANDARD_ID;
	txMsg.txHeader.TxFrameType = FDCAN_DATA_FRAME;
	txMsg.txHeader.FDFormat = FDCAN_CLASSIC_CAN;
	txMsg.txHeader.TxEventFifoControl = FDCAN_TX_EVENT;
	txMsg.txHeader.MessageMarker = 0;
	txMsg.txData.data[0] = 0xAA;
	FDCAN_Add_TxQueue(&fdcan1_msg, &txMsg); // add to queue

	// send ID 0x200
	txMsg.txHeader.Identifier = 0x200;
	txMsg.txHeader.DataLength = 2;
	txMsg.txHeader.IdType = FDCAN_STANDARD_ID;
	txMsg.txHeader.TxFrameType = FDCAN_DATA_FRAME;
	txMsg.txHeader.FDFormat = FDCAN_CLASSIC_CAN;
	txMsg.txHeader.TxEventFifoControl = FDCAN_TX_EVENT;
	txMsg.txHeader.MessageMarker = 0;
	txMsg.txData.data[0] = 0xAA;
	txMsg.txData.data[1] = 0xBB;
	FDCAN_Add_TxQueue(&fdcan1_msg, &txMsg); // add to queue

	// send ID 0x3AB
	txMsg.txHeader.Identifier = 0x3AB;
	txMsg.txHeader.DataLength = 3;
	txMsg.txHeader.IdType = FDCAN_STANDARD_ID;
	txMsg.txHeader.TxFrameType = FDCAN_DATA_FRAME;
	txMsg.txHeader.FDFormat = FDCAN_CLASSIC_CAN;
	txMsg.txHeader.TxEventFifoControl = FDCAN_TX_EVENT;
	txMsg.txHeader.MessageMarker = 0;
	txMsg.txData.data[0] = 0xAA;
	txMsg.txData.data[1] = 0xBB;
	txMsg.txData.data[2] = 0xCC;
	FDCAN_Add_TxQueue(&fdcan1_msg, &txMsg); // add to queue

	// send ID 0x400
	txMsg.txHeader.Identifier = 0x400;
	txMsg.txHeader.DataLength = 1;
	txMsg.txHeader.IdType = FDCAN_STANDARD_ID;
	txMsg.txHeader.TxFrameType = FDCAN_DATA_FRAME;
	txMsg.txHeader.FDFormat = FDCAN_CLASSIC_CAN;
	txMsg.txHeader.TxEventFifoControl = FDCAN_TX_EVENT;
	txMsg.txHeader.MessageMarker = 0;
	txMsg.txData.data[0] = 0x00;
	FDCAN_Add_TxQueue(&fdcan1_msg, &txMsg); // add to queue

	// send ID 0x401
	txMsg.txHeader.Identifier = 0x401;
	txMsg.txHeader.DataLength = 1;
	txMsg.txHeader.IdType = FDCAN_STANDARD_ID;
	txMsg.txHeader.TxFrameType = FDCAN_DATA_FRAME;
	txMsg.txHeader.FDFormat = FDCAN_CLASSIC_CAN;
	txMsg.txHeader.TxEventFifoControl = FDCAN_TX_EVENT;
	txMsg.txHeader.MessageMarker = 0;
	txMsg.txData.data[0] = 0x01;
	FDCAN_Add_TxQueue(&fdcan1_msg, &txMsg); // add to queue

	// send ID 0x402
	txMsg.txHeader.Identifier = 0x402;
	txMsg.txHeader.DataLength = 1;
	txMsg.txHeader.IdType = FDCAN_STANDARD_ID;
	txMsg.txHeader.TxFrameType = FDCAN_DATA_FRAME;
	txMsg.txHeader.FDFormat = FDCAN_CLASSIC_CAN;
	txMsg.txHeader.TxEventFifoControl = FDCAN_TX_EVENT;
	txMsg.txHeader.MessageMarker = 0;
	txMsg.txData.data[0] = 0x02;
	FDCAN_Add_TxQueue(&fdcan1_msg, &txMsg); // add to queue

	// send ID 0x403
	txMsg.txHeader.Identifier = 0x403;
	txMsg.txHeader.DataLength = 1;
	txMsg.txHeader.IdType = FDCAN_STANDARD_ID;
	txMsg.txHeader.TxFrameType = FDCAN_DATA_FRAME;
	txMsg.txHeader.FDFormat = FDCAN_CLASSIC_CAN;
	txMsg.txHeader.TxEventFifoControl = FDCAN_TX_EVENT;
	txMsg.txHeader.MessageMarker = 0;
	txMsg.txData.data[0] = 0x03;
	FDCAN_Add_TxQueue(&fdcan1_msg, &txMsg); // add to queue

	// these 404 and 405 won't pass
	// send ID 0x404
	txMsg.txHeader.Identifier = 0x404;
	txMsg.txHeader.DataLength = 1;
	txMsg.txHeader.IdType = FDCAN_STANDARD_ID;
	txMsg.txHeader.TxFrameType = FDCAN_DATA_FRAME;
	txMsg.txHeader.FDFormat = FDCAN_CLASSIC_CAN;
	txMsg.txHeader.TxEventFifoControl = FDCAN_TX_EVENT;
	txMsg.txHeader.MessageMarker = 0;
	txMsg.txData.data[0] = 0x04;
	FDCAN_Add_TxQueue(&fdcan1_msg, &txMsg); // add to queue

	// send ID 0x405
	txMsg.txHeader.Identifier = 0x405;
	txMsg.txHeader.DataLength = 1;
	txMsg.txHeader.IdType = FDCAN_STANDARD_ID;
	txMsg.txHeader.TxFrameType = FDCAN_DATA_FRAME;
	txMsg.txHeader.FDFormat = FDCAN_CLASSIC_CAN;
	txMsg.txHeader.TxEventFifoControl = FDCAN_TX_EVENT;
	txMsg.txHeader.MessageMarker = 0;
	txMsg.txData.data[0] = 0x05;
	FDCAN_Add_TxQueue(&fdcan1_msg, &txMsg); // add to queue

	// send ID 0x10044080
	txMsg.txHeader.Identifier = 0x10044080;
	txMsg.txHeader.DataLength = 8;
	txMsg.txHeader.IdType = FDCAN_EXTENDED_ID;
	txMsg.txHeader.TxFrameType = FDCAN_DATA_FRAME;
	txMsg.txHeader.FDFormat = FDCAN_CLASSIC_CAN;
	txMsg.txHeader.TxEventFifoControl = FDCAN_TX_EVENT;
	txMsg.txData.data[0] = 0xAA;
	txMsg.txData.data[1] = 0xBB;
	txMsg.txData.data[2] = 0xCC;
	txMsg.txData.data[3] = 0xDD;
	txMsg.txData.data[4] = 0xEE;
	txMsg.txData.data[5] = 0xFF;
	txMsg.txData.data[6] = 0x1A;
	txMsg.txData.data[7] = 0x2B;
	txMsg.txHeader.MessageMarker = 0;
	FDCAN_Add_TxQueue(&fdcan1_msg, &txMsg); // add to queue

	// send non matching ID's below to show the filter works

	// send ID 0x111
	txMsg.txHeader.Identifier = 0x111;
	txMsg.txHeader.DataLength = 2;
	txMsg.txHeader.IdType = FDCAN_STANDARD_ID;
	txMsg.txHeader.TxFrameType = FDCAN_DATA_FRAME;
	txMsg.txHeader.FDFormat = FDCAN_CLASSIC_CAN;
	txMsg.txHeader.TxEventFifoControl = FDCAN_TX_EVENT;
	txMsg.txHeader.MessageMarker = 0;
	txMsg.txData.data[0] = 0xAA;
	FDCAN_Add_TxQueue(&fdcan1_msg, &txMsg); // add to queue

	// send ID 0x205
	txMsg.txHeader.Identifier = 0x205;
	txMsg.txHeader.DataLength = 2;
	txMsg.txHeader.IdType = FDCAN_STANDARD_ID;
	txMsg.txHeader.TxFrameType = FDCAN_DATA_FRAME;
	txMsg.txHeader.FDFormat = FDCAN_CLASSIC_CAN;
	txMsg.txHeader.TxEventFifoControl = FDCAN_TX_EVENT;
	txMsg.txHeader.MessageMarker = 0;
	txMsg.txData.data[0] = 0xAA;
	txMsg.txData.data[1] = 0xBB;
	FDCAN_Add_TxQueue(&fdcan1_msg, &txMsg); // add to queue

	// send ID 0x300
	txMsg.txHeader.Identifier = 0x300;
	txMsg.txHeader.DataLength = 3;
	txMsg.txHeader.IdType = FDCAN_STANDARD_ID;
	txMsg.txHeader.TxFrameType = FDCAN_DATA_FRAME;
	txMsg.txHeader.FDFormat = FDCAN_CLASSIC_CAN;
	txMsg.txHeader.TxEventFifoControl = FDCAN_TX_EVENT;
	txMsg.txHeader.MessageMarker = 0;
	txMsg.txData.data[0] = 0x01;
	txMsg.txData.data[1] = 0x02;
	txMsg.txData.data[2] = 0x03;
	FDCAN_Add_TxQueue(&fdcan1_msg, &txMsg); // add to queue

	// send ID 0x100440C0
	txMsg.txHeader.Identifier = 0x100440C0;
	txMsg.txHeader.DataLength = 8;
	txMsg.txHeader.IdType = FDCAN_EXTENDED_ID;
	txMsg.txHeader.TxFrameType = FDCAN_DATA_FRAME;
	txMsg.txHeader.FDFormat = FDCAN_CLASSIC_CAN;
	txMsg.txHeader.TxEventFifoControl = FDCAN_TX_EVENT;
	txMsg.txHeader.MessageMarker = 0;
	txMsg.txData.data[0] = 0x11;
	txMsg.txData.data[1] = 0x22;
	txMsg.txData.data[2] = 0x33;
	txMsg.txData.data[3] = 0x44;
	txMsg.txData.data[4] = 0x55;
	txMsg.txData.data[5] = 0x66;
	txMsg.txData.data[6] = 0x77;
	txMsg.txData.data[7] = 0x88;
	FDCAN_Add_TxQueue(&fdcan1_msg, &txMsg); // add to queue
}

```

### 6. Build and program Nucleo board.
* From here you should be able to build the project and program the Nucleo board.
* Open the VCP port with something like Docklight and monitor the messages. You should receive messages like below.
* Notice how only specific ID's or range of ID's was passed through by the CAN controller. All other ID's were not passed through.

```
ID=0x100, dlc = 1, 0xAA <CR><LF>
ID=0x200, dlc = 2, 0xAA 0xBB <CR><LF>
ID=0x3AB, dlc = 3, 0xAA 0xBB 0xCC <CR><LF>
ID=0x400, dlc = 1, 0x0 <CR><LF>
ID=0x401, dlc = 1, 0x1 <CR><LF>
ID=0x402, dlc = 1, 0x2 <CR><LF>
ID=0x403, dlc = 1, 0x3 <CR><LF>
ID=0x10044080, dlc = 8, 0xAA 0xBB 0xCC 0xDD 0xEE 0xFF 0x1A 0x2B <CR><LF>
```

