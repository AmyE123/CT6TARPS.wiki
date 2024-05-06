# Design Overview 
Understand and engage with hardware functionalities of the NDS.
Specifically focusing on creating a rhythm game with tooling for users to create their own custom rhythm game for NDS.
The software will be designed to communicate directly with the hardware, using assembly language.
# Requirements
## Functional Requirements
* **Display Output:** The software must display visual content on either one or both NDS screen(s)
* **Audio Playback:** The software must play audio through the device’s speakers.
* **User Interaction (Stretch Goal):** Respond to user inputs (e.g., button presses or touchscreen interaction) by altering the visual output.
* **Rhythm Game Mechanics (Further Stretch Goal):** Make a simple rhythm game with functionalities like matching inputs to audio cues.
## Non-Functional Requirements
* **Responsiveness:** Immediate feedback to user inputs.
* **Compatibility:** Runs well on the NDS and NDS Lite hardware, as well as on an emulator.
* **Scalability:** Code architecture should be made in a scalable way so stuff can be added without significant restructuring.
* **User Experience:** Users should be able to interact with tools in some way.
# Screen Designs, Flow & Storyboards
## Graphics, Audio & Input Screen Designs
![SoftwareDesign drawio (11)](https://github.com/AmyE123/CT6TARPS/assets/55834601/37850681-479a-4028-9039-ca3eae781a1b)
![SoftwareDesign drawio (7)](https://github.com/AmyE123/CT6TARPS/assets/55834601/adbb6bfd-3610-4b35-87ee-7ae41a2fdb72)
## Gameplay Loop Designs
![SoftwareDesign drawio (8)](https://github.com/AmyE123/CT6TARPS/assets/55834601/06f35bca-b07f-4748-90dc-fa3083932568)
## Tool Loop Design
![SoftwareDesign drawio (9)](https://github.com/AmyE123/CT6TARPS/assets/55834601/4f0c3c45-a097-43cb-9871-d1bc4cb2f413)
## Software Design Plans
![SoftwareDesign drawio (10)](https://github.com/AmyE123/CT6TARPS/assets/55834601/2ea001eb-bb44-4de5-b0d1-4f216e498b8d)