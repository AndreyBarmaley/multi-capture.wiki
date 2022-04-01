### capture_ffmpeg
json config:  
```
"type": "capture_ffmpeg",
"debug": false,
"device": "/dev/video0",
"format": "video4linux2",
"video4linux2:size": [640, 480],
"video4linux2:standard": "PAL",
"video4linux2:input": "s-video",
"tick": 30,
"scale": true
```

description:  
this plugin is used to get images via the ffmpeg API.

### capture_ffmpeg (rtsp version)
json config:  
```
"type": "capture_ffmpeg",
"debug": true,
"device": "rtsp://kkm-videocam:554/live1.sdp",
"format": "rtsp",
"init:timeout": 5000,
"tick": 300,
"scale": true
```

### capture_fireware
json config:  
```
"type": "capture_fireware",
"debug": true,
"guid": "auto",
"tick": 30,
"scale": true
```

description:  
this plugin is used to get images from fireware stream.

### capture_flycap
json config:  
```
"type": "capture_flycap",
"debug": false,
"tick": 50,
"device": 0,
"scale": true
```

description:  
this plugin is used to get images from FlyCaplture API.

### capture_decklink
json config:  
```
"type": "capture_decklink",
"debug": false,
"tick": 50,
"device": 0,
"connection": "hdmi",
"scale": true
```

description:  
this plugin is used to get images from DeckLink API.

### capture_vnc
json config:  
```
"type": "capture_vnc",
"debug": false,
"host": "remotehost",
"port": 5905,
"password": "remotepass",
"init:timeout": 5000,
"scale": true
```

description:  
this plugin is used to get remote vnc screen.

### capture_image
json config:  
```
"type": "capture_image",
"debug": false,
"image": "/var/tmp/image.png",
"tick": 3000,
"static": false,
"lock": "/var/tmp/image.lock",
"scale": true
```

description:  
this plugin is used to get images from the local storage.

### capture_script
json config:  
```
"type": "capture_script",
"debug": false,
"exec": "/var/tmp/capture-get.sh",
"tick": 3000,
"scale": true
```

description:  
this plugin is used to get images from external script.
the script should return the path to the image file.
