# 4-bit RGB LED
## Introduction
RGB LED Module is composed of four full-color WS2812 RGB LED.Color LED module
with four full-color highlight RGB LED WS2812 design completed. WS2812 is a set of control
circuit and light-emitting circuit in one of the intelligent external control LED light source,
through the single-chip control, can control each RGB LED. By mixing different proportions of
red, green and blue tricolor colors can adjust the brightness and produce any color. The module
features an anti-plug-in PH2.0 plug-in block, which can be connected directly to the Arduino
expansion board via a dedicated 3P sensor cable. The module also adds two M3 mounting holes
for easy installation. After connecting the circuit correctly, you can use the module to emit colored
light.
## Specifications
* Supply voltage: DC3.3 - 5V
* Color display: 16777216 color of the whole color display
* Dimming: 256 brightness adjustment
* Scanning frequency: > = 400Hz / s
* Data transfer rate: 800Kbps
* Serial concatenation: <5M, no external circuit is required
* Installation aperture: 3MM
* Hole spacing: 15MM
* Module size: 28 * 21 * 7.3MM (L * W * H)
* Module weight: 2.6g
## Example
`#include <Adafruit_NeoPixel.h>
#define Red Color(255,0,0)
#define Green Color(0,255,0)
#define Blue Color(0,0,255)
#define PIN 5
#define NUMPIXELS 4
// Parameter 1 = number of pixels in strip
// Parameter 2 = pin number (most are valid)
// Parameter 3 = pixel type flags, add together as needed:
// NEO_KHZ800 800 KHz bitstream (most NeoPixel products w/WS2812 LEDs)
// NEO_KHZ400 400 KHz (classic 'v1' (not v2) FLORA pixels, WS2811 drivers)
// NEO_GRB Pixels are wired for GRB bitstream (most NeoPixel products)
// NEO_RGB Pixels are wired for RGB bitstream (v1 FLORA pixels, not v2)
Adafruit_NeoPixel pixels = Adafruit_NeoPixel(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);
int delayval = 500; // delay for half a second
void setup() {
// This is for Trinket 5V 16MHz, you can remove these three lines if you are not using a Trinket
#if defined (__AVR_ATtiny85__)
if (F_CPU == 16000000) clock_prescale_set(clock_div_1);
#endif
// End of trinket special code
pixels.begin(); // This initializes the NeoPixel library.
pixels.show();
}
void loop() {
lightLED(pixels.Red); //Order lit the red light
lightLED(pixels.Green); //Order lit the green light
lightLED(pixels.Blue); //Order lit the blue light
}
void lightLED(uint32_t c) {
// For a set of NeoPixels the first NeoPixel is 0, second is 1, all the way up to the count of pixels minus
one.
for (int i = 0; i < NUMPIXELS; i++) {
// pixels.Color takes RGB values, from 0,0,0 up to 255,255,255
pixels.setPixelColor(i, c); // Moderately bright green color.
pixels.show(); // This sends the updated pixel color to the hardware.
delay(delayval); // Delay for a period of time (in milliseconds).
}
}`