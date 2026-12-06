# Windows launcher for this checkout

The launcher lives in the checkout: the Start-menu shortcuts, the Stop shortcut and the
boot entry all point at the files in this folder, so there is one copy to edit and no
installed version to keep in sync. Machine state stays outside the repository.

```
Start-menu "Pi Web" (and the Startup folder's copy)
  -> wscript scripts\windows\pi-web\pi-web-start.vbs   (no window, reports a failure)
     -> scripts\windows\pi-web\start-pi-web.cmd quiet prod
        -> this checkout's production build (bin/pi-web.js)
        -> or the installed npm package @agegr/pi-web ("official")
```

Logs, the run/stop markers and the icon live in `%LOCALAPPDATA%\pi-web` (override that
folder with `PI_WEB_STATE`), so a launcher run from the checkout never writes into it.
Keep the scripts CRLF — `.gitattributes` enforces that for this folder.

## Shortcuts on this machine

| What | Shortcut | Points at |
| --- | --- | --- |
| Start | `…\Start Menu\Programs\Pi Web.lnk` | `wscript.exe "…\scripts\windows\pi-web\pi-web-start.vbs"` |
| Stop | `…\Start Menu\Programs\Pi Web (Stop).lnk` | `…\scripts\windows\pi-web\stop-pi-web.cmd` |
| Boot | `…\Start Menu\Programs\Startup\Pi Web.lnk` | the same VBS as Start |

All three use port 30141. `%LOCALAPPDATA%\pi-web\legacy-installed\` holds the copies
that used to live in that folder (retired 2026-12-06): nothing points at them any more,
and the fixes they carried — the `/open-dev.html` entry, the `/api/web-auth` readiness
probe, the per-run stop marker, `shift /1`, the PowerShell array return — were merged
back into this folder first.

Related: [the fork's own notes](../../../docs/fork-status.zh-CN.md).

## `start-pi-web.cmd`

```
start-pi-web.cmd [port] [quiet] [fork|official] [dev|prod] [rebuild] [nobuild] [dry] [help]
```

| Argument | Meaning |
| --- | --- |
| *(none)* | fork, prod mode, port 30141 |
| `<port>` | any non-keyword argument is the listen port (1-65535) |
| `quiet` | no console output of its own; output goes to `pi-web-<port>.log` (the shortcut hides the window through the VBS, not through this flag) |
| `fork` | the checkout below (default) |
| `official` | the npm package `@agegr/pi-web` on PATH |
| `dev` | `next dev` in the checkout: hot reload, no build, one instance per checkout (Next's `.next/dev/lock`); opens `/open-dev.html` |
| `prod` | serve the checkout's last production build through its own `bin/pi-web.js` (default) |
| `rebuild` | run the production build first (implies `prod`); refuses while a dev server holds the lock |
| `nobuild` | start the existing production build even when the checkout is newer (skips the automatic rebuild) |
| `dry` | print the resolved target/mode/port/fork/log and exit |

| `help` | usage |

**`prod` rebuilds by itself when the checkout is newer than `.next\BUILD_ID`.** The
build bakes `web v…` / `pi v…` into the app, so a stale build keeps showing the
previous release's numbers in the header while the checkout is already newer. The
launcher compares `app`, `components`, `hooks`, `lib`, `public`, `proxy.ts`,
`next.config.ts`, `package.json`, `package-lock.json` and `tsconfig.json` against
`BUILD_ID` (test files excluded) and builds first when any is newer; a missing build
always builds. `nobuild` skips the check, `rebuild` forces it.


The checkout folder is `F:\documents\software\pi-web-gui` by default; override it with
the `PI_WEB_FORK` environment variable or by editing the `FORK` line. Every internal
variable is reset at the start, so a same-named variable in the caller's environment
(`PORT`, `LOG`, `TARGET`, ...) cannot change what the launcher does.

Behaviour worth knowing:

- A port that is already in use is never replaced: the launcher prints what holds it
  (this fork / the installed official package / something else), repeats the shared-data
  warning, opens the browser and exits with code 100 (which the VBS reads as "already
  running").
- Port discovery reads `Get-NetTCPConnection -LocalPort <port>` and accepts a zero remote
  port; it does not depend on `netstat` or the reported `State`, both of which can be
  blank for a working loopback listener on this Windows installation. A stale Pi Web
  process with no listener is reported with the exact stop command.
- One log per port in `%LOCALAPPDATA%\pi-web` (`pi-web-<port>.log`), so a second instance never truncates or locks
  the first one's log. Argument errors before the port is known go to
  `pi-web-launcher.log`. Launcher lifecycle messages always go to
  `pi-web-launcher.log`, so a repeated click never writes into a running server's log.
- `prod rebuild` needs `NODE_OPTIONS=--max-old-space-size=8192` on this machine; the
  launcher sets it for the build (8 GB is the V8 old-space limit, not total RAM).
- `open-when-ready.cmd <port>` waits for the server to answer over HTTP (not merely for
  a bound socket) before opening the browser, and notes a timeout in the port's log.

## `stop-pi-web.cmd [port] [force]`

Resolves the port listener and also scans Node processes for this checkout's Pi Web
server and for the matching `next dev -p <port>` process tree. It therefore still finds
and stops stale `start-server.js` and Turbopack workers when the listening socket has
already closed. The helper ends every process in the computed tree, checks that no Pi Web
Node process remains, and reports failure if cleanup was incomplete. A port held by an
unrelated process is refused with the exact override:
`stop-pi-web.cmd <port> force`. Forced termination means running agents are not shut
down gracefully.

## Two instances at once

The two servers share `~/.pi`. Reading history is safe; two *writers* on one session
file are not, and the running/finished status is per server, not ownership. So: never
send, rename, delete or branch the same live conversation in both servers. For a second
instance that is genuinely isolated, point it at another agent directory with
`PI_CODING_AGENT_DIR`.

## Why not `npm link`

The fork and the installed package share the same package and command name, so linking
would replace the global `pi-web` and weaken the fallback. It also would not make
`pi-web` run in dev mode: its entry point always serves `.next`. The launcher keeps the
two targets side by side instead (`official` switches back).
