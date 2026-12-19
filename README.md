# SlateOS Security

> **SlateOS is a fork of [Raye Linux](https://github.com/Raye-Linux) 2.0.** This repository comes from [Raye-Linux/security](https://github.com/Raye-Linux/security), renamed and restyled for SlateOS (grey accent, SlateOS logo). Raye Linux's copyright notices and licences are kept as they were; SlateOS's own changes are under the same licences.

The cybersecurity edition of SlateOS. Work in progress.

SlateOS Security is built on SlateOS (Ubuntu 26.04 LTS, no Snap) and adds what a
security workstation needs: auditing and network tools, forensics, hardening, and a
clean way to keep all of it up to date through Slate Update.

## How it is built

This edition does not fork Slate. It adds to it:

- `packages/` Debian packages for the security tools set and the edition's defaults
  (built like every Slate package, versioned in `debian/changelog`).
- `config/` what the Security image adds on top of the Slate image built by
  [Slate-Inside/iso](https://github.com/Slate-Inside/iso).
- `docs/` the plan, the tool list and the hardening choices, with the reasons.

Updates reach users through the same Slate Update channels: Dev, Beta, Public Beta, Stable.

## Contributing

Work happens on the `dev` branch. Open pull requests against `dev`, one topic per pull
request, with tests where it makes sense. See the Slate handbook:
https://github.com/Slate-Inside/handbook

## License

GPL-3.0, like the rest of SlateOS.
