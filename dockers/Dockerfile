FROM ubuntu:24.04
ENV DEBIAN_FRONTEND=noninteractive

# Update, add universe, install basics
RUN apt-get update && apt-get install -y \
    software-properties-common \
    ca-certificates \
    curl \
    && add-apt-repository universe \
    && apt-get update

RUN apt-get update && apt-get install -y \
    build-essential cmake git pkg-config \
    libgtk-3-dev \
    libavcodec-dev libavformat-dev libswscale-dev \
    libtbb-dev libtbbmalloc2 \
    libjpeg-dev libpng-dev libtiff-dev \
    python3-dev python3-pip python3-numpy \
    libopenexr-dev libgstreamer-plugins-base1.0-dev \
    libopenjp2-7-dev \
    && rm -rf /var/lib/apt/lists/*

