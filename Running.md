### Running
Launch gpuvis binary, select the ```File / Open Trace File``` menu item (or hit ```Ctrl+Shift+O```), then select your trace-cmd trace file.

### Linux command line examples
```
_release/gpuvis traces/amdgpu_trace.zip
_release/gpuvis ~/Downloads/doom+particles.dat
_release/gpuvis ~/Downloads/steamtours_novr.trace
```

### Windows command line
```
build\gpuvis.exe traces\amdgpu_trace.zip
```
### Compressed trace files
Gpuvis will uncompress and open the first file in a zip file. Sample trace file in the gpuvis repository:
```
$ unzip -l traces/amdgpu_trace.zip 
  Length      Date    Time    Name
---------  ---------- -----   ----
  9469952  2017-07-19 13:57   traces_x/amdgpu.dat
```
