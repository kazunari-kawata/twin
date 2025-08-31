
## Build Docker Image

docker build -f .\docker\Dockerfile -t gsplat .

## Run Docker Container

docker run -it --rm --ipc=host -p 7007:7007 --runtime=nvidia --gpus all --name gsplat_container -v ${PWD}:/gsplat gsplat /bin/bash

## Extract frame from video and run colmap
ns-process-data video --data desk_nerfstudio/20241211_232237.mp4 --output-dir desk_nerfstudio/

## Train gsplat model
ns-train splatfacto --data desk_nerfstudio/


## Export that can be read by three.js, polycam, and other viewers
The output of the train gsplat model will be in the outputs folder with a folder named after the day it was trained. In the folder will be a config.yml file. You need to replace it in the config path in the below command. It will then output a splat ply file. 

ns-export gaussian-splat --load-config <config> --output-dir exports/splat

this guide is much more detailed about how to do everything
https://docs.nerf.studio/

gsplat is used by splatfacto. there is a regular and large model which is higher quality. this link also explains how to make more higher quality models, but it will need more time or better gpu.
https://docs.nerf.studio/nerfology/methods/splat.html