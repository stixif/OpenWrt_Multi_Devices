# OpenWrt_Multi_Devices
für meine aktiven Router

Flint2_gl-mt6000

Beryl_gl-mt3000

Cudy_re3000-v1

## Build-Workflow mit Bereinigung

`openwrt-build-release.yml` kann manuell gestartet werden und läuft sonntags um
04:00 UTC. Der bisherige Workflow für einzelne Geräte-Releases ist stillgelegt.

Ein erfolgreicher Build veröffentlicht je ein Stable-Release und ein Snapshot-
Pre-Release für alle Geräte. Die Sysupgrade-Images liegen einzeln vor; alle
übrigen Dateien sind pro Release in einem ZIP-Archiv enthalten. Die Release Notes
enthalten alle OpenWrt-Commit-Nachrichten seit dem vorherigen Sammel-Release des
jeweiligen Branches; beim ersten Sammel-Release nur den aktuellen Commit.
Das ZIP-Archiv muss wegen des GitHub-Limits kleiner als 2 GiB sein.

Pro Kategorie bleiben die zehn neuesten Sammel-Releases erhalten. Bisherige
Einzel-Releases werden nicht gelöscht.

Zusätzlich bleiben repositoryweit die zehn neuesten Workflow-Ausführungen erhalten.
Ältere abgeschlossene Ausführungen werden mit ihren Artefakten und Logs gelöscht;
laufende Ausführungen bleiben erhalten.
