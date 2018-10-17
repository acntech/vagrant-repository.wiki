This page describes the architecture of the Vagrant Repository.

## Components
The diagram shows an coarse grained overview of the components that make up the Vagrant Repository.
![Component Diagram](https://i.imgur.com/sPDjvCW.png)

#### Description
The Vagrant Repository is composed of three main parts. The Repository Manager GUI, the Repository Manager API (containing the Box Metadata Store) and the Box File Store (containing the web server for serving files).

## API
#### GUI API
This API is used by the GUI frontend application to fetch metadata about hosted boxes, and to store new boxes.

#### Repository API
This API is used by Vagrant clients to retrieve metadata about hosted boxes, versions, and download URL.

The API exposes an endpoint that has the following JSON schema:
```
{
    "name": "acntech/ubuntu",
    "description": "Vagrant box with Ubuntu 18.04",
    "versions": [
        {
            "version": "1.0.0",
            "providers": [
                {
                    "name": "virtualbox",
                    "url": "http://repo.private.com/vagrant/boxes/acntech/ubuntu/1.0.0/image.box",
                    "checksum_type": "sha1",
                    "checksum": "70e043fd8d636a6e9aa9b1946d8bb089a53560b2"
                }
            ]
        },
        {
            "version": "0.1.0",
            "providers": [
                {
                "name": "virtualbox",
                "url": "http://repo.private.com/vagrant/boxes/acntech/ubuntu/0.1.0/image.box",
                "checksum_type": "sha1",
                "checksum": "645658b4a105fcf264bd28c5e406b82293368763"
                }
            ]
        }
    ]
}
```