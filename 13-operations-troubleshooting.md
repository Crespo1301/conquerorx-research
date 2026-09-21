# Operations & Troubleshooting Log

Living record of real ConquerorX incidents observed at Kings Seaport, with
diagnosis and resolution. Both a reference (what does this alert mean?) and
an incident log (has this happened before? how often?).

## How to use this doc

**When something goes wrong on a shift:**

1. Scan the "Known incident patterns" section for a match by symptom.
2. If found, follow the diagnosis + resolution steps.
3. If not found, log it in the "New incidents" section at the bottom with
   as much detail as you can capture (time, lanes involved, what the guests
   were doing, exact error text).
4. Later, someone (Carlos + Claude) turns new incidents into new "Known
   patterns" as we learn what they mean.

**Field entry template:** copy into a new incident:

```markdown
### Incident: <one-line summary>
- **When:** YYYY-MM-DD HH:MM ET
- **Lanes / terminals:** e.g. lanes 13-14, front desk terminal 1
- **Symptom:** what did staff / guests see
- **In-progress activity:** who was on those lanes doing what
- **Exact message text (if any):** verbatim
- **Duration:** how long from onset to normal
- **Recovery action:** what fixed it (or "self-recovered")
- **Guest impact:** none / minor / had to comp
- **Follow-up:** what still needs to happen (ticket to QubicaAMF, etc.)
- **Diagnosis (added later):** root cause once known
```

---

## The comm chain (authoritative)

Mapped from `Conqueror-2-386.html` (TCS Overview) and the DLL family under
`Qbk.Lanes.*`.

```mermaid
sequenceDiagram
    participant Console as Score Console (BES X)
    participant Pinsetter as MAG 3 Pinsetter
    participant Bowler as Bowler Console
    participant BA as BowlingAgent<br/>(ports 5130/7014)
    participant MxSvc as MxSvc<br/>(Matrix Config)
    participant CS as ConquerorServer
    participant FD as Front Desk<br/>(Conqueror.exe)

    Note over Console,Pinsetter: Normal operation
    Console->>BA: heartbeat (every N seconds)
    BA->>MxSvc: lane state sync
    MxSvc->>CS: lane state update
    CS->>FD: lane grid tile refresh

    Note over Pinsetter,BA: Fault detection paths
    Pinsetter->>BA: auto-signal error (intelligent detection)
    Bowler->>Console: presses ball-return "Mechanic Call" button
    Console->>BA: relay bowler call
    FD->>CS: operator presses Mechanic Service

    BA->>MxSvc: raise Trouble Call
    MxSvc->>CS: create TCS record
    CS-->>FD: pop-up "Intervention required on lane N"
    CS-->>Console: siren + flashing lane light
    Note over CS: also: telephone call to mechanic with<br/>synthesized voice message

    Note over Console,BA: No-Comms scenario
    Console--xBA: heartbeat lost (N missed pings)
    BA-->>MxSvc: mark lane offline
    MxSvc-->>FD: lane tile shows "No Comms"
    Note over Console: Watchdog timer fires<br/>(~5-15 seconds)
    Console->>Console: auto-reboot
    Console->>BA: reconnect after reboot
    BA->>MxSvc: lane back online
```

## Known incident patterns

### Pattern A: "No comms" on a pod, both lanes reset together

**Symptom:** two paired lanes (e.g. 13/14, 15/16) show "No Comms" simultaneously
in the front-desk lane grid, then their score consoles reboot on their own.

**What's happening:** the pod's score console lost heartbeat with the
BowlingAgent daemon on the server, hit its watchdog timeout (~5-15 seconds
of missed pings), and rebooted itself as a recovery. This is built-in
QubicaAMF behavior, not a bug, it's the console's "I've lost my brain,
restart" reflex.

**Comm chain that was interrupted:**
```
Score console → Q2A protocol → BowlingAgent (server 5130/7014)
             → MxSvc → ConquerorServer → Front-desk UI
```

**Most likely root cause, ranked:**

1. **Network glitch or physical UTP cable damage on the pod's cable/switch:**
   Two paired lanes share a network run; a flap or bump takes both
   down. Self-recovers when link returns. **Confirmed at Kings on
   2026-08-26** (incident C1): a UTP cable powering SuperTouch #13
   had been routed under the ball return motor at initial assembly
   and gradually worn through, causing intermittent link loss that
   damaged both the SuperTouch and the 5HD HUB. When Pattern A
   repeats on the same pod, inspect the cable routing for contact
   with moving mechanical parts before assuming it's a switch flap.
2. **Console hard-locked:** bad game state (weird pinfall pattern) froze the
   console. Watchdog kicked in.
3. **Pinsetter fault:** jam trip or overcurrent → pinsetter controller
   reboots → score console loses hardware → resets.
4. **Power dip on the pod:** a lone pod power blip.
5. **BowlingAgent hiccup on the server:** GC pause or brief crash. Would
   affect more pods, so less likely if only 13/14.
6. **Working Copy sync at wrong time:** very rare mid-shift.

**Immediate action:**

1. Give it 60-90 seconds, consoles usually reconnect on their own.
2. Verify in the lane grid that 13/14 return to "Ready" or "In Session".
3. Check with guests on the lanes, did their session/scores restore?
   (They usually do; scores are persisted server-side.)
4. If TCS (Trouble Call System) fired, dismiss / resolve those tickets.

**Follow-up if repeated (>1× per week on the same pod):**

- Ask maintenance to inspect the pod's network cable and switch port.
- Ask maintenance to inspect the pinsetter for intermittent faults.
- File a QubicaAMF support ticket including the SystemLog entries around
  the incident times.

**How to check the logs (needs SQL access):**
- Table: `SystemLog` (in the ConquerorX DB, populated by `qsp_log_insert`)
- Filter by timestamp ± 2 minutes of the incident
- Look for entries mentioning "lane 13", "lane 14", "heartbeat", "no comms",
  "reconnect"
- Also check `LaneHistory` for state transitions (OFF → ON) on 13/14
- `C:\ProgramData\QubicaAMF\BowlingAgent\Logs\` on the server for BA-side
  connection logs

**First observed:** 2026-08-24 mid-shift at Kings Seaport (see incident C1
below). **Root cause confirmed 2026-08-26:** worn UTP cable under
ball return motor. Parts replaced, cable rerouted, back in service.

**Escalation thresholds:**

| Frequency | Response |
|---|---|
| Once a month, self-recovers | Note in shift log, no ticket |
| Same pod > 1× per week | Maintenance check on that pod |
| Multiple pods same day | Server-side issue, file QubicaAMF ticket |
| Session data lost | File QubicaAMF ticket immediately |

---

### Pattern B: Terminal shows "Connection to Conqueror server missing"

**Symptom:** front-desk / back-office terminal can no longer talk to the
server. Shows a persistent error dialog or the app just closes.

**Cause:** either MxSvc, ConquerorServer, or the network between terminal
and server is down.

**Immediate action:**

1. Wait 30 seconds, brief service restarts happen.
2. Ping the server IP from the terminal (Command Prompt: `ping <server-ip>`).
3. If ping fails → network/switch issue.
4. If ping works but Conqueror still errors → server-side service issue.
   On the server:
   - Check Windows Services: `MxSvc` and `MSSQL$CONQUERORX` should both be
     "Running".
   - If not, restart via `RestartServices.exe` (in an elevated PowerShell,
     from `C:\QDesk\Bin\ConquerorServer\`).
5. If services restart cleanly but the error persists, restart the server
   PC, MxSvc has a startup dependency on SQL Server that can get out of
   order.

**Never known to happen without a root cause.** If it happens, log it.

---

### Pattern C: Cloud connection lost

**Symptom:** notification like "Conqueror Server cannot connect to the
Cloud" or "Cloud is temporarily not available".

**What still works locally:** everything, reservations, POS, lane control,
payments. The cloud is only for centralization sync, plugin loading, and
updates.

**What breaks:** new customer signups (if configured to require cloud
validation), cross-center loyalty lookups, CloudPlugin loading, Working
Copy sync of new versions.

**Immediate action:**

- **Wait 5 minutes:** most cloud interruptions are QubicaAMF-side and
  auto-recover.
- Check internet from the server PC (open a browser, load any external
  site).
- Try `QCloudTestConnection.exe` from `C:\QDesk\Bin\ConquerorServer\`: it
  runs a diagnostic to `qcloud.qubicaamf.com`.

**If persistent >30 minutes:** call QubicaAMF support. Local operations can
continue in the meantime.

---

### Pattern D: Reservation import rejected

**Symptom:** the reservation `.xls` upload fails with a "not valid" or
"please specify …" error message.

**Cause:** violates the ConquerorX reservation import contract. All known
error messages and their fixes are documented in
[`08-templates-and-imports.md`](08-templates-and-imports.md#documented-import-error-messages-from-the-en-translation-file)
and the reservations-builder `CHANGELOG.md`.

**Immediate action:** cross-reference the error verbatim to the fixes list.
Common ones:

| Error | Fix |
|---|---|
| "The start date specified in the Excel file is not valid" | Column 0 must be an Excel date serial; also date must be today or future |
| "The lane type specified in the Excel file is not valid" | Column 3 must be `1` (Single) or `2` (Pair) |
| "Please specify the reservation name in the Excel file" | Column 2 must have a non-blank string |
| "Not all the genders specified in the Excel file are valid" | Bowler gender column must be `1` or `2` (0 rejected) |
| "Unable to import reservations in the past" | Date is past-dated, regenerate for today or later |
| "Unable to import reservation because there are not enough bookable lanes" | Assigned lanes don't exist or aren't bookable in ConquerorX for that time |

---

## New incidents

Add new incidents here as they happen. Move them into a "Pattern" section
above once we understand them well enough to write a diagnosis.

### C1: Lanes 13/14 reset with "no comms" then rebooted (RESOLVED)

- **When:** 2026-08-24, mid-shift (twice in the same day, then lanes
  shut down for the night to prevent a third occurrence)
- **Lanes / terminals:** lanes 13, 14
- **Symptom:** lane grid showed "No Comms" on both, then their consoles
  spontaneously started rebooting
- **In-progress activity:** unknown, mid-shift, likely a party bowling
- **Exact message text:** "no comms" (paraphrased from staff report)
- **Duration:** two full reboot cycles before lanes were pulled from
  service
- **Recovery action:** self-recovered on the first two events; then
  lanes taken out of service pending technician
- **Guest impact:** unknown (session state on those lanes not verified
  in the moment)
- **Escalation:** email to Daniel Martines (external technician) on
  2026-08-24; response received 2026-08-25 and 2026-08-26

**Root cause (confirmed by technician 2026-08-26):**

The UTP LAN cable powering **SuperTouch #13** was damaged. When the
pod was originally assembled, the cable had been routed underneath
the ball return motor. Over time the motor gradually wore through
the cable jacket, and this week the conductors finally started
faulting. The faulting cable took down the SuperTouch and cascaded
damage into the 5HD HUB.

**Fix applied:**

- **SuperTouch #13** replaced with a new unit
- **5HD HUB** replaced with a new unit
- **UTP cable** replaced and rerouted underneath the lanes (no longer
  in contact with the ball return motor)
- Lanes 13/14 back in service, tested and working

**Ops follow-up (Daniel-owned, not ours):** the two replacement
parts (SuperTouch and 5HD HUB) were the site's only spare
inventory. Daniel flagged Jon Stoyer directly to reorder
replacement spares so the next pod failure doesn't leave the site
without stock. Not a CSolutions action item.

**Unrelated technician deliverable (same visit):** new projector
installed over lanes 9/10 and 11/12.

**Pattern relevance:** this is the first confirmed root cause instance
for Pattern A above ("No Comms" on a pod, both lanes reset together)
at Kings Seaport. Root cause #1 in the Pattern A ranking (network
glitch on the pod's cable) was correct in category; the specific
mechanism was a physically-worn UTP jacket, not intermittent link
flap. Update Pattern A guidance to check for cable routing near
moving mechanical parts when diagnosing recurrent pod-level No
Comms.

---

### C2: Lanes 9/10 TCS "Lift Err" (OPEN)

- **When:** 2026-08-27
- **Lanes / terminals:** lanes 9, 10 (same pod that got the new
  projector during the 2026-08-26 C1 visit, see the "Unrelated
  technician deliverable" note above)
- **Symptom:** TCS fired a pinsetter fault on the lift mechanism
  (the mechanical elevator that carries fallen pins from the pit
  back up into the pinsetter)
- **Exact message text:** originally signaled as **"Lift Error 3"**;
  after a physical blockage was found and removed, the code changed
  to **"Lift Error 1"**. The code change itself is notable, it
  confirms the two codes correspond to different fault states along
  the same lift mechanism rather than a static code that persists
  regardless of what's physically wrong. Whether "1" is a
  lesser-severity residual fault or an unrelated second issue is
  not yet confirmed; needs the MAG 3 pinsetter service manual (not
  in our possession, ConquerorX software CHM does not document
  mechanical pinsetter fault codes) or direct technician
  confirmation.
- **In-progress activity:** unknown
- **Duration:** ongoing as of log time
- **Recovery action so far:** a blockage was located and removed by
  on-site staff, which changed the error from Lift Error 3 to Lift
  Error 1, but did not clear the fault entirely
- **Guest impact:** unknown, lanes 9/10 status during the fault not
  captured
- **Diagnosis so far:** this is a mechanical MAG 3 pinsetter fault,
  not a ConquerorX software or network issue, distinct from every
  Pattern A-D above (all of which are comms/connection/cloud/import
  issues). The partial clear from removing a visible blockage
  suggests the lift mechanism was at least partially jammed, but
  Lift Error 1 persisting after that removal means either a second
  obstruction, a mechanical fault in the lift motor/belt/chain, or
  a limit switch that isn't resetting cleanly.
- **Next step:** escalate to Daniel Martines (external technician)
  the same way C1 was handled, with the exact code-change sequence
  documented here as context. If QubicaAMF's own pinsetter service
  documentation becomes available to us, add the "Lift Error 1"
  and "Lift Error 3" code definitions here once known.

---

### C3: Lane 9 rear-pin ball-pocket string tangle (OPEN)

- **When:** latest observed shift, exact time intentionally not logged in
  this public repo
- **Lane / terminals:** lane 9
- **Symptom:** a rear pin can fall into the ball pocket and create a
  pin/string tangle. Staff have observed this as a recurring lane-9
  problem rather than a one-off reset delay.
- **Exact message text:** not captured. Unknown whether TCS generated a
  formal fault code during the tangle.
- **In-progress activity:** normal bowling session, details intentionally
  not logged
- **Recovery action so far:** manual staff response. Technician-confirmed
  repair not yet documented.
- **Guest impact:** lane disruption; exact guest details intentionally not
  logged
- **Status:** open. Keep separate from C2 "Lift Err" unless a technician
  confirms the same mechanism or setup issue connects them.

**Working assessment:**

| Category | Status | Evidence / reason |
|---|---|---|
| Mechanical string tension / setup | **Likely** | Supervisor/staff observation: lane 9 strings appear noticeably looser than comparable lanes. Loose string behavior could plausibly make rear-pin movement and tangling less controlled, but this is not a confirmed diagnosis. |
| Pinsetter alignment / pin travel path | **Likely** | The recurring failure starts with a rear pin entering the ball pocket. The pocket, curtain, sweep, string routing, or pinsetter geometry should be compared against a known-good lane. |
| Scoring detection / software | **Unlikely from current evidence** | The reported failure is physical pin/string entanglement. No lane-grid "No Comms", scoring-console crash, or software error has been captured for this incident. |
| Shared pod/network issue | **Unknown / no evidence yet** | Lane 9 shares a physical area with lane 10, but this symptom is lane-specific so far. Do not merge with pod-level comms patterns without lane-grid evidence. |

**Safe supervisor-level checks next occurrence:**

1. Stop guest play and keep hands clear of moving pinsetter parts.
2. Record whether the lane grid shows normal, TCS active, no comms,
   out-of-order, or another exact state.
3. Record whether the scoring console continues responding to touch input.
4. Record whether the ball return continues operating.
5. From a safe viewing position, note which pin entered the ball pocket,
   whether strings look twisted or slack, and whether the tangle clears
   after a normal reset.
6. Compare visually against a known-good lane only while the machinery is
   stopped or safe to inspect. Do not adjust tension or alignment unless
   maintenance or a technician authorizes it.

**Information to capture for maintenance / QubicaAMF:**

- Lane number and recurrence count for the shift
- Exact TCS code or lane-grid warning, if any
- Whether the same rear pin position tangles each time
- Whether lane 10 shows any related behavior
- Photos or video only if Kings management approves the capture and
  storage path; do not commit media to GitHub
- Technician measurement or comparison of string tension against a
  known-good lane
- Technician finding: tension, routing, ball-pocket clearance, pinsetter
  alignment, worn part, or other cause

**Recommended priority:** **High mechanical follow-up.** It may not be as
urgent as a fully dead lane, but recurring pin/string tangles can create
repeat guest disruption and could worsen if the root cause is tension,
wear, or alignment.

---

### C4: Lane 15 right bumper failed to rise (OPEN)

- **When:** latest observed shift, exact time intentionally not logged in
  this public repo
- **Lane / terminals:** lane 15, right bumper
- **Symptom:** right bumper failed to rise. Visual inspection suggested a
  component may have snapped.
- **Exact message text:** none captured.
- **In-progress activity:** normal bowling session. Guests were moved off
  lane 15.
- **Recovery action so far:** lane removed from service for the evening
  after the right bumper did not return to usable behavior.
- **Guest impact:** party was moved to another lane. No guest details
  logged.
- **Status:** open. Do not infer a shared root cause with C5 lane 16
  solely because lanes 15/16 are paired.

**Working assessment:**

| Category | Status | Evidence / reason |
|---|---|---|
| Broken bumper linkage / bracket / support | **Likely** | Staff saw what appeared to be a snapped component, and the failure is isolated to one side of one lane. |
| Rear lock/support mechanism | **Likely** | The symptom is specifically "failed to rise", which can come from the bumper not being physically supported, locked, or guided correctly at the rear. Needs full mechanism inspection. |
| Actuator / motor failure | **Unknown** | We do not yet know whether the motor actuates from the front and whether motion reaches the rear linkage. |
| Wiring / sensor / controller issue | **Unknown** | No lane-grid warning, console warning, or technician test has been captured. |
| Software / ConquerorX reservation behavior | **Unlikely from current evidence** | The reported problem is mechanical bumper movement, not a reservation import or lane-opening error. |

**Safe supervisor-level checks next occurrence:**

1. Keep the lane out of guest use if the bumper cannot fully rise or lower.
2. Record whether bumper commands from the front desk or console attempt
   to move the right bumper.
3. Listen/observe from a safe distance: motor sound, partial movement,
   one-sided movement, clicking, binding, or no response.
4. Compare left bumper vs right bumper behavior on lane 15.
5. Compare lane 15 right bumper behavior against lane 16 or another
   known-good lane.
6. Do not force the bumper rail by hand if a snapped component is
   suspected.

**Information to capture for maintenance / QubicaAMF:**

- Whether the bumper motor/actuator energizes when commanded
- Whether movement starts at the front but fails at the rear
- Whether the right bumper is detached, unsupported, jammed, or blocked
- Whether any front-desk or lane-console warning appears
- Exact component that is broken, once maintenance identifies it
- Whether the lane can safely run with bumpers disabled or should remain
  out of service

**Recommended priority:** **High.** Bumper failures directly affect child
and event play, can create an unsafe or unusable lane, and should stay out
of service until maintenance confirms the rail is supported and moves
normally.

---

### C5: Lane 16 stopped acknowledging throws mid-session (OPEN)

- **When:** latest observed shift, exact time intentionally not logged in
  this public repo
- **Lane / terminals:** lane 16, part of the 15/16 pod
- **Symptom:** lane initially completed several frames, then stopped
  acknowledging throws. Pins stayed knocked down without scoring, ball
  return progression, pin reset, or advancing the game frame. The ball
  return did not work, the pinsetter did not cycle, and the lane console
  did not show an obvious issue; it stayed in a waiting-for-throw state.
- **Exact message text:** not captured.
- **Back-end hardware indicator:** staff observed a metal back-end box
  with power/status indicators and lights 6, 7, and 8 flashing. Public
  EDGE String owner-manual snippets identify LEDs 6, 7, and 8 flashing
  as **Ball Lift is in Safe Mode**, caused by failed calibration, with a
  power cycle listed as the correction. Treat this as a strong lead, but
  confirm against the exact Kings hardware label/manual before declaring
  it final.
- **In-progress activity:** normal bowling session after guests were moved
  from lane 15 due to the right-bumper issue.
- **Recovery action so far:** lane removed from service for the evening
  because it did not return to a usable state.
- **Guest impact:** lane disruption after a party had already moved once.
  No guest details logged.
- **Status:** open and most urgent of this incident set.

**Working assessment:**

| Category | Status | Evidence / reason |
|---|---|---|
| Ball lift safe mode / failed calibration | **Likely** | The exact observed indicator pattern, lights 6-8 flashing on a back-end power/status box, matches public EDGE String owner-manual snippets for "Ball Lift is in Safe Mode" after calibration failed. This also matches the operational symptom: ball return did not progress, pinsetter did not cycle, and Conqueror appeared to keep waiting for a throw. |
| Ball-detect / throw-progression hardware | **Likely** | The lane stopped acknowledging throws and stayed in a waiting-for-throw state. If the ball lift or related sensor path is in safe mode, the lane may never complete the normal thrown-ball sequence that lets scoring, reset, and frame advance continue. |
| Pinsetter communication / lane controller handoff | **Possible secondary effect** | No pin reset or ball-return progression suggests the controller did not complete the normal sequence to command the pinsetter. Current evidence points first to the ball lift/sensor path, not necessarily a failed pinsetter motor. |
| Scoring detection / pin-recognition camera | **Less likely from updated evidence** | Pins stayed down without scoring, but the console also showed no error and the lane behaved as if no valid throw had completed. That points earlier than camera scoring, toward ball lift / throw detection / controller state. |
| Score console frozen / lane UI state issue | **Unlikely from updated evidence** | The console did not display an error, but the symptom was not a visible UI crash. It appeared to remain logically active while waiting for a throw event that never completed. |
| Pod/network issue affecting lanes 15/16 | **Unknown** | Lane 15 had a mechanical bumper issue and lane 16 had a throw-recognition/reset issue. They share a pod, power/network/controller dependencies may matter, but current evidence does not prove a shared root cause. |
| Reservation import / front-desk opening data | **Unlikely from current evidence** | The lane played several frames first, then failed mid-session. That points away from reservation setup and toward live lane hardware/communication. |

**Safe supervisor-level checks next occurrence:**

1. Capture the front-desk lane-grid state before attempting recovery:
   normal, TCS active, no comms, rebooting, out of order, warning icon,
   or no visible warning.
2. Capture the score-console state: responsive or frozen, current frame,
   any warning text, whether bowler input works, and whether a mechanic
   call can be raised.
3. Check the back-end power/status box without opening it or touching
   wiring. Record the exact label on the box and which numbered lights
   are flashing, solid, or off.
4. Note whether the ball return / ball lift operates at all.
5. Note whether the pinsetter attempts any cycle after a throw.
6. Note whether thrown balls are detected by any on-screen indicator,
   sound, or scoring attempt.
7. Compare lane 15 state at the same time, but keep lane 15 and lane 16
   incident records separate unless the lane grid shows a shared warning.
8. Avoid repeated manual cycles if pins, strings, or balls are in an
   unsafe state. Use manager/maintenance escalation.

**Information to capture for maintenance / QubicaAMF:**

- Exact front-desk lane-grid state for lane 16 and lane 15 at the same
  moment
- Exact score-console text, icons, or absence of warnings
- Whether the console is responsive
- Exact back-end box label and LED pattern, especially whether lights
  6, 7, and 8 are flashing together
- Whether ball return / ball lift runs, stalls, or queues balls
- Whether pinsetter cycles manually from authorized controls
- Whether TCS records a call, and its exact error description if present
- Whether any no-comms or reboot behavior occurs
- What recovery actions were attempted and what changed after each one

**Recommended priority:** **Urgent.** This produced a fully unusable lane
after several frames. Updated evidence points most strongly to the ball
lift / throw-progression hardware entering safe mode, with lane-controller
handoff and pinsetter cycling blocked as a downstream effect. Escalate
before returning the lane to guest play.

---

## Supervisor capture checklist for unresolved lane incidents

Use this when the cause is not obvious and the lane is still safe to
observe. Do not use this as permission to modify settings, restart
services, open protected panels, or work inside moving equipment.

| Capture item | Why it matters |
|---|---|
| Lane number and paired lane | Separates lane-specific mechanical problems from pod-level problems |
| Exact lane-grid state | Distinguishes TCS, no-comms, normal-but-stuck, rebooting, and out-of-order states |
| Exact console state | Shows whether the lane UI is alive, frozen, warning, or missing input |
| Scoring behavior | Identifies whether throws are detected, pinfall is read, and frames advance |
| Pinsetter behavior | Shows whether the machine cycles, partially cycles, or never receives the cycle command |
| Ball-return behavior | Separates ball-path/mechanical return trouble from scoring-only trouble |
| Actions attempted | Prevents repeated ineffective resets and gives technicians the sequence |
| Recovery outcome | Shows whether the fault self-cleared, changed codes, or stayed dead |
| Guest impact | Helps managers prioritize without storing guest identities |
| Escalation owner | Keeps maintenance, outside technician, and QubicaAMF responsibilities clear |

## Manager email draft: lanes 9, 15, and 16 follow-up

Subject: ConquerorX / lane follow-up: lanes 9, 15, and 16

Hi team,

I wanted to pass along three lane issues from the latest shift so management
and maintenance have the same notes before the lanes are checked again.

Lane 9 is still having a recurring issue where a rear pin can fall into the
ball pocket and create a pin/string tangle. The main thing we noticed is that
the strings on lane 9 appear looser than comparable lanes, so it would be good
to compare that lane against a known-good lane and confirm whether string
tension, routing, or pinsetter alignment is contributing to the tangle.

Lane 15 had an issue with the right bumper not rising. On visual inspection,
it looked like a component may have snapped, but we did not confirm the exact
part. This likely needs a full check of the right-bumper mechanism before the
lane is used again, especially to see whether the bumper motor is trying to
move and whether the rear support or linkage is still intact.

Lane 16 is the one I would treat as the most urgent. The lane worked for a few
frames, then stopped registering throws. The pins stayed down, the ball return
did not work, the pinsetter did not cycle, and the game did not score or
advance the frame. The lane console did not show an obvious error; it stayed
stuck like it was still waiting for the next throw. We also saw a back-end
power/status box with lights 6, 7, and 8 flashing, which appears to line up
with a ball-lift safe-mode or calibration failure condition. My best read is
that the issue starts around the ball lift / throw-progression hardware, and
the scoring and pinsetter cycle are not happening because the lane never sees
the throw sequence complete.

I am keeping lanes 15 and 16 separate for now. They are paired, so it is worth
checking shared power, network, controller, or pod-related equipment, but the
symptoms were different enough that I do not want to assume one root cause
without maintenance confirming it.

Thanks,
Carlos

## TCS (Trouble Call System): how QubicaAMF designed it

Authoritative content from `Conqueror-2-385.html` through `Conqueror-2-401.html`.

**BES, Bowland, and Bowland-X only.** Older scoring generations don't run
TCS.

### The four actors that raise a trouble call

Per `Conqueror-2-388.html` "Signaling Errors":

| Actor | How they raise a call |
|---|---|
| **MAG 3 Pinsetter** | Intelligent auto-detection. The pinsetter identifies its own problems and raises the alarm directly, cutting out any human. Fastest path. |
| **Bowler** | Presses button on the ball return, OR (on BES lanes) uses the lane console menu. Requires "Mechanic Call" option enabled in Setup → Bowling Setup → Lane Options. Default message: "Lane N, Bowler call". |
| **Operator** | From Lane Status: Mechanic Service → Mechanic Call, enter message, OK. OR from Back Office → TCS → New, select lane, enter voice message, OK. Default message if none entered. |
| **Mechanic** | Doesn't raise, but resolves. Acknowledges via button behind the pinsetter OR via Acknowledge on the telephone. Puts lane into Work in Progress mode. |

### Alarm surfaces that fire

Per `Conqueror-2-389.html` "Alarms and User Warnings":

- **Telephone call** to the mechanic with synthesized voice message describing the error. Repeats until response.
- **Loud-speaker voice message** in the center. Repeats until response.
- **Alarm siren.**
- **Front-desk pop-up:** "Intervention required on lane N" (if pinsetter- or bowler-initiated; toggleable in Setup → Terminal Setup → Preferences).
- **Per-lane light** behind each lane, flashing.
- **General light** above the lanes, indicating an out-of-order lane.

All of the above continue firing until acknowledgement or cancellation.

### Telephone command codes (yes, the mechanic uses a phone)

From `Conqueror-2-401.html`: touch-tone commands the mechanic enters
after picking up the auto-call:

| Key | Command |
|---|---|
| `1` | Acknowledge |
| `2` | Repairs Completed |
| `3` | Cancel Request |
| `4` | Perform a Pinsetter Partial Set |
| `5` | Perform a Pinsetter Full Set |
| `6` | Spot Pins |
| `9` | Record Voice Message |
| `#` | Abort a Command |

### TCS privileges

Per `Conqueror-2-398.html`: permissions granted per staff role:

- Make a New Trouble Call
- Acknowledge a Call
- Complete a Call
- Cancel a Call
- Access TCS Plugin
- Access TCS Setup Plugin

### TCS reports (7 built-in report templates)

From `Conqueror-2-393.html`:

- `TCS.rpt`: master report
- `TCSDownTime.rpt`: lane downtime aggregate
- `TCSErrorPerCenter.rpt`: errors per center (chain-wide view)
- `TCSErrorPerLane.rpt`: errors per lane (which pod fails most)
- `TCSTypeOfErrorPerCenter.rpt`: error-type distribution
- `TCSWorkshop.rpt`: mechanic workshop activity
- `TcsVocalMessages.rpt`: voice-message log

For Kings' opening/closing managers: **TCSErrorPerLane.rpt** is the report
that flags recurring hardware problems (Pattern A escalation from above).

### TCS setup: records retention

Per `Conqueror-2-396.html` "Alarm Checks":

- **Keep Records for _ Days:** configurable retention. Center chooses
  how long TCS history is kept.

## Escalation contacts

Fill in with real Kings-side and QubicaAMF-side contact info once known:

| Situation | Contact |
|---|---|
| Local network / cable issue | Kings maintenance team |
| Pinsetter / lane hardware fault | Kings mechanical team |
| Persistent multi-pod outage | QubicaAMF support |
| Data-loss incident | QubicaAMF support (file with logs) |
| Software bug / crash | QubicaAMF support (build TechSupport bundle first) |

## Building a TechSupport bundle for QubicaAMF

When escalating anything to QubicaAMF:

1. Run `C:\QDesk\Bin\TechSupportClient.exe` (client) or
   `C:\QDesk\Bin\ConquerorServer\TechSupport.exe` (server), one of them
   packages logs + config + a DB snapshot into a zip.
2. Note the incident time in local timezone (QubicaAMF is in Europe / East
   Coast, be explicit).
3. Attach the bundle to the support ticket.

## Reference

- Comm chain and root-cause reasoning: [`03-services-and-processes.md`](03-services-and-processes.md)
- Log source (`qsp_log_insert` → `SystemLog`): [`05-database-schema.md`](05-database-schema.md)
- BowlingAgent details: [`03-services-and-processes.md`](03-services-and-processes.md#running-processes-owned-by-conquerorx-server-role)
