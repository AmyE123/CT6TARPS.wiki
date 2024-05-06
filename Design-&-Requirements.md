# Design Overview 
Deeply understand and engage with the low-level hardware functionalities of the NDS.
Specifically focusing on the CPU and audio capabilities.
The software will be designed to communicate directly with the hardware, using assembly language.
# Requirements
## Functional Requirements
* Display Output: The software must display visual content on either one or both NDS screen(s)
* (Stretch Goal) Have 3D display on one screen and 2D display on the other.
* Audio Playback: The software must play audio through the device’s speakers.
* User Interaction (Stretch Goal): Respond to user inputs (e.g., button presses or touchscreen interaction) by altering the audio and/or visual output.
* Rhythm Game Mechanics (Further Stretch Goal): Make a simple rhythm game with functionalities like matching inputs to audio cues.
## Non-Functional Requirements
* Efficiency: The software must efficiently work with the hardware, especially as low-level code is being used and direct CPU communication.
* Responsiveness: Immediate feedback to user inputs.
* Compatibility: Runs well on the NDS and NDS Lite hardware, as well as on an emulator.
* Scalability: Code architecture should be made in a scalable way so stuff can be added without significant restructuring.
# Screen Designs, Flow & Storyboards
## Graphics Screen Designs
![NDSPlan drawio](https://github.com/AmyE123/CT6TARPS/assets/55834601/1535cf8e-3cfb-41fd-9b82-6be646e86599)
## Audio & Input Screen Designs
![NDSPlan drawio (1)](https://github.com/AmyE123/CT6TARPS/assets/55834601/5d750809-9793-4696-b808-8b5f0e0810d2)
## Software Design Plans
![SoftwareDesign drawio (6)](https://github.com/AmyE123/CT6TARPS/assets/55834601/36eb1f4d-c814-404c-b215-8ac9dbd8a958)
_ChatGPT was used to help plan this out._