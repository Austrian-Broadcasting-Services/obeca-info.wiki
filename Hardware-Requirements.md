## Hardware requirements

It is hard to define system requirements because these depend e.g. on bandwidth (e.g., 5, 8, 10 MHz), modulation coding scheme and other parameters. Generally, a CPU with 4 cores and 8 threads, 16 GB RAM and - in case a SDR and not just sample files are used - an USB 3.0 port is necessary. Furthermore, HDMI, Wifi, LAN and sufficient SSD space (for sample files,...) is recommended.

If you want to be sure that everything is working, we recommend to use our reference system.
> **Note** We would appreciate if you let us know about your setup to list it below. Drop us a mail ([obeca@ors.at](mailto:obeca@ors.at)) or add it to our [discussion site](../discussions).

## Supported SDR
To use OBECA in a live setup a SDR (software defined radio) is required.

Currently, OBECA *[Receive Process](Receive-Process)* supports only the [LimeSDR Mini](https://limemicro.com/products/boards/limesdr-mini/) which has to be connected via USB3 to the computer and to your antenna via SMA connector. LimeSDR Mini can be ordered at [CrowdSupply](https://www.crowdsupply.com/lime-micro/limesdr-mini/)  for around 160 EUR.

With the [upcoming release](Release-Information), OBECA *Receive Process* will support [SoapyAPI](https://github.com/pothosware/SoapySDR/wiki). Thus, many other SDRs will be supported.

> **Note** If you only want to test with sample files, a SDR is NOT required.

## OS
We recommend to use [Ubuntu 20.04 LTS (64 bit)](https://ubuntu.com/), but if you build everything from source, also other OS should work (e.g., Ubuntu 18, Debian, Raspbian...)
> **Note** We would appreciate if you let us know about your setup to list it below. Drop us a mail ([obeca@ors.at](mailto:obeca@ors.at)) or add it to our [discussion site](../discussions).

## Reference setups
### OBECA/ORS system
#### Specs
<p align="center"><img src="https://github.com/Austrian-Broadcasting-Services/obeca-info/blob/main/media/reference-ors.png"></p>

| Component | Part | Approx. price (EUR) |
| ------------- |-------------|-------------|
| Intel NUC | <a href="https://www.amazon.de/gp/product/B08CNLFM1N/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1" target="_blank">Intel Provo Canyon BKNUC8V7PNH</a> | 600 |
| RAM | <a href="https://www.amazon.de/gp/product/B08C4VKYFG/ref=ppx_yo_dt_b_asin_title_o00_s01?ie=UTF8&psc=1" target="_blank">Crucial RAM CT16G4SFRA266 16GB DDR4 2666 MHz CL19</a> | 60 |
| SSD| <a href="https://www.amazon.de/gp/product/B07BSSFB4N/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1" target="_blank">SanDisk Extreme PRO M.2 NVMe 3D SSD 500 GB interne SSD</a> | 70 |
| Power cord| <a href="https://www.amazon.de/gp/product/B00K65JGUY/ref=ppx_yo_dt_b_asin_title_o09_s00?ie=UTF8&psc=1" target="_blank">LINDY 30406 - Power cord for notebooks (Schuko) 3m</a> | 10 |
| _Optional:_ |
| _Display_|  <a href="https://www.amazon.de/gp/product/B08B67KJ75/ref=ppx_yo_dt_b_asin_title_o00_s02?ie=UTF8&psc=1" target="_blank">Capacitive display 7" IPS 1024x600</a> | 70 |

The full specification of the Intel NUC can be found [here](https://ark.intel.com/content/www/us/en/ark/products/199110/intel-nuc-8-pro-kit-nuc8v7pnh.html).

If you want to fully integrate the SDR into the NUC as seen on the picture above: [OBECA ORS casing](https://github.com/johannmika/obeca-ors-casing)
#### Testcases
OBECA/ORS system was tested live, with sample files, with bandwidths 5, 8 and 10 MHz, SCS ??? and modulation coding schemes (MCS) 1-26 with 2 services (RTP, HLS). Max CPU (2 services, 10 MHz, MCS26) was below 60%.
### VM
#### Specs
Ubuntu 20 with Hyper-V on Windows 10.
#### Testcases
We tested the build process and sample files (1 RTP service, 5 MHz).
