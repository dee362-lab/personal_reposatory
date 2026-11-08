# Dual-Camera Video Streaming on Rockchip Linux: Roadmap for an Embedded Engineer

Saved 2026-11-07. Source copy: the Claude doc "Dual-Camera Video Streaming on Rockchip Linux: Roadmap for an Embedded Engineer".

Build this in seven phases over roughly 5 to 7 months, starting with a Linux dev board and a single camera, and add the second camera, hardware encoding and streaming one layer at a time. Your C and electronics background carries over directly; the new skill is learning how Linux hides hardware behind drivers and standard APIs.

## What you are actually building

Two cameras feed a Linux computer. The processor compresses the video in a dedicated hardware block (not on the CPU), and a network layer delivers it to viewers over the internet. Every video product of this kind has the same five layers, bottom to top:

1. **Sensors and cabling.** Two camera modules, usually MIPI CSI-2 ribbon cables, or USB cameras for early tests.
2. **Kernel and drivers.** Linux drivers for the camera receiver, the image signal processor (ISP) and the video encoder, described to the kernel by a device tree.
3. **Media framework.** V4L2 (the kernel camera API) and GStreamer or FFmpeg, which connect capture, scaling, encoding and output into a pipeline.
4. **Streaming.** A protocol (RTSP, WebRTC, HLS or SRT) plus a media server that fans the stream out to viewers.
5. **Product layer.** Your own C or C++ application, configuration, auto-start, logging, updates, security and monitoring.

You will not write all of this from scratch. Rockchip supplies the drivers and encoder library, and GStreamer supplies the pipeline. Your work is selecting, configuring, debugging, and writing the application that ties them together, and later the camera driver or device tree if you pick a custom sensor.

## How to read this roadmap

Sections 2 and 3 cover the hardware decision and the learning map. Section 4 is the phase plan with exit criteria; do not start a phase until the previous one's exit test passes. Section 5 explains the video and streaming design. Section 6 lists sources. Section 7 lists the decisions you must settle with your team before committing. Section 8 gives the first two weeks day by day.

## 2. Hardware decisions

Start learning on a Rockchip RK3588 board with two camera connectors, such as the Radxa ROCK 5B+, then decide the production processor once you know your resolution, frame rate and number of viewers. The RK3588 is the most capable and best documented in this family, so it is the safest place to learn; cost-down comes later.

| Processor | Video encode (vendor claim) | Camera / ISP notes | Typical use |
| --- | --- | --- | --- |
| RK3588 / RK3588S | Up to 8K at 30 fps, 4K at 60 fps | Six MIPI CSI-2 receivers in the capture block; larger ISP (about 48 MP quoted) | Multi-camera, heavy analytics, best learning platform |
| RK3576 | Up to 4K at 60 fps | Smaller ISP (about 16 MP quoted) | Cost-reduced AIoT; roughly 30% of RK3588 price, 70% of performance per vendor-side articles |
| RK3568 and similar | Lower; check datasheet | Fewer camera inputs | Basic products where 1080p is enough |

Figures above come from vendor-side comparison articles, so confirm them against the Rockchip datasheet for your exact part before any purchase decision.

**Board.** [ROCK 5B+](https://docs.radxa.com/en/rock5/rock5b/getting-started/interface-usage/mipi-csi) carries two four-lane MIPI CSI connectors, and Radxa lists Radxa Camera 4K (IMX415), Raspberry Pi Camera v2 (IMX219) and OV5647 modules as supported. Orange Pi 5 Plus, Khadas Edge2 and ArmSoM boards are alternatives. Buy a board that has an active forum and a maintained Debian image.

**Camera interface.** MIPI CSI gives the lowest latency and CPU load and is what you will ship if the product is compact. USB (UVC) cameras are the fastest way to get video flowing in week one, but they use CPU for decoding MJPEG and add latency, so treat them as a learning aid. One Radxa forum user reports that two cameras worked individually but only the first survived a reboot, so budget time for device-tree overlay debugging.

**Decide early:**

- Resolution and frame rate per camera (for example 2 x 1080p30 or 2 x 4K30). This sets the processor, memory bandwidth and network upload needed.
- Whether the two cameras must be frame-synchronised (stereo, panorama stitching) or just independent streams. Hardware sync needs sensor support and changes the camera choice.
- Whether you need onboard storage, Wi-Fi, 4G, PoE or an NPU for AI. Each adds board requirements.
- Whether you design your own carrier board later. If yes, plan to learn PCB design for MIPI and DDR, and prefer a vendor SoM (system-on-module) for the first product version.

## 3. Knowledge map: from microcontroller C to Linux video

Learn in this order, because each topic is a prerequisite for the next. The "depth" column tells you how far to go; "expert" means you can debug it without a tutorial.

| # | Topic | Depth needed | What it replaces from your MCU world |
| --- | --- | --- | --- |
| 1 | Linux command line, files, permissions, processes, ssh, systemd | Fluent | Your IDE and debugger |
| 2 | C on Linux: gcc, make/CMake, pthreads, POSIX I/O, signals, ioctl, mmap | Strong | Bare-metal C with registers |
| 3 | Boot chain: BootROM, U-Boot, kernel, root filesystem | Working | Startup code and linker script |
| 4 | Device tree and kernel config | Working, can edit and debug | Pin mux and peripheral init code |
| 5 | Kernel drivers: modules, I2C, SPI, GPIO, interrupts | Read and modify | Peripheral drivers you wrote yourself |
| 6 | V4L2 and media controller (camera nodes, media-ctl, v4l2-ctl) | Strong, this is core | Camera interface registers and DMA |
| 7 | DMA-BUF, zero-copy buffers, memory bandwidth | Working | DMA and shared SRAM |
| 8 | Video basics: pixel formats (NV12, YUYV, Bayer), H.264/H.265, GOP, bitrate control | Strong | New topic |
| 9 | GStreamer pipelines and writing a C application on it | Strong | An RTOS task graph |
| 10 | Rockchip specifics: MPP (encoder library), RGA (2D scaler), ISP tuning | Working | Vendor HAL |
| 11 | Networking and streaming: TCP/UDP, RTP, RTSP, WebRTC, HLS, SRT, NAT | Working | UART/CAN protocols |
| 12 | Build systems: Buildroot or Yocto, cross-compilation, OTA updates | Working | Flashing a hex file |
| 13 | Debug and profiling: dmesg, ftrace, perf, strace, gdb | Strong | JTAG and logic analyser |

**Skill transfer.** Your electronics knowledge is an advantage on topics 4, 5, 6, 7 and on camera bring-up, where problems are often a bad ribbon cable, wrong lane count or power-rail issue. Your C knowledge covers topics 2 and 9 almost immediately; most of Linux user-space C is the same language with a different standard library.

**Biggest mindset shift.** On a microcontroller you own every register. On Linux you almost never touch registers directly: you describe hardware in the device tree and use files, ioctls and sockets. Spend your time learning those interfaces, not the SoC reference manual, unless you are writing a driver.

## 4. Phased roadmap

Work through eight phases in order: about 30 weeks for one engineer working on this full time, and roughly double the calendar time if it is part-time. Each phase ends in a gate test, and you do not start the next phase until it passes.

| Phase | Weeks | Gate (test you can run on the bench) |
| --- | --- | --- |
| 0 Scope and requirements | 1 to 2 | Requirements agreed (resolution, fps, delay, viewers) |
| 1 Linux and board bring-up | 3 to 6 | Board boots; you build and run your own C app on it |
| 2 Boot and device tree | 7 to 10 | You rebuild kernel and device tree and boot them |
| 3 One camera on MIPI CSI | 11 to 14 | One camera gives frames over V4L2 at target size |
| 4 Hardware video encode | 15 to 17 | Stable H.264 at target bitrate with low CPU load |
| 5 Dual camera streaming | 18 to 21 | Both streams play in a browser for 24 hours |
| 6 Your application | 22 to 25 | App starts on boot and survives power cuts |
| 7 Product hardening | 26 to 30 | Field test passed; signed updates and security done |

| Phase | What you do | Deliverable |
| --- | --- | --- |
| 0 | Pin down resolution, frame rate, delay, viewer count, whether the cameras must be synchronised, and budget; choose the board | One-page requirements and the board order |
| 1 | Flash the vendor Debian image, ssh in, learn the command line, write and cross-compile C programs, test a USB camera with GStreamer, run MediaMTX | The section 8 result: USB camera to a browser |
| 2 | Work through the Bootlin embedded Linux labs: U-Boot, kernel configuration, device tree, root filesystem with Buildroot; rebuild the vendor SDK kernel | Your own bootable image and written notes on each step |
| 3 | Enable the camera overlay, use media-ctl and v4l2-ctl, load the ISP tuning file, capture frames with your own V4L2 C program, then add camera two | Both cameras visible as video nodes; capture tool in git |
| 4 | Use the GStreamer Rockchip encoder; tune bitrate, keyframe interval and rate control; try the MPP API directly; measure CPU, memory bandwidth and delay | Encoder benchmark sheet at final resolution |
| 5 | Publish both encoded streams to MediaMTX; view through WebRTC and HLS; test over the real internet and add a TURN server if needed; run a long soak test | Two-camera stream running unattended |
| 6 | Write your C or C++ service: config file, start and stop, health checks, logging, watchdog, reconnect; package it as a systemd service | One application that starts on boot and recovers by itself |
| 7 | Read-only root filesystem, over-the-air update with rollback, signed images, credentials, enclosure thermal test, field trial, documentation | Release candidate and operations guide |

The week ranges and gates are planning estimates, not sourced figures.

## 5. Video pipeline and streaming design

Use Rockchip's vendor kernel (BSP) for the first prototype, because that is where the hardware H.264/H.265 encoder is supported today, and keep your application code portable so you can move to mainline later. Mainline Linux has just gained RK3588 and RK3576 H.264/H.265 [decoder support](https://www.cnx-software.com/2026/02/27/rockchip-rk3588-rk3576-h-264-and-h-265-video-decoders-mainline-linux/) and RK3588 camera capture patches ([v3 posted March 2026](https://lwn.net/Articles/1064653/)); I did not find confirmation that the video encoder is in mainline, so check Collabora's status matrix before assuming it.

**The data path, per camera:**

1. Sensor outputs raw Bayer over MIPI CSI-2.
2. The camera receiver (RKCIF) writes frames to memory; the [ISP (RKISP) with its tuning file](https://www.forlinx.net/article_view_833.html) converts raw to NV12 and handles exposure, white balance and noise. A YUV sensor or USB camera skips the ISP.
3. The scaler (RGA) resizes or converts formats without using the CPU.
4. The hardware encoder, driven through Rockchip MPP, produces H.264 or H.265.
5. A packetiser sends it as RTSP, WebRTC, SRT or HLS.

Two cameras means two copies of this path sharing memory bandwidth and the encoder. Measure CPU load, memory bandwidth and encoder utilisation with both running before you promise a resolution to anyone.

**Tooling choices:**

- **GStreamer** is the recommended framework. A [Rockchip MPP plugin](https://forum.radxa.com/t/introduction-to-rockchip-multimedia-ppa-for-ubuntu-jammy/14537/17) exists for encode and decode; the thread notes that FFmpeg needs a special patched build to use MPP. One Radxa user also reports that encoders only worked on the legacy 5.10 kernel, not a newer Armbian kernel, so pin your kernel and SDK versions.
- **Your own C application** can call the MPP API directly for tight control of bitrate, keyframes and buffers (see the [MPP repository](https://github.com/rockchip-linux/mpp)). Start with GStreamer, then move only the parts that need custom behaviour.
- **MediaMTX** is a single-binary server that accepts one published stream and republishes it as [RTSP, RTMP, HLS, WebRTC and SRT](https://github.com/aler9/mediamtx). GStreamer can publish to it over RTSP or WebRTC (WHIP, needs GStreamer 1.22 or newer and H.264 baseline profile).

**Choosing a protocol:**

| Need | Choose | Why |
| --- | --- | --- |
| Viewing in a web browser with lowest delay | WebRTC (via WHIP/WHEP) | Sub-second delay, but needs NAT traversal and TURN server planning |
| Viewing on many devices, delay of a few seconds is fine | HLS or Low-Latency HLS | Works through any CDN or web server |
| Local network, VLC and NVR software | RTSP | Simple, standard in cameras |
| Unreliable internet uplink (4G, long distance) | SRT | Built-in loss recovery |

For two cameras, publish them as two separate stream paths (for example /cam1 and /cam2). If you need one combined picture, composite them on the board with the scaler or GPU, or let the viewer page show both players.

**Frame sync.** If the two images must match in time (stereo, stitching), you need sensors with a hardware sync input and timestamps you can trust. Software timestamps from two independent streams can differ by tens of milliseconds, which is visible on moving objects. Decide this in Phase 0, because it changes the camera choice.

## 6. Best sources

Use the free Bootlin material as your main Linux course, the official docs of your board vendor for hardware, and the upstream kernel and Collabora writing for camera and Rockchip internals. Avoid learning from random forum snippets until you can tell a working pipeline from a lucky one.

| Source | Use it for | When |
| --- | --- | --- |
| [Bootlin free embedded Linux training](https://bootlin.com/doc/training/embedded-linux-4d/embedded-linux-4d-slides.pdf) (slides with labs, CC BY-SA) | Toolchains, U-Boot, kernel, root filesystem, Buildroot | Phases 1 and 2 |
| [Bootlin Linux kernel and driver development training](https://bootlin.com/blog/free-training-materials/) and the multimedia-in-embedded-Linux material they publish | Device tree, drivers, V4L2 concepts | Phases 2 and 3 |
| [Bootlin debugging, profiling and tracing slides](https://bootlin.com/doc/training/debugging/debugging-slides.pdf) | strace, ftrace, perf, gdb | Phase 3 onward |
| [Radxa docs for ROCK 5B/5B+](https://docs.radxa.com/en/rock5/rock5b/getting-started/interface-usage/mipi-csi) | Flashing, camera overlays, supported sensors | Phase 1 |
| [Kernel rkcif documentation](https://www.kernel.org/doc/html/v7.2-rc1/_sources/admin-guide/media/rkcif.rst.txt) | How the Rockchip capture block and its V4L2 nodes are laid out | Phase 3 |
| [Forlinx guide to MIPI CSI camera bring-up on Rockchip](https://www.forlinx.net/article_view_833.html) | Sensor, D-PHY, RKCIF, RKISP, tuning-file chain | Phase 3 |
| [Collabora: mainline video capture for RK3588](https://www.collabora.com/news-and-blog/news-and-events/mainline-video-capture-and-camera-support-for-rockchip-rk3588.html) and [year-in-review](https://www.collabora.com/news-and-blog/blog/2026/03/02/running-mainline-linux-u-boot-and-mesa-on-rockchip-a-year-in-review) | What works in mainline versus the vendor kernel | Phase 0 and any time you consider leaving the BSP |
| [Rockchip MPP](https://github.com/rockchip-linux/mpp) | Encoder API, buffer handling, sample programs | Phase 4 |
| [MediaMTX](https://github.com/aler9/mediamtx) | Streaming server and protocol conversion | Phase 5 |
| GStreamer documentation and tutorials (gstreamer.freedesktop.org) | Pipelines, writing apps in C | Phase 4 |

**Books worth buying (from general knowledge, not fetched):** "Mastering Embedded Linux Programming" by Chris Simmonds, "Linux Device Drivers" (the free LDD3 online is dated but conceptually sound), and "Linux Kernel Development" by Robert Love.

**Communities.** The Radxa and Armbian forums for board problems, the linux-rockchip mailing list for kernel questions, and the Collabora and Bootlin blogs for how upstream work is progressing.

**Caution on repositories.** One Arch Linux package page reports that the main rockchip-linux/mpp repository was taken down after a DMCA complaint in December 2025 and that a fork under HermanChen/mpp stayed available. This was not confirmed, so check the repository state yourself and ask your board vendor which MPP version their SDK pins, because licensing and source availability matter for a product.

## 7. Risks and decisions to settle

The three risks most likely to hurt this project are vendor-kernel lock-in, camera bring-up time and underestimating the product work after the demo works. Raise each with your team before Phase 3.

| Risk | Why it matters | Mitigation |
| --- | --- | --- |
| Vendor kernel lock-in | Hardware encode currently depends on Rockchip's BSP, which tracks old kernels (5.10 and 6.1 are the supported ones listed in the MPP project) | Keep application code behind a thin capture/encode interface; log exact SDK and kernel versions; re-evaluate mainline each year |
| Camera bring-up | ISP tuning files, device-tree overlays and lane configuration are board- and sensor-specific; a custom sensor needs a driver | Use sensors already supported by your board vendor for the prototype; budget 3 to 6 weeks for any custom sensor |
| Memory bandwidth and thermals | Two streams plus scaling and encoding stress the memory bus and heat the SoC | Measure early with both cameras at final resolution; test inside the real enclosure |
| Encoder and library licensing | MPP source availability and codec patent licences affect a shipped product | Ask the vendor and your legal team; confirm H.264/H.265 licence obligations |
| Network realities | Home and mobile networks block inbound connections and vary in uplink | Push streams outward to a server you control; plan a TURN server for WebRTC |
| Security | A camera on the internet is a target | Unique credentials per device, TLS everywhere, no default passwords, signed updates |
| Field reliability | Power loss corrupts flash; processes hang | Read-only root filesystem, watchdog timer, log rotation, automatic restart of services |

**Questions to answer with your team (open decisions):**

- What resolution, frame rate and end-to-end delay does the customer actually need?
- How many simultaneous viewers, and does video go direct to viewers or through your cloud server?
- Must the two cameras be time-synchronised?
- Is video recorded on the device, and for how long?
- Prototype only, or a shipped product with updates and support for several years?
- Is AI analysis planned? That raises the case for RK3588 or RK3576 with their 6 TOPS NPUs.

## 8. First two weeks

By the end of day 14 you should have one USB camera streaming H.264 from your board to a browser, and a written list of answers to the open decisions in section 7. No kernel work yet.

**Week 1: Linux fluency on your PC**

- Day 1: Install Ubuntu (a dual boot or a virtual machine). Practise cd, ls, grep, find, chmod, ssh, apt and man pages for two hours.
- Day 2: Compile a C program with gcc, then with a Makefile, then with CMake. Cross-compile it for ARM64 once you have the toolchain.
- Day 3: Write a C program using fopen/read/write, then one with pthreads and one with a socket. These are the primitives video code uses.
- Day 4: Read the first Bootlin Embedded Linux chapters: boot sequence, toolchain, root filesystem.
- Day 5: Write a small C program that opens /dev/video0 on your laptop with V4L2 ioctls and saves one frame. This is the key skill for the whole project.
- Day 6 and 7: Rest, then read the V4L2 documentation on the kernel.org site and re-run the day 5 program with different pixel formats.

**Week 2: first board bring-up**

- Day 8: Order the board, power supply, microSD or eMMC, USB-C PD charger, serial adapter, and both camera modules the vendor lists as supported.
- Day 9: Flash the vendor Debian image, connect over serial and ssh, read dmesg, run uname -a, and note the kernel version in a lab notebook.
- Day 10: Plug in a USB camera; run v4l2-ctl --list-devices and gst-launch-1.0 v4l2src ! videoconvert ! autovideosink.
- Day 11: Build a GStreamer pipeline that encodes with the Rockchip encoder element and writes an MP4 file. Check CPU load with top while it runs.
- Day 12: Install MediaMTX, publish the pipeline to it over RTSP and play it with VLC on another computer.
- Day 13: Open the same stream in a browser through WebRTC on the MediaMTX playback page.
- Day 14: Write a one-page report: measured CPU, delay, bitrate and every error you hit. This becomes the baseline for later phases.

Keep a lab notebook (a markdown file in git) from day 1. Every command that worked, every kernel version, every pipeline string. In a project like this, being able to reproduce a working state is worth more than any single feature.
