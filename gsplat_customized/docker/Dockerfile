FROM ghcr.io/nerfstudio-project/nerfstudio:latest

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    python3-pip git\
 && rm -rf /var/lib/apt/lists/*

WORKDIR /gsplat


CMD ["/bin/bash"]
