## RF Output Testing

After powering the RF pre-amp at 6V and replacing the coupling capacitors on the RF power amp with 10 nF, broadband caps, the power output for 5 dBm input looked like this:

![RF Power vs. Freq, 5 dBm in](https://github.com/JQIamo/aom-driver/blob/GaN-Amp-Compatible/Test%20Data/TrkGen_5MHz_1-2GHz_5dBm_biasCont6V_cal_RFcapAmp.PNG)

Note that the attenuator protecting the spectrum analyzer input is not calibrated out, so 0 dBm on the graph is actually 30 dBm.

Under the same conditions but with 0 dBm input, the power output looked like this (here, the attenuator is calibrated out):

![RF Power vs. Freq, 0 dBm in](https://github.com/JQIamo/aom-driver/blob/GaN-Amp-Compatible/Test%20Data/TrkGen_5MHz_1-2GHz_0dBm_biasCont6V_cal_RFcapAmp.PNG)
