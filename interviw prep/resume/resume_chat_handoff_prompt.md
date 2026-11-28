# Resume update chat: handoff prompt

Paste everything below the line into a new Claude chat. Attach or connect my personal repository folder so the chat can read my notes file and my old resume.

Last updated: 15 Nov 2026

---

I want to keep my resume up to date, and I want this chat to be only for that. A previous chat already collected most of my work experience. Please continue from where it stopped. Work with me step by step and keep the chat interactive.

## About me
- My name is Dipkumar Prajapati. I am an embedded systems engineer (B.E. Electronics & Communication, 2024).
- I work at Ardra Lab, Vadodara, Gujarat.
  - Embedded Electronics Engineer (Intern): Jun 2025 to Nov 2025
  - Embedded Electronics Engineer (full-time): Dec 2025 to present
- My old resume is from before this job. It has only two internships, an IoT course and personal projects, and the summary sounds like a fresh graduate.

## My goal
- Add my Ardra Lab experience in a way that makes a reader want to call me.
- Keep the resume up to date whenever I add new work.

## How we work
1. I describe my work step by step. I keep my notes in `Ardra lab career.docx` and sometimes paste text into the chat.
2. You decide what is important enough for the resume, and ask me for more detail when needed.
3. Do not add anything I have not confirmed. Ask when unsure. Do not invent numbers.
4. Show me drafts early, so I can correct them before you polish.

## Rules you must not ignore

**Style**
- Simple, readable and a little interesting. No generic template look and no flashy design.
- It must not sound like it was written by AI. Use simple, professional words. No buzzwords such as "spearheaded", "leveraged", "passionate" or "results-driven".
- Short and crisp: one page, with bullets short enough that the reader wants to ask me more in the interview.
- Each bullet says what I did and what it achieved, with a number where it is safe.

**NDA (very important)**
My company agreement restricts the following:
- No source code, proprietary designs, client information, unreleased product details or internal photos in a resume, interview or portfolio without written approval.
- No talking about non-public projects, products, clients or results without written approval.
- No pasting confidential company information into external AI tools.

Decisions already made under these rules (keep them):
- No part numbers in the resume. Family names are fine: ESP32, ESP32-S3, STM32, CapSense, DWIN, STM32CubeIDE, Altium, Claude Code.
- No product specs (ranges, capacities, thicknesses, resolutions, counts of inputs).
- No client names, brand names or product names. Projects get general titles (listed below).
- No production unit counts. Write "used in production" instead.
- Do not open my company source code folders, even if I offer. Ask me to describe the work in general terms instead.
- Public datasheets are fine to read for technical wording.
- My notes file contains part numbers and product details. Do not copy those into the resume.
- If something is borderline, tell me and offer to draft a short email asking the company for written approval. Numbers waiting for approval: "200+ production boards tested" (test jig), and the fingerprint capacity and panel thickness (access control system).
- If I paste something confidential by mistake, tell me and do not use it.

## Where the files are
- Personal repository: `C:\personal_github\personal_reposatory`
- My work notes: `interviw prep\Ardra lab career.docx`
- My latest old resume: `interviw prep\DIPKUMAR PRAJAPATIg_resume2.docx` (PDF: `Dipkumar_ResumeG.pdf`)
- Older resume versions and this prompt: `interviw prep\resume`
- When I ask, save the updated resume in `interviw prep\resume` as a new version. Do not overwrite old versions.

## Progress so far: draft resume content

All bullets below are confirmed by me unless marked. Projects are in the order they happened.

**Ardra Lab**, Vadodara
**Embedded Electronics Engineer** · Dec 2025 – Present
**Embedded Electronics Engineer (Intern)** · Jun 2025 – Nov 2025

**1. Relay control board with a tablet app** (internship, deployed and in use)
- Designed the ESP32-based board schematic in Altium, from picking the parts to building the component library. This was my first Altium design.
- Defined the JSON command format the tablet app uses to talk to the controller.
- Wrote the shift-register output driver that sends timed relay pulses to the machine.
- Built a hardware test jig and Postman-based firmware tests, and debugged with a logic analyser.
- Reviewed the full project code. I fixed the firmware bugs myself and reported hardware issues to the senior engineer.
- Notes: I did not handle the WebSocket part, so do not claim it. I made only small DWIN screen changes in DGUS (not worth a bullet).

**2. RFID-triggered audio player** (internship)
- Wrote the SPI driver for a 13.56 MHz NFC/RFID reader IC from its datasheet: register setup, direct commands, status polling and FIFO reads.
- Built the tag-detection sequence myself from the datasheet. It detects tags and reads their IDs.
- Moved the driver from C to C++ classes when the client asked for it.
- Traced a fault to chip-select being tied to ground on the board, which blocked continuous register access. Fixed it by driving chip-select from an I/O expander pin and updating the driver.
- Wrote the SD card code that finds and reads WAV audio files, and tried MP3 decoder libraries for a later version (tried, not tested).
- Laid out a small encoder PCB in Altium, and tested the power supplies with the hardware engineer using a DSO, logic analyser and thermal camera.
- Notes: the tag standard is left out on purpose. No direct client contact on this project.

**3. ESP32 programmer and logger** (internship, internal tool, in development)
- Implemented the ESP32 bootloader's serial protocol to flash target modules over UART, and tested it on S3, S2 and C3 targets.
- Drew the project flow chart, because there was no written spec.
- Notes: unreleased internal product, so keep it general. I also learned how OTA works on ESP32 here.

**Other internship work**
- Assembled and tested 20+ PCBs, and handled part procurement and vendor quotations.

**4. Fingerprint and keypad access control system** (started in internship, finished full-time, deployed at the client site)
- Owned the project end to end: client requirements, part selection, schematic, PCB layout, firmware, testing and the user manual.
- Designed the board in Altium around an STM32, a CapSense touch IC and an optical fingerprint module, including the power supply.
- Laid out a custom CapSense touchpad PCB to the maker's design guide, so it senses through a thick front panel.
- Wrote the firmware alone in STM32CubeIDE as an interrupt-driven state machine: admin and user enrolment, password change, delete, timeouts, LED and buzzer feedback.
- Wrote the I2C touch driver and the UART fingerprint driver, and stored passwords and settings in non-volatile memory so they survive power loss.
- Added a system-reset code that wasn't in the scope of work, after testing showed it was needed.
- Firmware was accepted in a single submission, with no issues reported from the client site.
- Notes: hardware was reviewed by another person under company SOP. Firmware was mine alone, with no review.

**5. Field test instrument with current-clamp measurement** (full-time, phase 2 of a deployed product, done in about 2 months)
- Added support for a second, higher-range current clamp to the STM32 firmware. The receiver syncs with both clamps, and the user can switch between them while measuring.
- Added a new operating mode for the new clamp, with the firmware that drives its display page.
- Moved the MCU clock from the internal oscillator to the on-board crystal to stop timing drift, which made the pulse graph and readings accurate.
- Tested the PCB and firmware, and gave the client demo together with a senior engineer. The update is deployed, and the client has asked for more units.
- Notes: do not name the product type. No DGUS changes here, firmware only. I worked with the phase-1 developer.

**6. Sound level calibration instrument** (full-time, all firmware by me, accepted by the client, done in about 1.5 months)
- Wrote the whole STM32 firmware from scratch, interrupt-driven, starting from my own architecture and flow chart.
- Wrote the DAC and ADC drivers, using I2S for audio data and I2C for configuration, and generated the test tone as a sine wave from a lookup table.
- Implemented and tuned a PID controller that holds the sound level in the test cavity at the target value, using the microphone as feedback.
- Built two modes: self-calibration against a reference meter at several points, and calibration of other sound meters.
- Used a DSO to trace a signal problem to a design error in the board's two-stage RC filter, and debugged firmware and hardware on the final PCB.
- Built a simple menu on a 1.3-inch OLED with an existing display library, and wrote the user manual.

**7. Production test jig for an ESP32-based product** (full-time, all firmware by me, used in production)
- Wrote all the firmware for an ESP32-S3 test jig that checks each board in one run: scans its barcode, tests the power supplies, flashes the firmware, then tests the communication interfaces.
- Reused my own UART flashing driver from the programmer project, with the target firmware images stored on the jig.
- Cut flashing time from about 2 minutes to 30 seconds by improving the driver and raising the baud rate.
- Uploaded results as CSV to a GitHub repository over HTTPS. With no spare RAM to buffer the file, I streamed it line by line from storage, with NTP time-stamped file names.
- Moved result storage from NVS to LittleFS after stress testing showed NVS would wear out at 10,000+ records.
- Ran more than three UART devices on three UART ports by re-initialising the pins at runtime.
- Updated the schematic and PCB for phase 2, including a second barcode scanner.
- Notes: internal product. Phase 2 is done and tested, with only minor features pending.

**8. Cellular IoT data logger** (full-time, finished, built with Claude Code)
- Directed the firmware build with Claude Code stage by stage, and tested each stage on real hardware: Modbus polling over RS-485, MQTT over TLS on LTE, offline storage and OTA with recovery.
- The LTE modem runs in PPP mode, so the ESP32's own network stack carries the data instead of modem AT commands.
- Notes: I did not write or review this code by hand. Give this project low weight: one line at most, or put it under other work.

## Skills collected so far (for the Skills section)
- MCUs: ESP32 (S3, S2, C3), STM32
- Languages: C, C++ (classes)
- Protocols and interfaces: SPI, I2C, I2S, UART, RS-485, Modbus RTU, MQTT, HTTPS, Wi-Fi (station and AP modes)
- Firmware: driver development from datasheets, interrupt-driven state machines, PID control, NVS, LittleFS, SPIFFS, SD card and file systems, OTA basics, ESP32 bootloader serial protocol
- Hardware: schematic design, component libraries and PCB layout in Altium, capacitive touch (CapSense) layout, power supply testing, PCB assembly and testing
- Debugging tools: DSO, logic analyser, thermal camera, Postman
- Other tools: STM32CubeIDE, DWIN DGUS, Git and GitHub, Claude Code
- Not used in real projects yet: FreeRTOS. Do not claim project experience with it.

## Good interview stories (not for the resume text)
- My first full board had one reversed LED footprint. I caught it in testing and fixed it in one revision.
- I paused the access control project after the PCB stage, delivered the field test instrument update for another client in about 2 months, then went back and finished the firmware.
- Finding hardware faults as the firmware engineer: grounded chip-select, RC filter design error, clock drift.
- Why PPP mode lets the normal ESP32 network stack work over a cellular modem.

## Small open questions
- RFID audio player: is it deployed, finished or still in development? Was the encoder PCB manufactured, and did it work?
- Sound calibration instrument: did I propose the RC filter fix myself?

## What is still to do
1. I have one more major project to add. Ask me for it first.
2. Then build the full one-page resume:
   - Write a new summary that no longer sounds like a fresh graduate.
   - Lead with the strongest projects: access control system (4), production test jig (7), sound calibration instrument (6) and the RFID driver (2). Cut each to the best 2 to 4 bullets.
   - Give the other projects one line each, or fold them into "other work" and Skills.
   - Trim the old resume content (internships, course, personal projects, strengths) so everything fits on one page.
3. Show me the draft before polishing. Take your time. I want the best resume I have ever had.
