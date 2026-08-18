## User Manual
<img width="548" height="366" alt="Imitate as of January 16th, 2025" src="https://github.com/user-attachments/assets/2ab0ba86-bd81-46e0-8cac-ab98bda146d0" />


## Action Section

<img width="548" height="366" alt="Imitate Actions Section" src="https://github.com/user-attachments/assets/38e48e2b-095b-4bf8-bcbf-875a03e501c0" />

#### Start Recording
Press the `Record` button to start recording inputs.

#### End Recording
To stop recording, press the `Stop` button in the same place as the `Record` button to stop the recording. Which saves the path to memory for use.

#### Play Recording
Press the `Play` button to play the recording in memory.

#### Copy Recording
Once a recording is in memory, the recording is then presented on the entry box which can be copied using the `Copy Actions` button

#### Replay Recording
Using the entry box next to the `Replay` button, you can input a recording compatibile to Imitate and plays the recording and saves the recording to memory.

#### Mouse Refocus
Press the `Focus` button next to the entry box to set the location where your mouse will click to refocus to a different application. The location of the next click after clicking the `Focus` button will be the location saved where the location will appear on the Operation Terminal where the mouse location will then be used for refocusing when `play` is pressed.

#### Operation Terminal
Contains all actions done within the actions section such as
- Key Pressses
- Mouse Inputs

## Function Section

<img width="592" height="410" alt="Imitate Function Section" src="https://github.com/user-attachments/assets/d4fb9507-cac5-40d5-b3df-4d8649d42334" />

#### Function Name Input
Using the entry box called `Function Name`, you can input a name for the function to be created. NOTE: *Imitate will remove special characters to adhere to arduino syntax.*

#### Custom Functionality Creation
Press the `Add` button to add custom functionality to a key when read by giving a key to the first smaller box then whatever code you desire for the second longer box.

#### Remove Custom Functionality
By selecting a letter from the list in the combo box and pressing the `Remove` button, the letter and its functionality will be removed.

#### Drive Train Input
To select a drive train, select a drive train in the combo box. NOTE: *A drive train is required to sucessfully create a function*

#### Create Function
When the `Generate Function </>` button is pressed, Imitate translates the recording in memory into executable code for Arduino. NOTE: *A drive train is required and if the name entry box is left blank the name will default to "myPath"*

#### Copy Function
When a function has been created, pressing the `Copy Function` button will copy the function inside the text box next to it into your clipboard.

#### Function Output
Contains all actions done within the functions section such as displaying created functions

## Data Section

<img width="592" height="410" alt="Imitate Save Section" src="https://github.com/user-attachments/assets/76df3d26-caff-445c-a5d9-1cd83dbea64c" />

#### Save Recording
Press the `Save` button to prompt a save dialog to save the path in memory to a .txt file. NOTE: **Imitate will only save the path, not the application refocus mouse location**

#### Load Recording
Press the `Load` button to prompt a load dialog to load in a .txt file into memory. NOTE: *Imitate will reject invalid files.*

#### Save Custom Recording
Pressing the `Save` button next to the entry box will save the recording to a .txt file.

#### Save Terminal
Contains all actions done within the actions section such as successful saves or loads

## Settings

<img width="592" height="410" alt="Imtate Setting Section" src="https://github.com/user-attachments/assets/6b77921f-5e75-4887-afc0-b10ff6a72589" />

#### Theme Selector
Select the desired theme `Dropdown` box in settings