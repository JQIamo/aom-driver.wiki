# Absolute Maximum Ratings

The absolute maximum ratings for the front panel controls are listed below:

* Digital Input Forward Current: 15 mA.
* Digital Input Reverse Voltage: 5 V.
* Analog Input Voltage: |V<sub>ext</sub>| < 25 V.
* VCO Ctl Voltage: 0 V <= 3*(V<sub>ext</sub> + V<sub>int</sub>) < V<sub>max</sub>.
    * Here, V<sub>max</sub> is the absolute maximum rating of the frequency tuning pin on the AOM driver's VCO. **You should confirm the maximum rating for the VCO installed on your driver!**
* Atten Ctl Voltage: 0 V <= V<sub>ext</sub>/3 + V<sub>int</sub> < 4 V.


# TTL Inputs
All TTL inputs are opto-coupled with a [TLP2767](https://toshiba.semicon-storage.com/ap-en/product/opto/photocoupler/detail.TLP2767.html). The TLP2767 has a propagation delay < 20 ns and a rise/fall time < 2 ns. The TTL inputs are compatible with both 3.3 V and 5 V signals. Your digital voltage source must be able to drive 5 mA (10 mA) for 3.3 V (5 V) signaling. **All digital inputs are inverting!**

### Aux TTL
The Aux Trigger is connected to the driver's microcontroller. In the current code version (`d60202a`), this input is not used. Future code versions may include a tabled control mode where the microcontroller adjusts VCO voltage, attenuator voltage, or DDS frequency through a set of pre-programmed values. The Aux Trigger would control the rate at which the microcontroller steps through the table. 

### RF Select
The RF select TTL switches the RF source that is fed into the RF pre-amplifier. Input low selects the VCO and input high selects Aux. RF In. This TTL input only operates when the RF select switch is set to the "Ext" position.

### RF Output Ctl
The RF Output Ctl TTL controls two RF switches to turn on (input low) or off (input high) the RF output to the power amplifier. This TTL input only operates when the On/Off switch is set to the "Ext" position.

# Analog Inputs

Both analog inputs are differentially sensed by an [AD8421](http://www.analog.com/media/en/technical-documentation/data-sheets/AD8421.pdf) instrumentation amplifier. A 50 Ohm resistor provides ground isolation. The bandwidth of the instrumentation amplifier is 10 MHz, but the FM and AM bandwidths of the driver are limited by the VCO and VVA, respectively.

### VCO Ctl

The VCO Ctl input is a non-inverting input with a gain of 3 and an impedance of 10 kOhm. This input can be used to set the VCO operating frequency. The VCO Ctl input is only active when the VCO Ctl switch is in the "Ext" or "Ext + Int" positions. The absolute maximum rating of the VCO frequency tuning pin depends on the VCO model (Typically, V<sub>max</sub> > 15 V for Minicircuits VCOs). You must ensure that 0 V <= 3*(V<sub>ext</sub> + V<sub>int</sub>) < V<sub>max</sub>. V<sub>int</sub> is displayed in the VCO Voltage sub-menu on the LCD display. 

### Atten Ctl

The Atten. Control input is a non-inverting input with an impedance of 10 kOhm. This input can be used to change the power output of the AOM driver. It is only active when the attenuator control switch is in the "Ext" or "Ext + Int" positions. The voltage applied to this input is divided by 3 before being applied to the attenuator control pin. The absolute maximum rating for the attenuator control pin is 4 V. Therefore, you must ensure that 0 V <= V<sub>ext</sub>/3 + V<sub>int</sub> < 4 V. V<sub>int</sub> is displayed in the Atten. Voltage sub-menu on the LCD display. 