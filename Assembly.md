# Getting your Peeqo up and running

0. [Unboxing](#step-0-unboxing)
1. [Pre-Assembly Setup](#step-1-pre-assembly-setup)
2. [Assemble Peeqo](#step-2-assemble-peeqo)
3. [Post Assembly Setup](#step-3-post-assembly-setup)

# Step 0: Unboxing

[![IMAGE ALT TEXT](http://img.youtube.com/vi/bxs5D1jEqhg/0.jpg)](http://www.youtube.com/watch?v=bxs5D1jEqhg "Step 0: Unboxing Peeqo")<br/>
*Click on the image above to view the video*

# Step 1: Pre-Assembly Setup

1. Download Peeqo Image <a href="https://drive.google.com/file/d/1FCyEI76DlH72MTe-Vxs9MDomqwWjWkvm/view?usp=sharing">here</a> (~16GB)
2. Download Etcher <a href="https://www.balena.io/etcher/">https://www.balena.io/etcher/</a>
3. Insert included micro SD card into your computer (minimum 16GB)
4. Launch BalenaEtcher
5. Select `peeqo.dmg` from your computer
6. Flash to micro SD card using BalenaEtcher

# Step 2: Assemble Peeqo

Click on each image to view the video of that step

1. **Preparing the Base**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/asGtzArevEk/0.jpg)](http://www.youtube.com/watch?v=asGtzArevEk "Step 1: Prepaing the base")

2. **Attaching the cloth to the base**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/Mm2ejSR9dUY/0.jpg)](http://www.youtube.com/watch?v=Mm2ejSR9dUY "Step 2: Attaching the cloth to the base")

3. **Adding the circuit to the base**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/3Y6i05UG2zY/0.jpg)](http://www.youtube.com/watch?v=3Y6i05UG2zY "Step 3: Adding the circuit to the base")

4. **Preparing the Servos**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/cbPJ9k9ZpDo/0.jpg)](http://www.youtube.com/watch?v=cbPJ9k9ZpDo "Step 4: Preparing the Servos")

5. **Attaching servo brackets to the base**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/AuUl0MYjhFw/0.jpg)](http://www.youtube.com/watch?v=AuUl0MYjhFw "Step 5: Attaching servo brackets to the base")

6. **Attaching the servos to the base**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/mwGkEYVryPc/0.jpg)](http://www.youtube.com/watch?v=mwGkEYVryPc "Step 6: Attaching the servos to the base")

7. **Attaching the servo arms**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/IWbyZ7jbW6c/0.jpg)](http://www.youtube.com/watch?v=IWbyZ7jbW6c "Step 7: Attaching the servo arms")

8. **Assembling the top platform**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/OJdUkayb2uI/0.jpg)](http://www.youtube.com/watch?v=OJdUkayb2uI "Step 8: Assembling the top platform")

9. **Attaching speakers to the top platform**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/zbHdHHfPsiI/0.jpg)](http://www.youtube.com/watch?v=zbHdHHfPsiI "Step 9: Attaching speakers to the top platform")

10. **Attaching top platform to the base**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/HuqUfwA85-E/0.jpg)](http://www.youtube.com/watch?v=HuqUfwA85-E "Step 10: Attaching top platform to the base")

11. **Completing the cloth covering**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/F4QKWjhrmWI/0.jpg)](http://www.youtube.com/watch?v=F4QKWjhrmWI "Step 11: Completing the cloth covering")

12. **Attaching the bottom half of the head**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/Us1dXoi2-Cs/0.jpg)](http://www.youtube.com/watch?v=Us1dXoi2-Cs "Step 12: Attaching the bottom half of the head")

13. **Assembling the circuit**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/FlEGf52reFM/0.jpg)](http://www.youtube.com/watch?v=FlEGf52reFM "Step 13: Assembling the circuit")

14. **Placing the circuit in the head**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/yE4vAcCPYdE/0.jpg)](http://www.youtube.com/watch?v=yE4vAcCPYdE "Step 14: Placing the circuit in the head")

15. **Adding the top half of the head**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/_rUKeINSQF4/0.jpg)](http://www.youtube.com/watch?v=_rUKeINSQF4 "Step 15: Adding the top half of the head")

16. **Adding the LED ring**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/JScpXW7UROM/0.jpg)](http://www.youtube.com/watch?v=JScpXW7UROM "Step 16: Adding the LED ring")

17. **Assembling the top head and button**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/3Z_xmYk2b14/0.jpg)](http://www.youtube.com/watch?v=3Z_xmYk2b14 "Step 17: Assembling the top head and button")

18. **Completing the build**<br/>
[![IMAGE ALT TEXT](http://img.youtube.com/vi/dAsTdcBwADM/0.jpg)](http://www.youtube.com/watch?v=dAsTdcBwADM "Step 18: Completing the build")

# Step 3: Post Assembly Setup

1. **Plug in 12V DC adapter and power up Peeqo**
2. **Connect to Peeqo network:**
  * From your computer, search for 'Peeqo' wifi network
  * Connect to this network
  * This network might take a few minutes to show up
3. **Complete Initial Setup from your computer:**
  * Copy over wakeword file named “Peeqo.pmdl”
    * `scp path/to/file/on/your/computer/Peeqo.pmdl pi@192.168.1.1:~/peeqo/electron/app/config/`
    * When prompted, enter password: `peeqo`
  * Copy over dialogflow key file:
    * `scp path/to/file/on/your/computer/dialogflow.json pi@192.168.1.1:~/peeqo/electron/app/config/`
    * When prompted, enter password: `peeqo`
4. **Complete setup on Peeqo:**
  * SSH into Peeqo:
    * `ssh -lpi 192.168.1.1`
    * Enter password: `peeqo`
  * Duplicate `config-dev.js` file to `config.js`
    * `cp /peeqo/electron/app/config/config-dev.js /peeqo/electron/app/config/config.js`
  * Edit `config.js` file in `~/peeqo/electron/app/config/`
    * `nano ~/peeqo/electron/app/config/config.js`
    * Enter/edit dialogflow Project id in `speech.projectId`
    * Enter/edit dialogflow key file name in `speech.dialogflowKey`. It should be <filename>.json
    * Enter openweather api key in `openweather.key`
    * Edit `openweather.city` to your city
    * Edit spotify keys if required
  * Setup wifi:
    * `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`
    * Add in your wifi network SSID 
    * Add in your wifi network password
  * Replace Peeqo adhoc network with wifi network
    * `sudo cp /etc/network/interfaces-wifi /etc/network/interfaces`
5. **Start app on startup:**
  * `sudo nano /etc/xdg/lxsession/LXDE-pi/autostart`
    * Add the following to end of file:
      * `@/home/pi/peeqo/scripts/launch.sh`

6. **Reboot peeqo:**
  * `sudo reboot -h now`

