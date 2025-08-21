# Integration Architecture Overview

There are two primary ways to integrate `sdrtrunk`, `rdio-scanner`, and `Scanner-map`. This document outlines the two options, with their respective pros and cons, to help you choose the best setup for your needs.

## Option A: `sdrtrunk` → `rdio-scanner` → `Scanner-map`

In this architecture, `sdrtrunk` sends audio and metadata to `rdio-scanner`. `rdio-scanner` then provides a web interface for listening to the audio, and it also forwards the data to `Scanner-map` for transcription and mapping.

```
+----------+     +----------------+     +---------------+
| sdrtrunk | --> | rdio-scanner   | --> | Scanner-map   |
+----------+     +----------------+     +---------------+
```

### Pros:

*   **Dedicated Listening Interface:** `rdio-scanner` offers a polished web interface specifically for listening to scanner audio, which many users find more intuitive for that purpose than the map-based playback in `Scanner-map`.
*   **Mobile Access:** You can use the `rdio-scanner` mobile apps to listen to your scanner on the go.
*   **Decoupled Components:** This setup separates the listening component (`rdio-scanner`) from the mapping component (`Scanner-map`). You can use `rdio-scanner` independently, even if you decide not to run `Scanner-map`.

### Cons:

*   **Increased Complexity:** This setup involves an additional piece of software, which makes the initial configuration and ongoing maintenance slightly more complex.
*   **More Resource Intensive:** Running an additional service will consume more system resources (CPU, memory).

## Option B: `sdrtrunk` → `Scanner-map`

In this architecture, `sdrtrunk` sends audio and metadata directly to `Scanner-map`. `Scanner-map` handles the audio processing, transcription, and mapping.

```
+----------+     +---------------+
| sdrtrunk | --> | Scanner-map   |
+----------+     +---------------+
```

### Pros:

*   **Simplicity:** With fewer components, this setup is simpler to configure and manage.
*   **Lower Resource Usage:** This option is more resource-efficient as it involves one less service.
*   **Direct Integration:** A direct data flow can potentially lead to lower latency between the radio transmission and its appearance on the map.

### Cons:

*   **No Dedicated Listening UI:** You lose the dedicated listening interface of `rdio-scanner`. Audio playback is still available in `Scanner-map`, but it's integrated into the map markers.
*   **No Mobile App:** You won't be able to use the `rdio-scanner` mobile apps.

## Recommendation

*   **For most users, especially those who want a rich listening experience and mobile access, Option A is recommended.** The added benefits of `rdio-scanner` are often worth the extra complexity.
*   **If you are primarily interested in the mapping and transcription features of `Scanner-map` and want the simplest possible setup, Option B is a good choice.**

The `docker-compose.yml` file that will be provided in the next steps will be configured for **Option A**, as it is the more comprehensive setup. However, the instructions will include information on how to modify it for Option B if you prefer.
