# Handoff prompt: continue the dual-camera streaming project

How to use: open a new chat in the other account, attach `roadmap.md` from this same folder, then paste everything below the line as your first message.

---

You are continuing a project with me. Everything you need is below, plus the attached file `roadmap.md`, which is the full plan an earlier Claude session wrote for me. Read it first and treat it as the current plan unless I say otherwise.

## Who I am
I am an embedded engineer. I know C programming and electronics well. I have zero knowledge of Linux-based development and of application processors. I want to learn every part in depth and build this the best way, so explain things clearly, in order, and do not skip steps or assume I know Linux concepts.

## The project
The project is to process video from two cameras and stream it online. It will run on Linux on a Rockchip processor (or another processor if there is a better fit). It is a confidential work project, so keep all details inside this chat and do not suggest sharing the project publicly. It is a serious product effort, so nothing can be taken for granted: tell me what is verified and what is a guess.

## What was already done
- An earlier session researched the current Rockchip and Linux video stack and wrote a roadmap (attached as `roadmap.md`).
- Its main conclusions:
  - Learn on a Rockchip RK3588 board with two MIPI CSI camera connectors, such as the Radxa ROCK 5B+. Decide the production processor later.
  - Pipeline per camera: sensor, MIPI CSI receiver, ISP, scaler (RGA), hardware encoder through Rockchip MPP, then a streaming protocol. Use GStreamer, and MediaMTX as the streaming server.
  - Use Rockchip's vendor kernel for the first prototype, because hardware encoding is supported there.
  - Eight phases (0 to 7), about 30 weeks full time, each ending in a gate test: scope, Linux and board bring-up, boot and device tree, one camera on MIPI CSI, hardware encode, dual camera streaming, my own application, product hardening.
  - Main free learning source: Bootlin's embedded Linux and kernel training slides, plus Radxa docs, the kernel rkcif docs and Collabora's Rockchip posts.
  - The first two weeks are planned day by day in section 8 of the roadmap.

## Things that were NOT confirmed (please verify with a web search before relying on them)
- Whether the RK3588 hardware video encoder is in mainline Linux. Only decoder support and camera-capture patches were confirmed.
- A report that the main `rockchip-linux/mpp` GitHub repository was taken down after a DMCA complaint in December 2025, with a fork at `HermanChen/mpp`. It came from an Arch Linux package page and could not be checked.
- The processor comparison figures (encode limits, ISP sizes, price ratio). They came from vendor-side articles.
- The week estimates and gate criteria are planning estimates, not sourced facts.

## Open questions still waiting for my answer
- Is an RK3588 dev board right for learning, or has my team already chosen a processor?
- Resolution, frame rate and delay targets, number of viewers, whether the two cameras must be time-synchronised, whether video is recorded on the device, and whether this is a prototype or a shipped product. (Section 7 of the roadmap lists these.)

## How I want you to work
- Start by reading `roadmap.md`, then ask me which phase I am in and what I have done so far. Keep questions short.
- Teach step by step: explain the concept, then give exact commands or code, then tell me how to check it worked.
- When something depends on current facts (board images, kernel versions, package names), search the web first and cite sources.
- Keep a running list of decisions and measurements so I can save them in my notes.
- Save finished work as files I can put in my repo (markdown for notes, source files for code).

My first request in this new chat: ______ (fill in, for example: "I am starting week 1 of the roadmap, guide me through day 1" or "help me choose the processor for the product").
