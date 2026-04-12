# Magic-Wand-V6
<img width="50" height="80" src="3d_image_handle_v1.png"></img>

ESPHome device to control Home Assistant devices via Voice Assistant
Concept:
Create a hand held device that responds to Voice Commands and respond with speech or sounds on the speaker.
This was initially developed for a grandson as a unquie and special toy to impress his friends and family.

There are a lot of parts to this and will change from time to time as the design and model evolve and improved.

Parts Used:
- Home Assistant Installation - this handles the voice engine and all the controllable parts like lights, fans, A/C etc.
- ESPHome a docker on the Home Assistant installation.
- ESP Device namely ESP32 S3 Super Mini (re-designing to use a ESP32 S3 1U N8R8 module).
- Microphone - INMP441 I2S.
- Speaker Amplifier MAX98357A I2S.
- Voltage Regulators.
- 18650 Battery to power the circuit.
- 18650 Battery Charger, Charges from a 5 Volt DC 2A power supply.
- 3D Printed handle and wand.

There will be attached the 3D Step files in a seperate folder as they are completed and proven they are reliable.

This project has other uses such as being able to walk around the house and controlling the smart devices
via voice commands. 
It does not use Home Assistant wake words as the microphone would be live all the time and therefore drain the battery.
To reduce that battery drain the touch sensitive button is used to trigger the voice assistant and act on the command.
