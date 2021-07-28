Once you have built a base image, you can customize and run it using the `run.bash` script. This script calls `rocker` to add functionality to the base image for a particular use case. We currently support three use cases:

## Local Development Image
Use this option to build a Docker-based development environment for building and developing VRX, Dave and related repositories. 

This is the default behavior. Simply execute the run.bash script and pass in the name of the base image you built in the previous step. For example, if you built `noetic:latest`, run:
```
./run.bash noetic:latest
```

## Continuous Integration Image
The test images used in our CI checks.

To produce this, use the `-t` option.
```
./run.bash -t noetic:latest
```
Note that this option requires the latest rocker version.

## Cloudsim Image
Images with novnc support, ready to run on Cloudsim.

To produce this, use the `-s` option.
```
./run.bash -s noetic:latest
```
This option is experimental and may require additional configuration (to be documented soon).