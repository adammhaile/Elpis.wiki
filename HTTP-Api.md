So, to use the HTTP Api to control Elpis, you have to:
- on running Elpis the first time (for now only the version from master branch, no release has been released with this function yet), accept the request of running Elpis as Administrator. With this, Elpis registers a HTTP listener on your system;
- get your IP (Wifi card IP);
- add to your IP the default Elpis port 8080, so it looks like this: http://192.168.1.12:8080/. This will be named as "address".
- now, to control Elpis (music have to be playing for this), copy your address to a browser and add one of the next commands: play, pause, next, like or dislike. So it will look like this: http://192.168.1.12:8080/pause . After that, press Enter and see the magic!


That's it.
