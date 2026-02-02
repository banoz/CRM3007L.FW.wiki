For now only ICP using MSM9066 is tested.

[SynMOS utilities download page](http://www.syncmos.com.tw/technical.php)

[SMAP utility](http://www.syncmos.com.tw/download_file/SMAP_Setup.rar)

ISP is possible, needs more research.

Provided ISP code (SyncMOS\SMAP\ISP\ISP_38R16T1_V01.hex) has start address 0x3c80 and works on RX_0/TX_0. 

To switch it to RX_1/TX_1 the byte 0x80 at address 0x3c8b (AUX value) needs to be changed to 0x90.

Default baud rate seems to be 38400 bps. To ensure the chip is in ISP routine:

* Send 0xff -> Receive 0xa5
* Send 0x07, 0x3c, 0xff, 0xff, 0x55, 0xaa -> Receive 0xa5