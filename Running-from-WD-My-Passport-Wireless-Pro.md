The instruction and part of the WD-related stuff was peeped from [[https://github.com/learningequality/kolibri-wd-my-passport-wireless]].

## Building Python

There is a Dockerfile provided, which can be used for building:
```
cd wd-mypassport-wireless-pro
docker build . -t wdmp-python
docker run --rm wdmp-python cat /buildroot/python-minimal.zip > python-minimal.zip
```

Or, you can just use the pre-built copy of python-minimal.zip [[from releases of this repository|https://github.com/andrey-yantsen/plexiglas/releases/tag/wd-python-2.7.12-1]], you should place it in `wd-mypassport-wireless-pro` folder.

## Installation to the device

* Connect to the wifi hotspot for your drive (and stay connected to it for the duration of the following steps).

* Load the device's admin interface at http://192.168.60.1, and go to Wi-Fi, selecting and connecting to a wireless network with Internet in the righthand box (the drive will need to be connected to the Internet in order to download all additional requirements)

* Now, in the same interface, go to Admin -> Access -> SSH, and turn the switch from Off to On, and then confirm the prompts (choosing a password)

* It'll make things easier if you use [`ssh-copy-id`](https://www.ssh.com/ssh/copy-id) to add your SSH key to the device, so you won't need to repeatedly enter your password (i.e. run something like `ssh-copy-id -i ~/.ssh/id_rsa.pub root@192.168.60.1`)

* Configure required options in files `wd-mypassport-wireless-pro/install.sh` and `wd-mypassport-wireless-pro/plexiglas.service`, the defaults are following:

    * device name `MyPassport Wireless Pro`
    * sync data path is `/DataVolume/PlexSync`
    * disk usage limit is 30%
    * bandwidth limit 3MB/s
    * passwords stored insecurely
    * the script runs in "loop" mode
    * all missing media would be marked as watched
    * partial downloads are resumed
    * log saved to `/DataVolume/PlexSync/plexiglas.log`

* Run `wd-mypassport-wireless-pro/install.sh` to install Python and Plexiglas onto the drive. This will take some time. After the installation the app will automatically start.

# Afterlife

If you'd like to improve your battery life, do not forget to disable the script when you don't need to be in-sync (e.g. when you'll be using your drive on a plane):

```
ssh root@mypassport.local 'systemctl stop plexiglas.service && systemctl disable plexiglas.service'
```