**Client** (To open tensorboard logs from Dropbox):

If you havent installed Dropbox yet, on Ubuntu you can run
 - `sudo apt-get install nautilus-dropbox`
 - Login with Dropbox account linked to Hanabi folder:
 - `dropbox start -i` [to install the daemon if necessary]
 - `cd ~/Dropbox/Hanabi\ Reinforcement\ Learning/tensorboards/Sascha/ppo/GPU/`

and run tensorboard from inside dropbox:
 - `tensorboard --logdir '~/Dropbox/Hanabi\ Reinforcement\ Learning/tensorboards/Sascha/ppo/GPU/' --port 2223`

or equivalently 
 - `tensorboard --logdir . --port 2223` from within the directory with the tfevent file
***

**Server** (Synchronize running training logs with Dropbox):

 _**either**_ (No Dropbox client required) [Dropbox-Uploader](https://github.com/andreafabrizi/Dropbox-Uploader) from andreafabrizi:

Install:

  * `git clone https://github.com/andreafabrizi/Dropbox-Uploader.git`
  * `cd Dropbox-Uploader`
  * give execution permission: `chmod +x dropbox_uploader.sh`
  * execute (will configure on first run): `./dropbox_uploader.sh`

Synchronize tfevent files via:
  * `./dropbox_uploader.sh upload <LOCAL_FILE/DIR> <REMOTE_FILE/DIR>`
  * periodically every 60 seconds using watch: `watch -n 60 ./dropbox_uploader.sh upload <LOCAL_FILE/DIR> <REMOTE_FILE/DIR>`

[Note that tensorboard only requires the events.out.tfevents.<XYZ>  file stored in train/]

Example: `./dropbox_uploader.sh upload '/home/hellovertex/Documents/hanabi_training/tensorboard/ppo/CPU/train/events.out.tfevents.1569761782.hellovertex-XPS-15-9550.13756.4.v2' '/Hanabi Reinforcement Learning/tensorboards/Sascha/ppo/CPU/'`

_**or**_, if you have Dropbox installed you can use watch + rsync:
  * e.g. `watch -n 5 rsync -avu --delete "/TRAINPATH/*tfevents*" "DROPBOXPATH"`