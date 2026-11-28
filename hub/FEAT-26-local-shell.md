# FEAT-26 · Local shell on iPhone and iPad (ios_system), a second mode of Library › Terminal


## Verdict
**One screen, two backends — not a second control.** `Library › Terminal` (`mobile/HostApp/iOS/Terminal.swift`) already
opens a `TerminalScreen` (SwiftTerm, MIT) fed by `TerminalSession`, whose only contract is byte-in/byte-out — today
the one backend is `SSHShell` (2026-11-10: SSH to a Mac). Add a second backend, labelled "This iPhone" /
"This iPad" (`DeviceSSH.noun`, the term this file already uses), that runs commands locally via `ios_system`
(BSD-3-Clause) instead of over SSH. Same Place, same UI genotype, same key bar. No new nav entry.

## Why not the existing SSH terminal alone
- SSH-to-Mac needs the Mac reachable (LAN, Tailscale or the tunnel) at the moment of use — it fails exactly when
  there is no network or the Mac is off, which is the case the offline-first gate exists for.
- a-Shell's reason to exist is running commands with no other device involved. Routing that need through SSH would
  reintroduce the dependency the feature is meant to remove.

## Facts (checked 2026-11-24)
- **proven** (fetched `Package.swift`, github.com/holzschu/ios_system, 2026-11-24): BSD-3-Clause. SPM package, one
  product `ios_system` bundling 11 binary-framework targets (`ios_system`, `awk`, `curl_ios`, `files`, `shell`,
  `ssh_cmd`, `tar`, `text`, `mandoc`, `perl`, `perlA`, `perlB`), all `.binaryTarget` zips off GitHub Releases, zero
  source dependencies. `ls cp mv rm pwd mkdir` etc. come from `files`; the interactive read-parse-dispatch loop
  (pipes, redirects, `cd`, `&&`) comes from `shell` — the same piece a-Shell itself runs on. Python, Lua, TeX and
  network tools beyond `curl` (no `ping`/`dig`/`nslookup`) are separate repos, not in this package: **out of scope for P1**.
- **proven** (read `shared/SSHKit/Sources/SSHTerminal/Terminal.swift`): `TerminalSession.send(source:data:)` plus the
  `onData` callback into `view.feed(byteArray:)` are the only contract `TerminalScreen` needs. Nothing in
  `TerminalView`/`TerminalViewDelegate` (SwiftTerm) is SSH-specific — only `SSHShell` is.
- **proven** (`shared/SSHKit/Package.swift` header comment): this project already fetches MIT/Apache/BSD Swift
  packages straight from GitHub with no company in the path (`swift-nio-ssh`, `swift-crypto`, `SwiftTerm`).
  `ios_system` is the same shape of dependency.
- **untested** The README's manual integration step ("embed, don't link, the frameworks for the commands you need"
  plus copying `Resources/commandDictionary.plist` + `extraCommandsDictionary.plist` into Copy Bundle Resources) was
  written for the pre-SPM path. Since the SPM product bundles all 11 targets under one product name, it is untested
  whether SPM alone embeds all of them (simplest, but pulls in `perl`/`mandoc`/TeX-adjacent binaries not wanted
  yet) or whether per-target embedding is still possible through SPM. The spike settles this.
- **untested** Whether `ios_system`'s thread-per-command model needs the same `DispatchQueue.main.async` hop
  `SSHShell`'s `onData` already uses before touching SwiftTerm's `@MainActor` view.
- **assumed** Recense Guest (`#if GUEST`) gets the same empty stub this file already uses for SSHKit/SSHTerminal —
  a local shell is not a Guest feature either.

## Phases
- **P0 (spike, this spec).** Add `ios_system` as a remote SPM package dependency on the main iOS app target only
  (never the Guest target — mirror the `#if GUEST` stub `Terminal.swift` already uses for SSHKit). No UI. Proves:
  does `CODE_SIGNING_ALLOWED=NO build` succeed, and what actually gets embedded.
- **P1.** `LocalShellSession` (mirrors `TerminalSession`'s shape): starts `ios_system`'s `shell` loop on a background
  thread, bridges its stdout/stderr into `TerminalView.feed` (main thread), keystrokes into its stdin. Wire into
  `TerminalPlace` as a "This iPhone"/"This iPad" row above "Macs", opening the same `TerminalSessionView` shell with
  this backend. Commands: whatever `files` + core `shell` give for free (`ls cp mv rm cd pwd mkdir cat echo grep`,
  pipes).
- **P2.** `curl_ios` (`curl`, `scp` against the same per-device key already used for SSH) and `tar`.
- **P3 (open question).** Python/Lua/network_ios are separate repos with their own size and licence cost —
  pulled in only if on-device scripting is wanted, not just command-running.

## Checks
- P0: `xcodebuild -project mobile/ios/GalleryFiles.xcodeproj -scheme GalleryFiles -destination 'generic/platform=iOS' CODE_SIGNING_ALLOWED=NO build` → BUILD SUCCEEDED. Report the resulting `.app` size delta and which frameworks actually embedded.
- P1: same build check, plus on the iPhone and iPad through iPhone Mirroring (never the simulator): `ls`,
  `cd`, `pwd`, `cat`, and a pipe (`ls | grep`) each do the right thing with the Mac off and Wi-Fi off.
- Regression guard: `grep -n 'Place(id: "terminal"' mobile/HostApp/iOS/Places.swift` still prints exactly one line
  (one control — a local shell is a mode inside it, never a second Place).
- Outside services: GitHub, once, to fetch the SPM package at build time (same as `SwiftTerm`/`swift-nio-ssh`
  already are) — nothing is needed at the moment of use. No command here reaches a company's server except
  `curl`/`scp` when pointed at one (P2).
