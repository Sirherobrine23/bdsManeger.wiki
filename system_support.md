---
layout: default
title: Bds Maneger Core - System Support
parent: Bds Maneger core
---

# Bds Maneger System Support

## MacOS

Use the docker image if you want to use the bedrock server, as Mojang has not yet released the files from the Minecraft Bedrock Server for MacOS (x64 and arm64)

No information has been tested on M1 processors yet, please add to this documentation

## Bedrock

The Minecraft Bedrock Server for now, only supports Linux and Windows Operating Systems with AMD64 (x64) architecture.

We have a docker image to be used on all platforms, even in the ARM64 architecture, but if you want to use it on architectures other than AMD64, I'm sorry to inform you more you have a chance to lose patience because you will be emulating an architecture.

### benchmark in ARM64 architectures

* Respberry PI 4B 2GB, 128Gb SSD: 20 minutes to start the server

    - There were several timeouts and the raspberry pi became very hot. It is recommended to add a mini cooler to cool the plate.

* Linux Deploy:
    * Motorola Moto G7 plus with root:
        - It was well tested in chroot with Linux deploy, the device heated up just being necessary to restart the device several times

        - 35 minutes to start the server

* AWS ec2 arm64 
    * 2 CPU, 1GB RAM, 30GB ssd:
        - Start server with ~3 minutes

        - Connection to the server may take more than 10 minutes

so that we have support for Minecraft Bedrock Server (Dedicated server) on arm64 vote on this [mojang feedback page](https://feedback.minecraft.net/hc/en-us/community/posts/360022601432-Dedicated-Servers-for-ARM-Devices).

## Java

The Bds Manger core is still implementing the java server, and there may be several errors, most architectures are supported.