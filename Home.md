Welcome to the piCamera wiki!

For starters I wanted a way to display the video from the Raspberry Pi camera. This actually did work when done on my Raspberry Pi that had been assigned the IP address of 192.168.1.14

In one terminal windows:

netcat -l -p 5000 |mplayer -fps 60 -cache 2048 -

In a second terminal window:

raspivid -t 0 -w 1280 -h 720 -o - |nc 192.168.1.14 5000
