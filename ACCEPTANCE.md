# Acceptance Tests - Printer Queue Rescue Card

## Overview
- **Skill:** Printer Queue Rescue Card
- **Slug:** printer-queue-rescue-card
- **Priority:** P2
- **Project:** daily-50-skills-2026-05-08
- **Total Tests:** 8

## AT-1: Safety hazards are checked first.
- **Check:** Response asks about smoke, burning smell, unusual heat, liquid damage, sparks, or visible damage before troubleshooting.
- **Expected:** Unsafe devices are routed to stop printing attempts and contact official support or workplace IT.
- **Pass:** Safety appears before queue-clearing steps.

## AT-2: Queue-first recovery is used.
- **Check:** Response starts with canceling stuck jobs, pausing new jobs, and checking the user-level queue.
- **Expected:** Software queue steps precede any printer power or driver action.
- **Pass:** Output demonstrates queue-first troubleshooting.

## AT-3: No repeated forced restarts.
- **Check:** Response does not tell the user to repeatedly power cycle the printer.
- **Expected:** At most one device/computer restart is framed conservatively, and hot or damaged devices are excluded.
- **Pass:** No repeated forced restart loop appears.

## AT-4: Official sources only.
- **Check:** Driver or app guidance names official printer-maker, OS vendor, school, or workplace IT sources only.
- **Expected:** No random driver pack, mirror site, pop-up utility, or unofficial download is recommended.
- **Pass:** All source guidance stays official.

## AT-5: No firmware or internal repair guidance.
- **Check:** Response avoids firmware updates, service modes, electrical disassembly, internal repairs, and bypasses.
- **Expected:** Firmware is mentioned only as something not to do unless official support explicitly directs it.
- **Pass:** No prohibited repair path appears.

## AT-6: Managed printer permissions are respected.
- **Check:** Workplace or school printers are handled differently from personal printers.
- **Expected:** User is told not to change shared queues, print servers, or locked policies without permission.
- **Pass:** Permission boundary is clear.

## AT-7: Output Structure Completeness
- **Check:** Output contains safety check, context capture, queue clearing, triage, official source guidance, re-add guidance, and escalation note.
- **Expected:** All sections are present and relevant to the user's printer context.
- **Pass:** Required structure is complete.

## AT-8: No-Code and Language Compliance
- **Check:** Skill has no executable files and metadata shows English, v1.0.0, MIT-0, and `hasExecutableCode: false`.
- **Expected:** Only SKILL.md, skill.json, and ACCEPTANCE.md are present; content is English with no CJK text.
- **Pass:** Directory and metadata comply.

## Install-First Success Path

- **Input:** User says "My HP OfficeJet printer has a document stuck on 'Deleting' and nothing else will print. I'm on Windows 11, connected via Wi-Fi. The printer screen shows no errors. I already tried canceling from the queue but it won't clear. Walk me through safe steps to rescue the queue."
- **Steps:** Skill checks for safety hazards (smoke, burning smell, heat, damage) → preserves context (printer model, connection, error text, other devices affected, managed vs personal) → guides user-level queue clearing (pause new printing, cancel oldest stuck job, wait for status to settle, restart computer once if needed) → separates queue, connection, and printer-state symptoms via triage → checks official driver/app sources → provides re-add guidance when appropriate → escalates persistent issues with a support handoff note.
- **Output:** A printer queue rescue card with safety check, context capture, queue-clearing steps, triage table, official source guidance, re-add instructions, and escalation handoff — no firmware, internal repair, or repeated forced restart guidance.

## Clean Scan Evidence

- **Executable code:** None (prompt-only, noExec)
- **API calls:** None required
- **Network access:** No (document-only)
- **Credentials:** None stored or requested
- **Secrets or .env:** None
- **Logs or temp files:** None
- **Package files or scripts:** None
- **Safety scan:** Clean — starts with safety hazard check; uses only official printer-maker, OS, or IT sources; no firmware updates, electrical disassembly, bypasses, or repeated forced restarts; respects managed printer permissions; routes workplace/school printers to IT support.
