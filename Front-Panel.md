## TTL Inputs
All TTL inputs are opto-coupled with a [TLP2767](https://toshiba.semicon-storage.com/ap-en/product/opto/photocoupler/detail.TLP2767.html). The TLP2767 has a propagation delay < 20 ns and a rise/fall time < 2 ns. The TTL inputs are compatible with both 3.3 V and 5 V signals. Your digital voltage source must be able to drive 5 mA (10 mA) for 3.3 V (5 V) signaling. **All digital inputs are inverting!**

### Aux Trigger
The Aux Trigger is connected to the driver's microcontroller. In the current code version (`d60202a`), this input is not used. Future code versions may include a tabled control mode where the microcontroller adjusts VCO voltage, attenuator voltage, or DDS frequency through a set of pre-programmed values. The Aux Trigger would control the rate at which the microcontroller steps through the table. 

### Input Select
The input select TTL switches the RF source that is fed into the RF pre-amplifier. Input low selects (VCO) and input high selects (Aux. RF). This TTL input only operates when the input select switch is set to the "Ext" position.

### RF On/Off
The On/Off TTL controls two RF switches to turn on (input low) or off (input high) the RF output to the power amplifier. This TTL input only operates when the On/Off switch is set to the "Ext" position.

## Analog Inputs

Both analog inputs are differentially sensed by an [AD8421](http://www.analog.com/media/en/technical-documentation/data-sheets/AD8421.pdf) instrumentation amplifier. A 50 Ohm resistor provides ground isolation. The bandwidth of the instrumentation amplifier is 10 MHz, but the FM and AM bandwidths of the driver are limited by the VCO and VVA, respectively.

### VCO Frequency

The VCO Frequency input is a non-inverting, unity-gain input with an impedance of 10 kOhm. This input is only active when the VCO frequency switch is in the "Ext" or "Ext + Int" positions. 

### Atten. Control

The Atten. Control input is a non-inverting input with an impedance of 10 kOhm. This input is only active when the attenuator control switch is in the "Ext" or "Ext + Int" positions. The voltage applied to this input is divided by 3 before being applied to the attenuator control pin. The absolute maximum rating for the attenuator control pin is 4 V. Therefore, you must ensure that 0 V <= V<sub>ext</sub>/3 + V<sub>int</sub> < 4 V. V<sub>int</sub> is displayed in the Atten. Voltage sub-menu on the LCD display. 