# Continuation prompt (paste this into a new chat)

I am an embedded engineer upskilling for interviews and improving my resume. I am continuing work from a previous chat. Here is the context.

## Folder

`C:\personal_github\personal_reposatory\interviw prep\`

- My original study notes (.docx, randomly starting/ending, mostly copy-pasted text) and my old (1.5-year-old) resume are in this folder. Do not modify the originals or the resume unless I ask.
- `refined\` holds the cleaned-up study guides listed below.

## What has been done

Each original note was rebuilt as a proper study guide: logical order, basics to detail, original diagrams (made with matplotlib, since downloaded or copied images are a copyright problem), interview Q&A with real answers, a "what was corrected" table, and code that was compiled and tested where possible.

| File in `refined\` | Topic |
|---|---|
| 01_Interview_Roadmap_and_Answers.docx | topic roadmap, HR answer templates, 19 technical answers |
| 02_Embedded_C_Programming_Guide.docx | pointers, memory, structs, unions, bits, 71 questions answered |
| 03_C_vs_Cpp.docx | C vs C++ with embedded context |
| 04_Communication_Protocols_I2C_UART_SPI.docx | I2C, UART, SPI |
| 05_FreeRTOS_Guide.docx | tasks, queues, semaphores, mutexes, event groups |
| 06_Debugging_JTAG_SWD_and_Optimization.docx | JTAG/SWD, OpenOCD/GDB, firmware optimization |
| 07_IoT_Networking_OSI_TCPIP.docx | OSI/TCP-IP, MQTT, HTTP/CoAP, LoRaWAN, Modbus |
| 08_ESP32_OTA_and_USB_UART_Bridge.docx | OTA, partitions, secure boot, USB-UART bridge |
| 09_Digital_Audio_Sample_Rate_and_I2S.docx | sample rate, I2S, TDM, TAS2563 |

`home automatio.docx` was empty and was skipped. `protocoles_improved.docx` (in the parent folder) is the same file as document 04.

## Rules I want you to follow

- Accuracy first. Do not give misinformation. Verify facts (web search) and say plainly when something was not verified.
- Only claim code was tested if it was actually compiled and run. ESP-IDF, FreeRTOS, OpenOCD and TinyUSB code was NOT run on hardware; label such code as based on documented APIs.
- Use original diagrams, not copied images.
- Build .docx files with docx-js (A4, Calibri), render to PDF and look at the pages before delivering.
- Keep my resume content free of confidential or NDA-covered employer details.

## Known open items

- ESP-IDF default FreeRTOS tick rate was not found in documentation; the guide says to check `CONFIG_FREERTOS_HZ`.
- In document 01, some facts (RS-485 limits, Modbus, LoRa band in India) are from standard knowledge and were not freshly looked up.
- The salary range in document 01 is an unverified guess from my old notes.
- The mini-interpreter question in document 02 is only a design outline.
- Delete leftovers if still present: `refined\~$otocoles_improved.docx` (Word lock file) and `protocoles_improved.docx`.

## What I want to do next

(Edit this section before sending.) Suggested next steps:

1. Update my resume using the skills covered in these guides (keep it honest and NDA-safe).
2. Build a mock-interview Q&A or flashcard set from the guides.
3. Build small automation tools for my workflow.
