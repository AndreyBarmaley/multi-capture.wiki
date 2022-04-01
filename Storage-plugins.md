### storage_file
json config:  
```
"type": "storage_file",
"debug": true,
"signals": [ "mouse:click", "takeSnapshot" ],
"overwrite": false,
"format:description": "strftime",
"format": "/var/tmp/%Y%m%d_%H%M%S.png"
```

description:  
this plugin saves the image. service words also work for formatting: ${uid}, ${pid}, ${user}, ${home}, ${label}.

### storage_vnc
json config:  
```
"type": "storage_vnc",
"signals":  [ "tick:1" ],
"debug": false,
"port": 5905,
"noauth": false,
"password": "remotepass",
"#passfile": ""
```

description:  
this plugin streamed to vnc.

### storage_script
json config:  
```
"type": "storage_script",
"debug": false,
"signals": [ ],
"exec": "/path/to/script-store.sh",
"image": "/path/to/capture-store.ppm"
```

description:  
this plugin saves the image and runs the script with the parameter as image file.