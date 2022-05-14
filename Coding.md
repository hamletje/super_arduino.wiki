# Where it starts
* We retrieve the header files of the Liquid Crystal Display and Pitches for the sound.
* The pins for the LCD are set as well as the piezo buzzer, jump button, and duck button.
* The pitches for each action as well as their duration are set.
* Jump length on-screen and tick speed are set.

![image](https://user-images.githubusercontent.com/98726670/168439324-0bd1cfe7-d10b-498e-8267-e3fccd555c18.png)

# Drawing Characters

* We create the shapes of the stick figure (standing/jumping/ducking), Wall, and birds by mapping them out on the LCD screen.
* Up to eight characters of 5x8 pixels are supported (numbered 0 to 7). The appearance of each custom character is specified by an array of eight bytes, one for each row. The five least significant bits of each byte determine the pixels in that row.

![image](https://user-images.githubusercontent.com/98726670/168439367-40afd5e6-9c2d-415d-aaa4-8e7d2410cc47.png)

![image](https://user-images.githubusercontent.com/98726670/168439388-f5a96ccc-d201-421a-9e89-8f8f5eb84ea9.png)


# Setup
* Input and output pins are set up
* We implement the jumping and ducking functions as interrupts for more efficient loop execution.
* LCD glyphs to be used in the game are set up

![image](https://user-images.githubusercontent.com/98726670/168439425-284eb9f5-39f1-4e3b-93eb-ca4095eb3eca.png)


# Functions
* First we generate an obstacle with the function "drawSprite". A sprite, in coding, is a two-dimensional image or animated image that plays a specific role, often independently manipulated, within a larger image environment.
* Displays one of the obstacles on screen and ensures that there is enough clearance between obstacles to give the player a fair chance to pass through them.

![image](https://user-images.githubusercontent.com/98726670/168440090-6f197ade-6814-4086-b031-332838edae3b.png)

* The score is displayed at the top of the screen
* The bottom says "Jump to Continue" and waits for an impulse from the button to reset and proceed.

![image](https://user-images.githubusercontent.com/98726670/168440098-8d888da0-664c-4349-bfe5-b411f23aab65.png)


* We check whether any button is pressed, the corresponding function is called which influences the character to jump/duck and the sound is implemented on the buzzer.

![image](https://user-images.githubusercontent.com/98726670/168430987-3a35c352-4781-4d26-846b-09cc7639544e.png)

# Main Loop
* Here we check the state of the player
* Generate an obstacle pseudo-randomly and gradually cause them to move left on the screen by subtracting from the set position variables.
* If the obstacle is cleared (hill has passed character position and character is down from jump/ up from ducking), we increase the score by 1.
* The jump phase and game speed increase after each loop

![image](https://user-images.githubusercontent.com/98726670/168440120-6e5defe3-74ee-4f37-b5fc-855c8a237007.png)

![image](https://user-images.githubusercontent.com/98726670/168440138-85dfe56b-8a8a-447f-aa11-813b4a9425bc.png)
