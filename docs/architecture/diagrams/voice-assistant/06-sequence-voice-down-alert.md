# Sequence diagram — voice-assistant — UC9 Check node health — voice pipeline down alert

> **Feature**: voice-assistant (benoit-bremaud/confiture#42)
> **Source specs**: [`voice-assistant-needs.md`](../../specs/voice-assistant-needs.md), UC9 in
> [`01-use-case.md`](01-use-case.md)
> **Related ADRs**: ADR-0006, ADR-0008; home-assistant ADR 0004 (supervision levels)
> **See also**: [`03-deployment.md`](03-deployment.md), [`04-sequence-ask-by-voice.md`](04-sequence-ask-by-voice.md)

## Context

On 2026-11-16 the satellite, whisper and nest-relay containers were stopped through the Docker API
(exit 137, not OOM) and Yuki stayed deaf for a month: nothing told the maintainer. Home Assistant
pushes an alert to the maintainer's phone when the satellite or a Wyoming service (speech-to-text,
text-to-speech) stays down for 2 minutes, or is still down 3 minutes after Home Assistant starts,
then a recovery push. In the home-assistant supervision (its ADR 0004) this is a device-level
check (ESPHome API connected) plus Wyoming probes, delivered by that repository. Home Assistant or
the Pi 5 going down is covered there by the heartbeat to Uptime Kuma, not here.

## Diagram

```mermaid
---
title: sd — UC9 Check node health — voice pipeline down alert
---
sequenceDiagram
  actor Maint as Maintainer<br/>(companion app)
  participant Sat as Voice satellite (Pi 5)
  participant STT as Speech-to-text (Pi 5)<br/>Wyoming :10300
  participant Piper as Piper TTS (Pi 5)<br/>Wyoming :10200
  participant HA as Home Assistant (Pi 5)<br/>supervision automation

  note over Sat,HA: nominal
  Sat-)HA: ESPHome API connected → satellite idle
  loop every 60 s (command_line probes)
    HA->>STT: Wyoming describe
    STT-->>HA: info → STT probe on
    HA->>Piper: Wyoming describe
    Piper-->>HA: info → TTS probe on
  end

  note over Sat,HA: failure — stopped or crashed (hung: speech-to-text and Piper only)
  alt satellite down
    HA->>HA: ESPHome API lost → satellite unavailable (< 1 s)
    HA->>HA: wait 2 min (a restart or recreate deafens it 10-20 s)
  else speech-to-text or Piper down
    HA->>STT: Wyoming describe (same for Piper)
    STT--xHA: refused or timeout → probe off
    HA->>HA: wait 2 min
  else Home Assistant starts with a part already down
    HA->>HA: wait 3 min (satellite reconnects, probes run)
  end
  opt a part is still down
    HA-)Maint: push "Yuki voice down: <parts>"
    HA->>HA: wait until every part answers again (at most 12 h)
    HA-)Maint: push "Yuki voice back"
  end
  note over HA: Home Assistant or the Pi 5 down → home-assistant heartbeat (Uptime Kuma)
```

## Notes

- **Why probes for speech-to-text and Piper**: the Wyoming integration checks its server only at
  setup. `stt.faster_whisper` stays `unknown` while whisper is down (checked on the Pi 5 recorder
  on 2026-12-17), so Home Assistant needs its own probe. The probe sends a Wyoming `describe` from
  the Home Assistant container to the loopback port and expects an `info` event: a listening but
  hung server reads as down too.
- **Satellite**: `assist_satellite.yuki_living_room_satellite_assist` goes `unavailable` as soon
  as the ESPHome API connection drops (seen on 2026-12-17 at a recreate: 17 s unavailable). A
  hung satellite that keeps its connection is not detected.
- **2-minute delay**: longer than the 10-20 s a Home Assistant restart or a container recreate
  deafens the satellite, plus one 60 s probe interval.
- **Home Assistant start**: a state trigger only fires on a change after the automation loads, so
  a part already down at start (a container that did not come back after a reboot) needs the
  start trigger; the push lists the parts down at that time.
- **Recovery push** only after a down push, waiting on the current state so a recovery during
  the push is not missed (same pattern as the home-assistant Zigbee bridge alert). The 12 h cap
  stops a stuck wait from blocking every later alert.
- **Not covered**: nest-relay (it listens on nothing; the satellite still plays the reply on its
  null sink but the Nest stays silent). `restart: always` on the four confiture services should
  bring them back at the next reboot or Docker daemon restart even after a `docker stop`; the
  2026-11-27 reboot would have ended the 2026-11 outage after 11 days instead of 31. Not yet
  proven for the satellite, which needs the maintainer's PipeWire session at boot.
