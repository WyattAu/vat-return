# Changelog

All notable changes to this project are documented here. Format: [Keep a
Changelog](https://keepachangelog.com/); versions follow [semver](https://semver.org).

## [Unreleased]
### Fixed

- ap-kit dependency pinned to =0.1.6 (carries double-entry =0.1.2; the 0.1.12 release missed this second pin).


## [0.1.13] - 2026-12-27

### Changed

- invoice-kit dependency pinned to =2.0.1 (carries double-entry =0.1.2; completes the money-family pin train chain).


## [0.1.12] - 2026-12-27

### Changed

- double-entry dependency pinned to =0.1.2 (money-family pin train; unblocks estate-integration PR #6 chain).


## [0.1.10] - 2026-10-29

### Changed

- Tracks `invoice-kit 1.2.0` (BR-AE-02 enforcement). No behavioural change to this crate.


## [0.1.9] - 2026-10-29

### Changed

- Tracks `invoice-kit 1.2.0` (BR-AE-02 enforcement and the ReverseCharge rate fix). No behavioural change to this crate.


## [0.1.8] - 2026-10-27

### Changed

- Tracks `invoice-kit 1.1.1` (BR-CO coverage constants). The 0.1.6 version race (two agents, same version, divergent pins) meant the index had 0.1.6 with invoice-kit 1.0.3, then 0.1.7 with invoice-kit 1.0.3 (the concurrent agent's). This 0.1.8 carries the converged set: invoice-kit 1.1.1, ap-kit 0.1.5, vat-rules 0.1.1.


## [0.1.7] - 2026-10-27

### Changed

- Tracks `invoice-kit 1.1.0` (VAT-inclusive pricing); the graph's convergence, after 0.1.6 was published twice with divergent pins by two agents in a version race. This release is the converged set: invoice-kit 1.1.0, ap-kit 0.1.5, vat-rules 0.1.1, double-entry 0.1.1.


## [0.1.6] - 2026-10-27

### Changed

- Tracks `ap-kit 0.1.5` (the vat-rules 0.1.1 convergence release). No behavioural change.


## [0.1.5] - 2026-10-27

### Changed

- Tracks `vat-rules 0.1.1`; the graph's convergence pin. No behavioural change.


## [0.1.2] - 2026-10-24

### Changed

- Tracks `ap-kit 0.1.3` and `invoice-kit 1.0.2`; the estate's graph-wide convergence on `double-entry 0.1.1`. No behavioural change.


## [0.1.1] - 2026-10-24

### Changed

- Tracks the invoice-kit 1.0.0 API-stability release (identical surface to
  0.2.1). No behavioural change: the pin move keeps one Invoice type in a
  graph whose consumer already binds 1.0.0.


## [0.1.1] - 2026-10-24

### Changed

- Tracks  (the API-stability release; identical surface to
  0.2.1). No behavioural change: the pin move keeps one  type in a
  graph whose consumer already binds 1.0.0.

## [0.1.0] - 2026-10-07

Initial release.

### Added

- `VatReturn::build`; Boxes 1, 4, 6, 7 from AR invoices and AP bills, Box 5
  derived. Input tax is the deductible portion only; the non-deductible
  portion is expense and its net still counts in Box 7.
- Per-currency refusal, and tax-point filtering that fails loudly on a
  document outside the period.
- Reverse-charge documents contribute net to Box 6 and no tax to Box 1,
  matching what EN 16931 puts on the document; domestic reverse-charge filing
  rules are documented out of scope.
