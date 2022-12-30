# Install Arduino IDE

The Arduino Integrated Development Environment - or Arduino Software (IDE) - contains a text editor for writing code, a message area, a text console, a toolbar with buttons for common functions, and a series of menus. It connects to different boards’ hardware to upload programs and communicate with them.

You need to download and install Arduino IDE you can find it [here](https://www.arduino.cc/en/software) for different O.S.

![Arduino](https://upload.wikimedia.org/wikipedia/commons/8/87/Arduino_Logo.svg)

After installing Arduino IDE you will see the next window.

<img width="1080" alt="Arduino ide" src="https://user-images.githubusercontent.com/40640735/210100132-5d9b45d7-4021-47fe-95e3-3b4e21049b84.png">

## Install WCH Board.

After you have the Arduino IDE, you will have to install the board,
don't worry it is nothing to write home about, here is a quick guide on how to install it:

To add board support for wch, start Arduino and open the Preferences window (**File** > **Preferences**).    

<img width="1080" alt="Arduino IDE preferences" src="https://user-images.githubusercontent.com/40640735/210100236-cb774d3f-4991-4b49-82b9-45a14bfe8cd1.png">

Now copy and paste the following URL into the 'Additional Boards Manager URLs' input field:

link json.

- If there is already an URL from another manufacturer in that field, click the button at the right end of the field. This will open an editing window allowing you to paste the above URL onto a new line.
- Press the "OK" button.
- Open the "Boards Manager" that is in **Tools>Board>Boards Manager**.
- Now write "WCH" (without quotes) in the search bar.
- Click in install, just wait to finish installing, and only close the window. 
