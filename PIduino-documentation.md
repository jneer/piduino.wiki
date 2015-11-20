_This is my original documentation of the PIduino analog voltage input lock developed at NICT, Tokyo in 2011._


PIduino 1.0
=============


The Arduino-based dither lock for locking the OPO probe to minimum or maximum parametric gain is ready in a 1.0 version. Its workings and interface is explained here, with source code and circuit diagram in a follow-up post.

#### Physical interface

3 BNC connections:

* Detector input (DC) - should be in the range 0-5V, preferably filling it as much as possible (using a scaling amplifier after the detector).
* Trigger input - TTL pulse synchronized with the 10 kHz main chopping signal. Possibly delayed a few μs, but seems to be okay with 0 delay.
* Analog output - in the range 0-5V, can go directly to the piezo amplifier. Can also be split for triangle wave scope triggering.

There are two options for power -- either a standard round plug for a power brick with recommended voltage 7-12V, or the USB connection. The USB connection can also be used for hooking up to a computer, which allows parameter tuning via serial ("COM5" or similar) communication.

2 buttons:

* Reset, which reboots the micro-controller and loads parameters stored on the internal EEPROM memory.
* Mode, which cycles between feedback and triangle wave output, or, alternatively, through

    1. idle mode (constant output at the set bias level)
    2. triangle wave (0-5V at about 2 Hz)
    3. locking with + polarity
    4. locking with - polarity

Which of the two cycle patterns are used should be determined by the `modeCheck(true|false);` line in the main loop of the code.

<!--<a href="http://localhost/ngword/wp-content/uploads/2011/02/2011-02-24-15.43.32.jpg"><img src="http://localhost/ngword/wp-content/uploads/2011/02/2011-02-24-15.43.32-1024x768.jpg" alt="" title="2011-02-24 15.43.32" width="550" height="412" class="aligncenter size-large wp-image-297" /></a>-->

![PIduino in a box](2011-02-24-15.43.32-1024x768.jpg)

#### Operation

PIduino needs a trigger signal to work. On an incoming signal, the analog input value is sampled, held and AD-converted at 10 bits resolution. The sample-and-hold is fast, so the input value is not integrated, but the data conversion takes time. More precisely 13 cycles of the AD clock. The default clock frequency is 125 kHz (16 MHz/128), but in PIduino it is increased to 1 MHz, at the expense of some precision.

The output 12-bit DA converter is interfaced with serial I<sup>2</sup>C interface which is really slow and limits the overall speed to about 5 kHz, that is, the feedback is only updated every second chopping cycle.

The output feedback voltage is determined by

$V_{out} = V_{bias} + V_{feedback} + V_{modulation}$.

$V_{bias} = 5V \times B/4096$is a live-adjustable parameter, but should probably just be fixed in the middle at 2.5V (2048). $V_{modulation} $is a sine-wave with a live-adjustable amplitude. Its period $\omega_{mod}$ is fixed at 2048 &mu;s, although this can be changed in the code.

For the feedback signal:

$V_{feedback}[k] = p \left( g_P e[k] + g_I (e[k] + e[k-1]) \right) / 2^{g_T}$,

where $g_P$ and $g_I$ are P and I gain, $p$ is polarity (+/-), $g_T$ is a total gain scaling exponent, and the error is obtained from demodulating the analog input:

$e_d = V_{in} \sin(\omega_{mod}t - \phi_{d})$,

$e[k] = \alpha e_d + (1-\alpha) e[k-1].$

The last line works as a [low-pass filter](http://en.wikipedia.org/wiki/Low-pass_filter#Discrete-time_realization) with time constant $RC = \Delta_t(1-\alpha)/\alpha$, where $\Delta_t$ is sampling time - in our case 200 &mu;s. At the time of writing I have set $\alpha$ to 1/4 (actually 2/8), which seems to be a bad choice since the 600 &mu;s time constant is way too short to filter out the fundamental and harmonic of the lock-in signal (with a 2048 &mu;s sine wave period). The lock works in spite of this, though.

The lock-in phase $phi_d$ is a live-adjustable parameter.

One should play a bit around with all the parameters to find suitable values. The live-adjustable parameters and their allowed ranges are:

param      role                                                                         range                                                          good value
-----      ---------------------------------------------------------------------------  -------                                                        ----------
$g_P$      proportional gain                                                            [0;99]                                                         4
$g_I$      integral gain                                                                [0;99]                                                         16
$g_T$      gain scaling (note the different role as binary exponent and not as factor)  [0;99]                                                         14
$p$        polarity                                                                     {-1, 1}                               
$A_{mod}$  modulation amplitude                                                         [0;9999], usually on the order 10-100                          20
$\phi_{d}$ demodulation (lock-in) phase                                                 [0;9999], only makes sense with a number < 2048 (sine period)  1800
$B$        output bias in bits                                                          [0;9999], makes sense with 2048, the half max value            2048
$s$        locking set point (not in use - reserved for use with standard DC lock)      [0;9999], only makes sense with value < 1024 (input max)

#### Communication interface

The box is controlled by connecting to PC with USB and sending serial simple serial commands according to this UI, where X is any digit. Commands are case-sensitive, and all digit positions must be filled (i.e. "P04" or "P4 " instead of "P4").

command  effect
-------- -------
PXX      set $g_P$
IXX      set $g_I$
TXX      set $g_T$
L        toggle polarity
AXXXX    set $A_{mod}$
DXXXX    set $phi_d$
BXXXX    set $B$
SXXXX    set $s$
C        clear integrated error
E        store current settings to EEPROM memory
M        toggle output mode {0:idle, 1:triangle, 2:lock}
Q        query for a return string with current parameters

In daily use it should not be necessary to change these parameters often -- for the recommended parameters of the previous table, it seems to work well with "set and forget".



Simple, single channel Arduino PI
=================================

The PI circuit works fairly well. It can run at 5 kHz chop rate - needs an external trigger to initiate the AD conversion, calculate the PI output and send the value to the DAC. It seemed to work as it should when testing on a HD phase lock.

Code below.

###Possible improvements:
* Faster communication with DAC. The current serial I<sup>2</sup>C is 400 kbps and takes up most of the cycle. Parallel interface is probably desired.
* Interrupt for triggering instead of the current while loop. See [this blog post](http://todbot.com/blog/2010/09/25/softi2cmaster-add-i2c-to-any-arduino-pins/)


###Desired features for next implementation:
* Two channels for the full AC/DC implementation with a modulated, down-mixed error signal 90° out of phase. For that we need:
  * sine curve fitting routine, or...
  * min/max search; subtract the noise amount, check that 0-crossing of one channel matches with min/max of the other
  * scaling and offset shift of each AI channel to cover e.g. 1-4 V
  * setpoint variable should be a phase angle instead of voltage level
  * weighted summing of the two scaled channels to obtain a sine curve with 0-crossing (2.5 V crossing) at the set phase

Code
----

###PIduino_simple
Basic layout of code:


<pre lang="LANGUAGE" line="1">
 #include <Wire.h>
 #include <EEPROM.h>

// defines for setting and clearing regist bits
 #ifndef cbi
 #define cbi(sfr, bit) (_SFR_BYTE(sfr) &= ~_BV(bit))
 #endif
 #ifndef sbi
 #define sbi(sfr, bit) (_SFR_BYTE(sfr) |= _BV(bit))
 #endif

 #define FASTADC 1  // modify clock prescaler of ADC for faster conversion
 #define I2C_RATE 12  // set two-wire (I2C) bit rate register; minimum is 10. 
                     // 72 for normal 100kbps operation, 12 for 400kbps

 #define DAC_WRITE (0xC << 3 | 0x0)  // device code 1100 + address 000 + write bit
 #define DAC_READ (0xC << 3 | 0x1) // device code 1100 + address 000 + read bit
 #define DAC_MODE (0x0 << 4) // fast mode 00 + no power down 00

 #define aiPin 0
 #define triggerPin 7
 #define debugledPin 13
 #define aiRes 10 // ADC resolution
 #define aiMin 0
 #define aiMax 1023
 #define aoRes 12 // DAC resolution
 #define aoMin 0
 #define aoMax 4095


// PI parameters
int setpoint;// = 205;
unsigned int gainP;// = 512;
unsigned int gainI;// = 0;
unsigned int gainT;// = 1; // total gain
int polarity;// = 1;
int aoBias;// = 82;  // analog output bias

int aiVal = 0;      // analog input; process variable
long error = 0;     // instantaneous error; PV - SP, scaled by aiScaling
long errorInt = 0;  // integrated error, scaled by aiScaling
int aoMV = 0;      // sum of P and I terms; manipulated variable
int aoVal = 2047;   // analog output; bias + MV

// triangle wave parameters
unsigned int twFrequency = 25;
unsigned int twAmplitude = 2047;
int twBias = 2047;

unsigned long twStartTime = 0;
unsigned long twLength = 1000000L / twFrequency;
unsigned long twPhase;
int aoTw;

char outputMode = 'w';

boolean triggered = LOW;
byte comm[3];
byte regist[12];


// initial setup
void setup() {
  Wire.begin();                  // initiate I2C communication with DAC
  Serial.begin(115200);         // initiate serial communication with PC
  pinMode(debugledPin, OUTPUT);  // LED for general debugging usage
  pinMode(triggerPin, INPUT);    // digital input for trigger signal
  // set two-wire (I2C) bit rate register; minimum is 10. 
  // 72 for normal 100kbps operation, 12 for 400kbps
  TWBR = I2C_RATE;  
  if (FASTADC) {
    // set ADC prescale to 16 for ~57 kHz conversion rate
    sbi(ADCSRA,ADPS2) ;
    cbi(ADCSRA,ADPS1) ;
    cbi(ADCSRA,ADPS0) ;
  }
  readEEPROM(); // recall saved settings
}


// main loop
void loop() {
  if (outputMode == 'l') {    // determine analog output
    awaitTrigger();             // wait for trigger
    aiVal = analogRead(aiPin);  // read analog input
    aoVal = aoCalculate();
    triggered = LOW;            // return trigger state
  } else if (outputMode == 'w') {
    aoVal = aoTriangle();
  }
  writeDAC(aoVal);            // write analog out
  parameterUpdate();          // check for incoming serial commands
}


// loop indefinitely until trigger arrives
void awaitTrigger() {
  while (!triggered) {
    triggered = digitalRead(triggerPin);
  }
}


// PI core - calculates the output voltage based on input, set point and settings
long aoCalculate() {
  error = (aiVal - setpoint);
  errorInt = errorInt + error;
  aoMV = (polarity * gainT * (gainP * error + gainI * errorInt)) >> aiRes;
  if (aoBias + aoMV < aoMin || aoBias + aoMV > aoMax) {
    errorInt = 0;
  }
  return constrain(aoBias + aoMV, aoMin, aoMax);
}


// triangle wave generation
long aoTriangle() {
  twPhase = micros() - twStartTime;
  if (twPhase >= twLength) {
//    digitalWrite(debugledPin, HIGH);
    twStartTime = micros();
    twPhase = 0;  
  }
  if (twPhase < twLength/2) {
    aoTw = twBias + 4 * twAmplitude * twPhase/twLength - twAmplitude;

  } else {
    aoTw = twBias - 4 * twAmplitude * (twPhase-twLength/2)/twLength + twAmplitude;
  }
  return aoTw;
}


// write 12-bit data value to MCP4725 DAC and update its output
void writeDAC(int data) {
  Wire.beginTransmission(DAC_WRITE);
    Wire.send(DAC_MODE | data >> 8); // higher 4 bits
    Wire.send(0xFF & data);          // lower 8 bits (& operator truncates to length of shortest input, here FF)
  Wire.endTransmission();
}


// commands received via serial communication from PC should be 3 bytes long,
// first byte is the command type, the next two are optional parameter value
// and otherwise irrelevant (can be anything)
void parameterUpdate() {
  if (Serial.available() > 2) {  // if 3 bytes available, read and flush
    for (int i = 0; i < 3; i++) {
      comm[i] = Serial.read();
    }
    Serial.flush();
    
    // check the command type in the first byte and take appropriate action
    switch (comm[0]) {
      case 'P':  // change P-gain, 2 bytes (unsigned int)
        // read two bytes, multiply the first by 256
        // equivalent to  gainP = (comm[1] << 8) | comm[2];
        gainP = 256 * comm[1] + comm[2];
        break;
      case 'I':  // change I-gain, 2 bytes (unsigned int)
        gainI = 256 * comm[1] + comm[2];
        break;
      case 'G':  // change total gain, 2 bytes (unsigned int)
        gainT = 256 * comm[1] + comm[2];
        break;
      case 'L':  // toggle or change polarity, '+', '-' or 't'
        switch (comm[1]) {
          case 't':
            polarity *= -1;
            break;
          case '+':
            polarity = 1;
            break;
          case '-':
            polarity = -1;
            break;
        }
        break;
      case 'S':  // change set point for locking, 2 bytes (int)
        setpoint = 256 * comm[1] + comm[2];
        setpoint = constrain(setpoint, aiMin, aiMax);
        break;
      case 'B':  // change output offset bias, 2 bytes (int)
        aoBias = 256 * comm[1] + comm[2];
        aoBias = constrain(aoBias, aoMin, aoMax);
        break;
      case 'C':  // clear accumulated error, i.e. reset I
        errorInt = 0;
        break;
      case 'E':  // write settings to EEPROM
        writeEEPROM();
        break;
      case 'M':  // change output mode between triangle wave and PI lock, 'w', 'l', 't'
        if (comm[1] == 'w') outputMode = 'w';
        if (comm[1] == 'l') outputMode = 'l';
        if (comm[1] == 't') {
          if (outputMode == 'w') {
            outputMode = 'l';
          } else {
            outputMode = 'w';
          }
        }
        break;            
      case 'Q':  // query settings, calling program must read the following serial stream
        Serial.print("P");
        Serial.print(gainP);
        Serial.print(" I");
        Serial.print(gainI);
        Serial.print(" T");
        Serial.print(gainT);
        Serial.print(" pol");
        Serial.print(polarity);
        Serial.print(" sp");
        Serial.print(setpoint);
        Serial.print(" b");
        Serial.print(aoBias);
        Serial.print(" M");
        Serial.print(outputMode);
        break;
    }
  }
  
}


// store gain, polarity, set point and bias settings in non-volatile memory
void writeEEPROM() {
  regist[0] = byte(gainP / 256);
  regist[1] = byte(gainP % 256);
  regist[2] = byte(gainI / 256);
  regist[3] = byte(gainI % 256);
  regist[4] = byte(gainT / 256);
  regist[5] = byte(gainT % 256);
  regist[6] = char(polarity / 256); // char is a signed byte
  regist[7] = char(polarity % 256);
  regist[8] = byte(setpoint / 256);
  regist[9] = byte(setpoint % 256);
  regist[10] = byte(aoBias / 256);
  regist[11] = byte(aoBias % 256);
  for (int i = 0; i < 12; i++) {
    EEPROM.write(i, regist[i]);
  }
}


// read gain, polarity, set point and bias settings from non-volatile memory
void readEEPROM() {
  for (int i = 0; i < 12; i++) {
    regist[i] = EEPROM.read(i);
  }
  gainP = 256 * regist[0] + regist[1];
  gainI = 256 * regist[2] + regist[3];
  gainT = 256 * regist[4] + regist[5];
  polarity = 256 * regist[6] + regist[7];
  setpoint = 256 * regist[8] + regist[9];
  aoBias = 256 * regist[10] + regist[11];
}

</pre>



Analog in and out with Arduino + DAC
====================================

This oscilloscope snapshot shows the timing of an analog input being converted to digital by Arduino's built-in ADC (with 16x prescaler for fast conversion) and processed directly through to the external DAC through I<sup>2</sup>C.

<!--<a href="http://localhost/ngword/wp-content/uploads/2010/09/DSC_0391.jpg"><img src="http://localhost/ngword/wp-content/uploads/2010/09/DSC_0391-300x225.jpg" alt="Arduino Analog read followed by write to DAC over I2C (3x9 bits)" title="DSC_0391" width="300" height="225" class="alignnone size-medium wp-image-139" /></a>-->

[![Arduino Analog read followed by write to DAC over I2C (3x9 bits)](DSC_0391-300x225.jpg)](DSC_0391.jpg)

The input signal (pink) is a sine curve, chopped at 5 kHz with 20% duty cycle to simulate our normal optical probe beams. The blue signal is a trigger from the 5 kHz source, delayed by pulse generator to coincide with the signal on state. The Arduino code runs a while loop waiting for a DI to go high, so this trigger signal should be long enough that it will be caught by the relatively slow code:

    while (!triggered) {
      triggered = digitalRead(triggerPin);
    }

The green curve shows the SCL (two-wire/I<sup>2</sup>C clock) signal at 400 kbps, initiated on completion of the AD conversion. As soon as the final STOP bit is transmitted, the DAC changes its output value (yellow) to match the measured input <del datetime="2011-02-02T05:12:40+00:00">(averaged over the conversion time)</del>. <ins datetime="2011-02-02T05:12:40+00:00">The input is retained by a sample-and-hold circuit after 1.5 ADC clock cycles (1.5 us for a 16x clock prescaler), so it is okay to have a conversion time longer than the probe on time.</ins> The change is slowed by the low-pass filter show in http://localhost/ngword/?p=91.

Total conversion time is about 175 us - not fast enough for 10 kHz operation, but 5 kHz works. There might even be a little time left for serial communication with a host PC for accepting commands and sending data and/or for processing hardware controls and display.




Interfacing with MCP4725 DAC
============================

### Intro

We have the [breakout board from SparkFun](http://www.sparkfun.com/commerce/product_info.php?products_id=8736) for the MCP4725 12-bit DAC. It is unipolar with full range from 0V to supply (5V), meaning a LSB voltage step of 1.22 mV. Communication is via the serial I<sup>2</sup>C interface, or two-wire interface (TWI) in Atmel language. Nominal data transfer speed is 100kbps, but this can be increased to [400kbps](#400kbps). There is a lot of overhead in the I<sup>2</sup>C protocol, so in practice we end up with an 8.5kHz output rate.


### I<sup>2</sup>C signal sequence

We want to communicate with the DAC as a slave, the Arduino as master. The two-wire interface consists of the clock SCL and the data line SDA, as well as GND and VCC. The SCL and SDA lines must be pulled-up to VCC. This is done on the SparkFun board by a 10k resistor for each line.

From MCP4725 data sheet p. 18:
<!--
[caption id="attachment_108" align="no-align" width="641" caption="I2C write sequence"]<a href="http://localhost/ngword/wp-content/uploads/2010/09/I2C-write-sequence.jpg"><img src="http://localhost/ngword/wp-content/uploads/2010/09/I2C-write-sequence.jpg" alt="" title="I2C write sequence" width="641" height="781" class="size-full wp-image-108" /></a>[/caption] -->

![I2C write sequence](I2C-write-sequence.jpg)

The START bit followed by the address byte initializes communication. Device code for the MCP4725 is 1100, and the 3-bit address is hard-coded to 000. We want to write to the DAC, so the address byte should always be 11000000 (0xC0).

The ACK bit is send automatically by the slave.

The first 4 bits of the 2nd byte should be 0000. The first 00 means 'fast mode', i.e. we are not setting the state of the built-in EEPROM, and the second 00 means we don't want to power down the DAC.

The remaining 12 bits are separated by another ACK bit and finished with a STOP bit. It is also possible to continue transmission of 2nd and 3rd byte until the AVR's buffer is full. We will probably not need that for this project.

##### Clock signal
In effect, the clock signal SCL looks like this:

1. Long HIGH, ~40-60 us, until the START signal.
1. Short LOW.
1. 9 HIGH/LOW switchings, 10 us spacing by default (100kbps).
1. 2.-3. repeated 2 or more times.
1. Back to HIGH with the STOP signal.

### Arduino implementation

Arduino unfortunately uses two analog inputs for I<sup>2</sup>C: A4 for SDA and A5 for SCL. That means only 4 AIs left on the standard Arduino.

In software, the I<sup>2</sup>C interface is implemented in Arduino in the Wire library. The following code carries out a single DA conversion per loop, each time increasing the data value by one. The update rate is quite precisely 3kHz. 

The important part is in the `write_dac()` function: `beginTransmission(address)` sends the START bit and address byte; `send(data)` sends one byte of data; `endTransmission()` sends the STOP bit. I believe that the whole sequence is kept in the buffer until the `endTranssision()` call, after which everything is flushed on the bus.

<pre lang="c" line="1">
    #include <Wire.h>
    
    #define DAC_WRITE (0xC << 3 | 0x0)  // device code 1100 + address 000 + write bit
    #define DAC_READ (0xC << 3 | 0x1) // device code 1100 + address 000 + read bit
    #define DAC_MODE (0x0 << 4) // fast mode 00 + no power down 00
    
    int val = 0;
    
    void write_dac(int data) {
      Wire.beginTransmission(DAC_WRITE);
      Wire.send(DAC_MODE | data >> 8);
      Wire.send(0xFF & data);
      Wire.endTransmission();
    }
    
    void setup() {
      Wire.begin();
    }
    
    void loop() {
      if (val == 4096) {
        val = 0;
      }
      write_dac(val);
       
      val++;
    }
</pre>

Here is the very first prototype on which the above code was run:

<!-- <a href="http://localhost/ngword/wp-content/uploads/2010/09/2010-09-13-19.05.45-half.jpg"><img src="http://localhost/ngword/wp-content/uploads/2010/09/2010-09-13-19.05.45-half-300x168.jpg" alt="" title="basic test of DAC" width="300" height="168" class="aligncenter size-medium wp-image-96" /></a> -->

[![Basic test of DAC](2010-09-13-19.05.45-half-300x168.jpg)](2010-09-13-19.05.45-half.jpg)

### Further hacks

#### Boosting speed to 400kbps <a name="400kbps"></a>

The I<sup>2</sup>C protocol is capable of running up to 400kbps (actually there's also a high-speed 3.4Mbps mode - maybe I can look into that another time). To get to this speed, we need to do a few software and hardware hacks.

In software, we should change the value of the bit rate register, TWBR:

    TWBR = 12;

following a formula from the ATmega328P manual, p. 222:
$\textrm{SCL frequency} = \frac{\textrm{CPU clock frequency}}{16 + 2 \times \textrm{TWBR} \times \textrm{PrescalerValue}}$

CPU clock frequency is 16 MHz, PrescalerValue is set in Wire to 1, so we need TWBR = 12 to obtain 400 kbps.

In reality, we only obtain 276 kbps transfer rate. To fix this we have to lower the pull-up resistance on the bus to give a lower time constant. I found that a 3.3k resistor in parallel with the built-in 10k (for a total 2.4k) is just enough to be able to reach 400kbps exactly, but this may depend on wire length. Note that from ATmega's specs the resistance should be at least 1.5k. 


#### Limiting spikes and transients

The analog output signal is somewhat spiky and noisy. To limit the size of the spikes and transients fairly well, I inserted a 12k/1nF low-pass filter in the output. This seems to be a good cut-off frequency, but we may still need more noise suppression. Practice will tell.

Here is the device with added pull-up resistors and low-pass filter:

<!-- </a><a href="http://localhost/ngword/wp-content/uploads/2010/09/2010-09-14-20.29.03.jpg"><img src="http://localhost/ngword/wp-content/uploads/2010/09/2010-09-14-20.29.03-300x225.jpg" alt="" title="Arduino with modified DAC" width="300" height="225" class="aligncenter size-medium wp-image-132" /></a> -->

[![Arduino with modified DAC](2010-09-14-20.29.03-300x225.jpg)](2010-09-14-20.29.03.jpg)





Arduino resources
=================

Official sites
--------------
* [Arduino foundations](http://arduino.cc/en/Tutorial/Foundations)

Blog and forum posts
--------------------
* [About I2C, Keith Neufeld](http://www.neufeld.newton.ks.us/electronics/?p=241)
* [SparkFun thumb joystick with breakout board analysis](http://tronixstuff.wordpress.com/2010/05/21/part-review-sparkfunlbe-thumb-joystick/)

Manufacturers and distributors
------------------------------
* [SparkFun - lots of shields, breakout boards and other components](http://www.sparkfun.com/commerce/categories.php)
* [Switch Science, Japan distributor of SparkFun products](http://www.switch-science.com/)