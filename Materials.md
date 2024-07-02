These are recommendations on what parts to buy for the video recording setup described in this wiki. Several of these parts and collections of parts can be purchased from different vendors, and certain parts can be substituted for other compatible parts.

This list was last updated on 2024-07-02.

## Basic Raspberry Pi Components

#### Raspberry Pi Zero 2 W

Either:
* [Vilros Raspberry Pi Zero 2 W Basic Starter Kit](https://vilros.com/products/vilros-raspberry-pi-zero-2-w-basic-starter-kit)

Or: 
* [Raspberry Pi Zero 2 W](https://vilros.com/products/raspberry-pi-zero-2-w)
* [Vilros 2.5A Micro USB Power Supply with On/Off Switch for Raspberry Pi](https://vilros.com/products/2-5a-micro-usb-power-supply-on-off-switch)
    * Any micro-USB power supply rated for DC 5.0 V and at least 2.5 A will work.
* Raspberry Pi Zero 2 W-compatible case (e.g., [official case](https://vilros.com/products/official-raspberry-pi-zero-w-case)).

#### Raspberry Pi 4

*The 1 GB RAM version is sufficient for video recording.*

Either:
* [Vilros Raspberry Pi 4 Basic Starter Kit](https://vilros.com/products/vilros-raspberry-pi-4-basic-starter-kit-with-fan-cooled-heavy-duty-aluminum-alloy-case)

Or: 
* [Raspberry Pi 4 Model B](https://vilros.com/products/raspberry-pi-4-model-b-1)
* [Official Raspberry Pi 4 Power Supply](https://vilros.com/products/official-raspberry-pi-foundation-power-supply-for-raspberry-pi-4-us-white-ul)
    * Any USB-C power supply rated for DC 5.0 V or 5.1 V and at least 3.0 A will work.
* Raspberry Pi 4-compatible case (e.g., [clear case](https://vilros.com/products/vilros-raspberry-pi-4-compatible-clear-transparent-case-with-built-in-fan)).
* Recommended, [heatsink set](https://vilros.com/products/vilros-heatsink-set-for-raspberry-pi-4)

## Micro SD Card

* [SanDisk 32 GB Ultra](https://www.amazon.com/SanDisk-Ultra-microSDHC-Memory-Adapter/dp/B08GY9NYRM/ref=asc_df_B08GY9NYRM/?tag=hyprod-20&linkCode=df0&hvadid=692875362841&hvpos=&hvnetw=g&hvrand=11823200232431637617&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9017541&hvtargid=pla-2281435177178&mcid=782910132afc39cc971b60dc7595b486&hvocijid=11823200232431637617-B08GY9NYRM-&hvexpln=73&gad_source=1&th=1)
    * Generally, any micro SD card with 8 GB or more storage capacity will work, but if users are planning to store several GB of video files at a time on the Pi, a larger size is recommended. Using the scripts in this repository, 1 hour of video is approximately 1 GB.
* [Micro SD card to USB Adapter](https://vilros.com/products/micro-sd-to-usb-adapter)

## Camera Components

* [Official Raspberry Pi Camera Module V2](https://vilros.com/products/products-raspberry-pi-camera-module-v2)
    * Any Raspberry Pi-compatible camera will work, but later versions offer better quality image capture and focus options. However, the Raspberry Pi Camera Module 3 may not fit certain cases which are otherwise camera compatible.
    * There are also NoIR versions of certain camera modules, which allow for filming in low light conditions when used alongside an infrared light source.
* Camera cable, if the length or type included with the camera module is incompatible.
    * If using a Raspberry Pi Zero 2 W, a mini to standard cable is required (e.g., [120mm version](https://vilros.com/products/mini-to-standard-camera-module-adapter-cable-120mm))
    * Otherwise, the camera cable that comes with most camera modules should work, unless a [shorter or longer](https://www.amazon.com/A1-FFCs-Sample-Raspberry-Camera/dp/B097P6CMV1/ref=sr_1_3?dib=eyJ2IjoiMSJ9.pbo9MlXeGygoNtoLGSjDuk6jEqcVj4-AHKnYt1dtnzlstRj_euUfYTqY1EymJFFFlxVAKffjITnJa2a--NsxuFf80Gl_6Bf55hQGYJzccTl5aoqNQKRJcFGELA2kcJ6LTyQAIXk_Tcbbj3d34Z0keHvHIs14gaLLCVLKKVoCFHjrMKnd4TPqux1fdRB1uZkFR6rGhvFiIwrhjjTkRZ8s95C5kuHwmnA87amlKHRyys0.4TlGKx787tXFIDbBJ4hOhsdY6iZfeY83eACNxqwt4_o&dib_tag=se&keywords=raspberry%2Bpi%2Bcamera%2Bcable&qid=1719953006&sr=8-3&th=1) cable is desired.