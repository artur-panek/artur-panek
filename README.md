# Artur Panek

[Personal website](https://artur.panek.tech/) · [About me](https://artur.panek.tech/about/)

Building across software, electronics and infrastructure. Part-time Electronics Engineer at Formula Electric Belgium.

## Public work

- [ESP32Eduroam](https://artur.panek.tech/work/esp32-eduroam/) — a reusable eduroam/PEAP client for the original ESP32. [Source](https://github.com/artur-panek/esp32-eduroam) · [Release](https://github.com/artur-panek/esp32-eduroam/releases/tag/v1.0.0)
- [ESP32OpenVPN](https://artur.panek.tech/work/esp32-openvpn/) — OpenVPN 3 Core on ESP32, with a private-peer route and tunnel-bound TCP client. [Source](https://github.com/sidelobe-labs/esp32-openvpn) · [Release](https://github.com/sidelobe-labs/esp32-openvpn/releases)
- [RuntimeTruth](https://artur.panek.tech/work/runtimetruth/) — compares Codex runtime settings, permissions and instruction files with a reviewed baseline. It can also verify signed baselines. [Source](https://github.com/sidelobe-labs/runtimetruth) · [PyPI](https://pypi.org/project/runtimetruth/)
- [PowerContract](https://artur.panek.tech/work/powercontract/) — checks oscilloscope CSV captures against electrical limits and timing requirements written in YAML. [Source](https://github.com/sidelobe-labs/powercontract) · [PyPI](https://pypi.org/project/powercontract/)
- [HA Blast Radius](https://artur.panek.tech/work/ha-blast-radius/) — finds Home Assistant entity references before a rename or removal. [Source](https://github.com/artur-panek/ha-blast-radius)
- [HA Forensic Lab](https://artur.panek.tech/work/ha-forensic-lab/) — records Home Assistant events and saves incident timelines for debugging. [Source](https://github.com/artur-panek/ha-forensic-lab)
- [MailForensics](https://artur.panek.tech/work/mailforensics/) — traces outbound email through application logs, Postfix, filters and relays. [Source](https://github.com/artur-panek/mailforensics) · [PyPI](https://pypi.org/project/mailforensics/)
- [route-explain](https://artur.panek.tech/work/route-explain/) — shows which route Linux selects for a flow and the rules and tables involved. [Source](https://github.com/artur-panek/route-explain) · [PyPI](https://pypi.org/project/route-explain/)

RuntimeTruth, PowerContract and ESP32OpenVPN are maintained under [Sidelobe Labs](https://github.com/sidelobe-labs), an independent engineering initiative working across software, electronics and connected systems.

## Engineering notes

- [The clock problem with ESP32 enterprise Wi-Fi](https://artur.panek.tech/notes/esp32-eduroam-clock/) — checking a RADIUS certificate before the board can get time from NTP.
- [Checking power-up timing against a datasheet](https://artur.panek.tech/notes/checking-power-up-timing/) — why comparing scope captures with electrical requirements still often means writing custom scripts.
- [AI agent configuration at runtime](https://artur.panek.tech/notes/ai-agent-config-vs-runtime/) — how to check the settings Codex actually resolves, not just what a config file says.
- [Debugging Linux policy routing](https://artur.panek.tech/notes/linux-routing-kernel-evidence/) — start with a kernel route lookup, then inspect the rules and tables behind it.
- [Home Assistant dependencies and state changes](https://artur.panek.tech/notes/home-assistant-static-vs-runtime/) — why finding configuration references and tracing an event are separate jobs.
- [What Postfix `status=sent` means](https://artur.panek.tech/notes/postfix-status-sent/) — why acceptance by a relay is not proof of inbox delivery.

[Portfolio](https://artur.panek.tech/) · [Engineering notes](https://artur.panek.tech/notes/) · [LinkedIn](https://www.linkedin.com/in/artur-panek-pl/) · [Sidelobe Labs](https://sidelobe.dev/)
