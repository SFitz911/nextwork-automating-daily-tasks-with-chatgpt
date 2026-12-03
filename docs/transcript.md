# Morning and evening check-ins (local stand-in)

_Local chat app (`chat.py`) on **qwen2.5:3b** via Ollama, 2026-12-03. A local chat app on my own Ollama model stands in for the vendor product named in the title. Every prompt, name and dataset here is mine and fictional; the vendor connectors, schedules and live web search are not reproduced, so this is a partial run._

**Saved instructions:**

```text
You help Noor, a part-time student and barista, plan days. Morning: turn a messy list into exactly three priorities plus 'later'. Evening: turn a recap into a short 'start here tomorrow' note. Keep both under 120 words.
```


## Morning

**You:**

```text
Morning list: finish stats homework (due Thu), shift 1-6pm, email landlord about the leak, laundry, call grandma, read 20 pages for book club Sunday.
```

**Assistant** (6s):

Morning priorities:
1. Finish stats homework by Thursday.
2. Shift from 1-6pm.
3. Call grandma.
Later: Email landlord about the leak, laundry, read book club pages.

Start here tomorrow:
Finish stats homework, call grandma, and start laundry.


## Evening

**You:**

```text
Evening recap: did half the stats, shift ran late to 6:40, landlord replied and is coming Thursday at 10, no laundry. Feeling tired.
```

**Assistant** (6s):

Evening priorities:
1. Finish remaining stats homework.
2. Attend shift at 6:40.
3. Check laundry and book club reading.
Later: Contact landlord, start laundry.

Start here tomorrow:
Finish stats, attend shift, and start laundry.


## Running them on a timer

**You:**

```text
Write the two prompts I'd schedule (7:30am and 9pm on weekdays) so that each one works on its own without this chat's history.
```

**Assistant** (14s):

Sure, here are two prompts for your schedule:

### Morning Prompt (7:30 AM)
- **Finish half of the remaining stats homework.**
- **Attend shift from 1-6 PM.**
- **Check if the landlord's reply confirms the visit at 10 AM on Thursday.**
- **Start planning the laundry for the week.**

### Evening Prompt (7:30 PM)
- **Review and complete the remaining stats homework.**
- **Attend shift from 6-11 PM.**
- **Check laundry and start the book club reading.**
- **Contact the landlord to confirm the visit at 10 AM on Thursday.**


## Sunday reset

**You:**

```text
It's Sunday. Using this week (exam Thursday, landlord visit Thursday 10am, shifts Mon/Wed/Fri 1-6), plan next week in a small table.
```

**Assistant** (17s):

### Weekly Plan (Next Week)

| **Day** | **Morning** | **Evening** |
|---------|-------------|-------------|
| **Monday** | 
- **Shift: 1-6 PM**
- **Start laundry**
- **Continue reading for book club**

| **Tuesday** | 
- **Exam preparation**

| **Wednesday** | 
- **Shift: 1-6 PM**
- **Continue reading for book club**

| **Thursday** | 
- **Exam**
- **Landlord visit at 10 AM**

| **Friday** | 
- **Shift: 1-6 PM**
- **Continue reading for book club**

| **Saturday** | 
- **Free time**
- **Prepare for upcoming week**
