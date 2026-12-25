# OpenWrt_Multi_Devices
für meine aktiven Router

Flint2_gl-mt6000

Beryl_gl-mt3000

Cudy_re3000-v1

## Test-Build mit pesa1234 (Branch `pesa1234`)

`openwrt-build-release.yml` baut alle Geräte aus
[pesa1234/openwrt](https://github.com/pesa1234/openwrt), Branch
`next-r5.0.0.rss.sfo-sqm.mtk`. Gestartet wird montags manuell:

    gh workflow run openwrt-build-release.yml --ref pesa1234

Alternativ unter *Actions* den Workflow wählen und bei *Run workflow* den Branch
`pesa1234` auswählen. Der eingetragene Zeitplan (montags 04:00 UTC) greift erst,
wenn die Datei im Default-Branch liegt.

Ein erfolgreicher Build legt das Test-Release `Pesa1234_next_5.0.0` als Draft an
(nur mit Schreibrechten sichtbar). Die Sysupgrade-Images liegen einzeln vor; alle
übrigen Dateien sind in einem ZIP-Archiv enthalten. Die Release Notes enthalten
die OpenWrt-Commit-Nachrichten seit dem vorherigen Test-Release, beim ersten oder
nach einem Neuschreiben des Branches nur den aktuellen Commit.
Das ZIP-Archiv muss wegen des GitHub-Limits kleiner als 2 GiB sein.

Die zehn neuesten Test-Drafts bleiben erhalten. Veröffentlichte Releases werden
von diesem Workflow nicht gelöscht.

Zusätzlich bleiben repositoryweit die zehn neuesten Workflow-Ausführungen erhalten.
Ältere abgeschlossene Ausführungen werden mit ihren Artefakten und Logs gelöscht;
laufende Ausführungen bleiben erhalten.
