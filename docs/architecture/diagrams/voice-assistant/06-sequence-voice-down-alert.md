# Sequence diagram — voice-assistant — voice pipeline down alert

> **Feature**: voice-assistant (benoit-bremaud/confiture#42)
> **Source specs**: [`voice-assistant-needs.md`](../../specs/voice-assistant-needs.md)
> **Related ADRs**: ADR-0006, ADR-0008; home-assistant ADR 0004 (supervision levels)
> **See also**: [`03-deployment.md`](03-deployment.md), [`04-sequence-ask-by-voice.md`](04-sequence-ask-by-voice.md)

## Context

On 2026-11-16 the satellite, whisper and nest-relay containers were stopped through the Docker API
(exit 137, not OOM) and Yuki stayed deaf for a month: nothing told the owner. Home Assistant now
pushes an alert to the owner's phone when the satellite or a Wyoming service (speech-to-text,
text-to-speech) stays down for 2 minutes, then a recovery push. This is a level-1 check of the
home-assistant supervision (its ADR 0004): Home Assistant is up, one of its voice parts is not.
Home Assistant or the Pi 5 going down is covered by that repository's level-4 heartbeat to Uptime
Kuma, not here.

## Diagram

```mermaid
sequenceDiagram
    participant SAT as confiture-satellite
    participant STT as confiture-whisper (:10300)
    participant TTS as confiture-piper (:10200)
    participant HA as homeassistant (automation)
    actor O as Owner (companion app)

    note over SAT,HA: nominal
    SAT->>HA: ESPHome API connected → assist_satellite idle
    loop every 60 s (command_line probes)
        HA->>STT: Wyoming describe
        STT-->>HA: info → binary_sensor STT on
        HA->>TTS: Wyoming describe
        TTS-->>HA: info → binary_sensor TTS on
    end

    note over SAT,O: failure — a container stopped, crashed or hung
    alt satellite down
        HA->>HA: ESPHome API lost → assist_satellite unavailable (< 1 s)
    else whisper or piper down
        HA->>STT: Wyoming describe
        STT--xHA: refused or timeout → binary_sensor off
    end
    HA->>HA: wait 2 min (a Home Assistant restart or a recreate deafens it 10-20 s)
    opt still down after 2 min
        HA->>O: push "Yuki voice down: <parts>"
    end
    SAT->>HA: reconnected (restart: always, or the owner starts it)
    opt down push was sent
        HA->>HA: wait until every part is back
        HA->>O: push "Yuki voice back"
    end
    note over HA: Home Assistant or the Pi 5 down → home-assistant L4 heartbeat (Kuma)
```

## Notes

- **Why probes for whisper and piper**: the Wyoming integration checks its server only at setup.
  `stt.faster_whisper` stays `unknown` while whisper is down (checked on the Pi 5 recorder on
  2026-12-17), so Home Assistant needs its own probe. The probe sends a Wyoming `describe` from
  the Home Assistant container to the loopback port and expects an `info` event: a listening but
  hung server reads as down too.
- **Satellite**: `assist_satellite.yuki_living_room_satellite_assist` goes `unavailable` as soon
  as the ESPHome API connection drops (seen on 2026-12-17 at a recreate: 17 s unavailable). A
  hung satellite that keeps its connection is not detected.
- **2-minute delay**: longer than the 10-20 s a Home Assistant restart or a container recreate
  deafens the satellite, plus one 60 s probe interval.
- **Recovery push** only after a down push, waiting on the current state so a recovery during
  the push is not missed (same pattern as the home-assistant Zigbee bridge alert).
- **Not covered**: nest-relay (it listens on nothing; replies still play on the satellite's
  null sink but the Nest stays silent). `restart: always` on the four confiture services brings
  them back at the next reboot or Docker daemon restart even after a `docker stop`; the
  2026-11-27 reboot would have ended the 2026-11 outage after 11 days instead of 31.
- **Where it lives**: the command_line probes and the automation are Home Assistant config,
  delivered by the home-assistant repository (durable automations, its ADR 0010); this
  repository owns the design and the compose restart policy.
