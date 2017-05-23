# /Equipment/Fluxgate

## ./Settings
* *aqRate* - acquisition rate for adc (**uneditable**, displays current value)
* *aqTime* - acquisition time for adc (**uneditable**, displays current value)
* *sampsPerChanToAcquire* - samples read per channel (**uneditable**, displays current value, equals aqRate x aqTime)
* *physicalChannelDC* - AI channels set for DC acquisition (**uneditable**, displays current value, should read from json file?)
* *physicalChannelAC* - AI channels set for AC acquisition (**uneditable**, displays current value, should read from json file?)
* *minVolDC* - lower bound for adc DC channel (**editable**, default -10)
* *maxVolDC* - upper bound for adc DC channel (**editable**, default 10)
* *minVolAC* - lower bound for adc AC channel (**editable**, default -1)
* *maxVolAC* - upper bound for adc AC channel (**editable**, default 1)

## ./Alerts