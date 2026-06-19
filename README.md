# Printer Queue Rescue Card

Clear a stuck print job and restore printing with a calm queue-first checklist that uses official sources and avoids risky firmware or hardware actions.

## What it does
- Safely clears stuck print queues at the software level before touching hardware
- Separates queue, connection, document, and printer-state symptoms with a triage approach
- Guides users to official printer-maker, OS, or IT support sources only
- Prepares concise escalation notes for IT or manufacturer support

## Example scenarios

**1. Windows queue full of stuck jobs**
> 👤 "My Windows 11 print queue is stuck with 15 jobs. Nothing prints and I can't delete them."
> 🤖 Step-by-step rescue flow: Stop Print Spooler → Clear spool directory → Restart Spooler. Includes PowerShell one-liner and safety warnings.

**2. Urgent contract keeps jamming on one page**
> 👤 "I need to print an urgent 30-page contract but my printer keeps jamming on page 7."
> 🤖 Diagnostic checklist: check paper type settings, clean rollers. Generates a split-print plan (pages 1-6, then 7 alone with manual feed, then 8-30) with driver override instructions.

**3. 期末论文打印疯狂卡纸**
> 👤 "期末要打印50页论文，家用的惠普打印机突然疯狂卡纸。每次打一半就卡，浪费了10张纸了。怎么快速解决？"
> 🤖 卡纸自救步骤：断电等1分钟→打开所有挡板取出碎片→重新抖整齐装纸→运行打印头对齐/清洁程序→不行就去大学城打印店。关键：不要用蛮力撕，碎纸留在机器里会越卡越严重。
