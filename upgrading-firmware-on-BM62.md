P2_0 and P2_4 pulled to ground

EAN pulled high directly to VDD_IO (this is required even that datasheet stated there is pullup!)

22uF cap on VDD_IO (check erata)

5V connected to 5V

gnd to gnd on cp2102

rx to B10 of stm32

tx to B11 of stm32

run isbtflash.exe

select com port, speed 115200:240 hit connect

browse-> select firmware files:

BT5506_SHS_FLASH.H00

BT5506_SHS_FLASH.H01

BT5506_SHS_FLASH.H02

BT5506_SHS_FLASH.H03

BT5506_SHS_FLASH.H04

BT5506_SHS_FLASH.H05

BT5506_SHS_FLASH.H06

BT5506_SHS_FLASH.H07

BT5506_SHS_FLASH.H08

BT5506_SHS_FLASH.H09

BT5506_SHS_FLASH.H10

BT5506_SHS_FLASH.H11

BT5506_SHS_FLASH.H12

BT5506_SHS_FLASH.H13

BT5506_SHS_FLASH.H14

BT5506_SHS_FLASH.H15


hit update button

after the restart of the module identify in EEPROM_tool as IS2064S_012_SPK02_V2.1_BETA

unfortunately, EEPROM_TOOL is not able to upload a new EEPROM patch created from 

UITool_IS206x_012_DualModeSPK_v2.1.25_UI_Default_Table.txt or UITool_IS206x_012_DualModeSPK_v2.1.25_BM62_EVB_UartEnable.txt

and IS206X_012_DUALMODESPK2.1_E1.0.4.1_1214.bin

"Device's IC version doesn't match File's IC version: IS206X_012_DUALMODESPK2.1_E1.0"


reading the second post in this thread https://www.microchip.com/forums/m1046854.aspx I just remembered about stupid EAN PIN!

PULL P2_0 and ENA DOWN DIRECTLY TO GROUND! reset! -> IS206X_012_DUALMODESPK2.1_E1.0 !!! VOHO!!

write new eeprom, do not forget check "Load default in into IP" on third screen of MPET.exe





