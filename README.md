# OpenWrt_Multi_Devices
für meine aktiven Router

Flint2_gl-mt6000

Beryl_gl-mt3000

Cudy_re3000-v1

## Build-Workflow mit Bereinigung

`openwrt-build-release.yml` kann manuell gestartet werden und läuft sonntags um
04:00 UTC. Der bestehende Build-Workflow bleibt ebenfalls aktiv.

Nach einem erfolgreichen Build bleiben die zehn neuesten vollständigen Build-Sätze
mit allen Geräte-Releases und ihren Dateien erhalten. Unvollständige Build-Sätze
bleiben ebenfalls erhalten. Bisherige Releases ohne Laufzuordnung, auch aus anderen
Workflows, sowie ältere vollständige Build-Sätze werden mit ihren Dateien und
Tags gelöscht. Die Release-Bereinigung der beiden bisherigen Workflows ist deaktiviert.

Zusätzlich bleiben repositoryweit die zehn neuesten Workflow-Ausführungen erhalten.
Ältere abgeschlossene Ausführungen werden mit ihren Artefakten und Logs gelöscht;
laufende Ausführungen bleiben erhalten.
