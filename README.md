# Podman Rootless Network Guide

| Driver | Rootless | Host Loopback | Best Use Case |
| --- | --- | --- | --- |
| pasta | Yes | Native | Low-latency Podman 5+ |
| slirp4netns | Yes | User-mode | Legacy fallback |
