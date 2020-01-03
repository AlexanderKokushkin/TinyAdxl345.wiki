My setup for BirdBox :

```
  Adxl345::init();	
  Adxl345::setRangeSettings(2);
  Adxl345::setTapDetectionOnXYZ(false,false,true);	
  Adxl345::setTapThreshold(2); 
  Adxl345::setTapDuration(15);
  Adxl345::setINT_ENABLE(false,true,false,false,false,false,false,false);
```
....

```
        uint8_t interrupts = Adxl345::getINT_SOURCE();
		if(interrupts & (1<<Adxl345::BIT_SINGLE_TAP)){
	        sprintf_P( Lcd::lazy, PSTR(" TAP %03u T%02u"),tapCounter++,0);
	        pushIntoScreen(Lcd::lazy);
        }
```