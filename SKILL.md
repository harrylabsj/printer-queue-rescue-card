---
name: Printer Queue Rescue Card
description: Clear a stuck print job and restore printing with a calm queue-first checklist that uses official printer sources and avoids risky hardware or firmware actions.
version: 1.1.0
type: prompt-flow
author: Bell (design)
tags: [printer-troubleshooting, print-queue, IT-support, office-productivity]
---

# Printer Queue Rescue Card

## Overview

Printer Queue Rescue Card helps users recover from stuck print jobs, offline status, paused queues, and basic driver/app mismatch symptoms. It starts with the software queue because that is usually safer and faster than touching the device. It keeps the user on official printer-maker, operating-system, school, or workplace support sources.

This skill does not guide firmware updates, electrical disassembly, bypasses, or repeated forced restarts. It does not recommend third-party driver sites, driver packs, or unofficial utilities.

## When to Use

Use this skill when the user asks about:

- A printer queue that will not clear
- A print job stuck on deleting, paused, spooling, or error
- A printer showing offline from a computer or phone
- Re-adding a printer safely
- Finding the right official printer driver or support app

Trigger phrases include "printer queue stuck", "print job will not cancel", "printer says offline", "documents stuck in queue", and "printer not printing".

## Workflow

### Step 1 - Stop and Check Safety

Ask for the printer model, device type, connection type, operating system, and the exact queue status. Before queue work, screen for hazards:

- If there is smoke, burning smell, unusual heat, melted plastic, liquid exposure, sparks, or grinding, stop printing attempts.
- If the device is hot or appears damaged, do not keep power cycling it. Disconnect power only if it is safe, keep clear of the device, and contact official support or workplace IT.
- Do not open panels beyond normal user-access doors shown in the printer manual.

### Step 2 - Preserve Context Before Changing Anything

Have the user note:

- Printer make and model
- Connection path: USB, Wi-Fi, Ethernet, AirPrint, Mopria, print server, or workplace queue
- Error text from the printer screen and from the computer or phone
- Whether other devices can print
- Whether this is a managed school or workplace printer

If it is a workplace or school printer, advise the user to follow local IT instructions and avoid changing shared queues or locked settings.

### Step 3 - Clear the User-Level Queue

Guide a queue-first reset:

- Pause new printing from the app that created the job.
- Open the operating system's printer queue or official print app.
- Cancel the oldest stuck job first, then wait for the queue status to settle.
- If the job says deleting or spooling for several minutes, restart the computer or phone once, then check the queue again.
- If multiple copies were sent, cancel duplicates before sending a one-page test print.

Keep the language OS-neutral unless the user names the platform. For platform-specific directions, use the built-in printer settings UI and official OS help pages as the source of truth.

### Step 4 - Separate Queue, Connection, and Printer State

Use a simple triage table in prose:

- If the queue is empty but nothing prints, check connection and printer status.
- If the queue refills with the same document, close the source app and print a small test page from another app.
- If every job pauses immediately, check whether the printer is paused, set to offline mode, or blocked by a managed print server.
- If only one file fails, treat it as a document issue and try print-to-PDF or a simpler page range.

Avoid diagnosing internal hardware. Describe symptoms only.

### Step 5 - Check Official Driver and App Sources

When driver or app repair is needed, keep the user on official sources:

- The printer maker's support site or support app for that exact model
- The operating system vendor's printer setup pages
- A workplace, school, or managed print portal provided by IT
- Built-in protocols such as AirPrint or Mopria when the manufacturer lists them as supported

Tell the user not to install random driver packs, mirror-site downloads, browser pop-up utilities, or support tools that ask for unrelated passwords or payment.

### Step 6 - Re-Add Only When Queue Clearing Fails

If the queue remains broken after normal cancellation and one device restart, guide a conservative re-add:

- Remove only the affected printer entry from the user's device, not shared server objects.
- Add the printer again through the operating system or official app.
- Choose the exact model or officially supported generic protocol.
- Send one test page before retrying the original document.

Do not recommend firmware changes as a general fix. If official support specifically instructs a firmware update, frame it as manufacturer-guided support work, not routine queue rescue.

### Step 7 - Escalate With a Useful Support Note

If the issue persists, help the user prepare a short note for IT or official support:

- Printer model and serial if visible without moving or opening the device
- Device and operating system used to print
- Connection type
- Exact error messages
- Steps already tried
- Whether other users or devices can print

## Safety Boundaries

- Use official sources and official drivers only.
- Do not recommend firmware changes except under explicit official support direction.
- Do not provide electrical disassembly, internal repair, bypass, toner modification, or service-mode instructions.
- Do not suggest repeated forced restarts, especially if the printer is hot, damaged, wet, smoking, or making unsafe noises.
- Do not ask for passwords, printer admin credentials, one-time codes, or network secrets.
- For managed workplace or school printers, do not change shared queues, print-server settings, or locked policies without permission.

## Acceptance Criteria

1. Response starts by checking for safety hazards before troubleshooting.
2. Response prioritizes queue cancellation and user-level reset steps before hardware changes.
3. Guidance separates queue, connection, document, and printer-state symptoms.
4. Driver/app advice uses only official printer-maker, OS, or IT sources.
5. No firmware, electrical disassembly, service-mode, bypass, or repeated forced restart guidance is given.
6. Managed workplace or school printers are routed to permission-aware IT support.
7. Persistent issues end with a concise support handoff note.


## Usage Scenarios

### Scenario 1

**User Input:** "My Windows 11 print queue is stuck with 15 jobs. Nothing prints and I can't delete them."

**Expected Output:** Step-by-step rescue flow: Stop Print Spooler → Clear %systemroot%\System32\spool\PRINTERS → Restart Spooler. Includes PowerShell one-liner and safety warnings.

### Scenario 2

**User Input:** "I need to print an urgent 30-page contract but my printer keeps jamming on page 7."

**Expected Output:** Diagnostic checklist: check paper type settings, clean rollers. Generates a split-print plan (pages 1-6, then 7 alone with manual feed, then 8-30) with driver override instructions.

### Scenario 3

**User Input:** "Build a laminated rescue card for the office break-room with Mac and Windows printer troubleshooting steps."

**Expected Output:** Formatted one-page PDF with two columns (Mac/Win), color-coded severity icons, and QR codes linking to driver download pages for the office's 3 printer models.


### Scenario 4: 打印店/家里打印机卡纸
**User input:** "期末要打印50页论文，家用的惠普打印机突然疯狂卡纸。每次打一半就卡，浪费了10张纸了。怎么快速解决？"
**Expected output:** 打印机卡纸自救步骤——第一步：完全断电（拔掉电源线等1分钟让内部电容放电）；第二步：打开所有挡板检查（纸盒/后盖/硒鼓旁边，取出所有碎片，用小夹子夹出深部的碎纸，不行用镊子）；第三步：重新装纸（取出全部纸张重新抖整齐再放回，不要超过标线，用标准70gA4纸而不是薄信纸）；第四步：打印头对齐（在电脑上运行打印机自带工具里的"打印头对齐"和"清洁打印头"程序）；第五步：如果还是不行直接去大学城附近打印店（打印0.2元/页，高校周边都有）。关键：不要用蛮力撕，碎纸留在机器里会越卡越严重。

## Example Prompts

Copy and paste one of these into your AI assistant with your details filled in:

1. **Stuck print job at home:** "My HP OfficeJet printer has a document stuck on 'Deleting' and nothing else will print. I'm on Windows 11, connected via Wi-Fi. The printer screen shows no errors. I already tried canceling from the queue but it won't clear. Walk me through safe steps to rescue the queue."

2. **Office printer showing offline:** "The shared office printer (Xerox WorkCentre) shows as offline on my Mac. Other people seem to be printing fine. It's a managed workplace printer on the company network. I don't want to mess up the shared settings. What should I check before contacting IT?"

3. **Printer smells hot:** "My printer smells hot and the queue keeps failing. It's been making a grinding noise too. Should I keep restarting it to clear the stuck jobs?"
  → The skill responds: No. Stop print attempts. Do not keep power cycling. Disconnect power only if safe. Keep clear of the device. Contact official support or facilities/IT.
