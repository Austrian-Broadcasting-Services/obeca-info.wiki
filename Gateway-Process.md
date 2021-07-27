The *Gateway Process* presents the heart of OBECA. Its main task is to provide the best available content to the (internal or external) application at any time. If available, it combines content from (mobile) broadband, WiFi with the 5G BC content from the *Receive Process* using an advanced decision logic. The content is presented to the applications in form of an intelligent edge cache ready for pick up via http(s).

* <a href="#How-it-works"> How it works</a>
* <a href="#Installation"> Installation</a>
* <a href="#run-the-gateway-process"> Run the *Gateway Process*</a>
* <a href="#Configuration"> Configuration</a>

<p align="center"><img src="https://github.com/Austrian-Broadcasting-Services/obeca-info/blob/main/media/concept-gp.png"></p>

> **Status**: The specific parts of the *Gateway Process*, especially outer interfaces and the surrounding environment is currently subject of investigation of the project team.  The project team targets to use as much as possible from existing specifications and concepts (3GPP, DVB,...) for the *Gateway Process*.  A less scientific approach consisting of a cache for HLS and DASH 5G BC content is planned for the [upcoming release](release-information) to enable OTT applications via 5G BC.

## How it works
* In the current release 0.9.x the *Gateway Process* uses the UDP multicast IP packets from the *Receive Process*.
* If the payload contains FLUTE decoded content (files, i.e. Service Announcement, DASH, HLS) the *Gateway Process* decodes the packets with its FLUTE/ALC decoder into files.
* The *Gateway Process* includes a web-cache server and each service is available like an CDN publishing point including manifest and segment files.
* Information how to access the endpoints (e.g. URL to manifest.m3u8 or manifest.mpd) can be found on the corresponding Gateway tab in the *GUI* or *Webinterface*.
> **Note:** The FLUTE/ALC decoder is available as an independent repository (library) [here](https://github.com/Austrian-Broadcasting-Services/libflute) and includes encoding/decoding functionalities.
## Installation
Installation of the *Gateway Process* consists of 2 steps:
1. Install dependencies
2. Building the *Gateway Process*

Please see [the README file in the gateway process repository](https://github.com/Austrian-Broadcasting-Services/obeca-gateway-process#readme) for the installation guide.

## Run the Gateway Process

## Configuration
### Config file

The config file for *Gateway Process* is located in ``/etc/obeca.conf``. The file contains configuration parameters for:
* Cache
* HTTP-Server

````
gw:
{
  cache: {
    base_path: "/tmp/obeca"; # Path where files shall be cached
    max_file_age: 25;    /* seconds */
    max_total_size: 512; /* megabyte */
  }
  http_server: {
    uri: "http://0.0.0.0:3020/";
    api_path: "gw-api";
    cert: "/usr/share/obeca/cert.pem";
    key: "/usr/share/obeca/key.pem";
    api_key:
    {
      enabled: false;
      key: "106cd60-76c8-4c37-944c-df21aa690c1e";
    }
  }
}

````

