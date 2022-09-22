### Do hardware stuff
Boot the pi (maybe in the IO board)

Hook ethernet up to the competition laptop

Zap robot

### Zoom zoom motors spin
Run
```
cd rov/rov-vision-22
```
```
run_gui.py --cameras test-streams.json
```

The GUI should open. Press `Arm` and then control the ROV with the keyboard.

### Check ethernet connection (if things break)
On the competition laptop, open terminal (`ctrl`+`alt`+`t`) and run
```
. pi_ip.sh
```
or if that doesn't work for some reason
```
ssh pi@192.168.2.2
```
You should be prompted to login. Username: `pi`, password: `raspberry`.

If you have a good connection, you should successfully log in.

To get out of your ssh and do things on the competition laptop (e.g. run the GUI): `ctrl`+`c` might work, otherwise just close the terminal and open another.