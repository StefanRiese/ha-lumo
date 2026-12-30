# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versioning: [SemVer](https://semver.org/).

## [Unreleased]

## [0.5.8] - 2026-12-30

### Added
- Name for the notifications service of Lumo servers with Web Push (`webpush`, which replaces
  `ntfy`). The old ntfy entity becomes unavailable after the server update and can be deleted.

## [0.5.7] - 2026-12-09

### Added
- Grades carry their full date: `full_date` (`YYYY-MM-DD`) in the grades sensor's `courses` and
  in the `lumo_new_item` event of a new grade. Lumo 0.30 and later adds the year that some
  schools leave out („So, 15.11.“); with older servers it is `null`.

## [0.5.6] - 2026-12-09

### Added
- Timetable sensor: the number of lessons today, with the regular timetable of the week
  (periods with times and all lessons) in its attributes, for dashboards that draw a week grid.

## [0.5.5] - 2026-12-09

### Fixed
- Open homework disappeared from the sensor and the to-do list when the same course had a later
  lesson without homework (for example a double lesson with homework and a third lesson on the
  same day). The integration read the portal's overview, which only has the latest lesson per
  course. It now reads the homework of all lessons (`homework?alle=1`) and keeps that of the last
  14 days.

## [0.5.4] - 2026-11-27

### Added
- The version of the Lumo server is shown on the device page of the server (Lumo 0.28 and
  later). (0.5.3 was tagged but never published: its tests failed.)

### Fixed
- The hub kept the address it was set up with in its name, while the server device showed the
  address discovery had found later (for example IPv4 on the hub, IPv6 on the device). The device
  now has the name of the hub, and the name follows when the server moves to another address
  (discovery or reconfiguration). A name you chose yourself is kept.

## [0.5.2] - 2026-11-23

### Added
- The identity (UUID) of the Lumo server is shown as the serial number on the device page of the
  server (Lumo 0.27 and later).

## [0.5.1] - 2026-11-23

### Fixed
- Discovery recognised a server it already had only when the mDNS record carried the server's
  id. It now asks the announced address for the id (`/healthz`) when the record has none, and
  takes over the id for an entry that is still identified by its address. A server set up by its
  IPv4 address is no longer offered again under its IPv6 address.

## [0.5.0] - 2026-11-23

### Fixed
- A slow live update could overwrite what a refresh had found in the meantime, so the next
  refresh announced the same new homework (`lumo_new_item`) a second time. Refreshes and live
  updates now run one after the other.
- Discovery no longer offers a server again when it is announced with its IPv6 address and
  was set up with its IPv4 address (or the other way round). That created a second hub for the
  same server, and every new item was announced twice.

### Changed
- A server is identified by its UUID (`id` in `GET /healthz` and in the mDNS record, Lumo
  0.27 and later) instead of its address: the same server reached by another address (IPv4, IPv6,
  name) is recognised when adding it, in discovery and when reconfiguring. Existing entries take
  over the UUID when they are set up; older servers keep working by their address.

## [0.4.0] - 2026-11-20

### Added
- A second calendar entity with only the exams („Klausuren und Arbeiten“), independent of the
  calendar option, so a dashboard can show both calendars and switch between them.
- A third calendar entity with only the category „Arbeiten“ (class tests, without „Klausuren“).

## [0.3.1] - 2026-11-19

### Added
- The Lumo icon (`brand/`): Home Assistant 2026.3 and later show it for the integration instead
  of the placeholder.
- The icon and status badges in the README.

## [0.3.0] - 2026-11-18

### Added
- Automatic discovery of the Lumo server over mDNS (`_lumo._tcp`). A server that is set up
  already is recognised by address or name and not offered again.

## [0.2.0] - 2026-11-18

### Added
- Binary sensor *Substitutions changed*: on for an hour after new or changed substitution entries.
- Sensor *Next meal* with the list of the next ordered meals.
- Option *Calendar*: show all entries, only exams or no exams.

## [0.1.0] - 2026-11-18

### Added
- First version, moved here from the Lumo repository: one device per child with sensors for
  substitutions, cancellations, open homework and the next lessons, a school calendar, a homework
  to-do list, school meals (with Caseda), connection diagnostics and an update hint. Changes
  arrive live over the event stream; the event `lumo_new_item` fires for new substitutions,
  homework and grades. Grades and marking homework as done are off by default and switched on in
  the integration's options.
