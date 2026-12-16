# Lokale wijzigingen ChoreNest

## 2026-12-16 — Vaste taakdagen per kind (must_days)
Op verzoek van Bas, door Claude.
- Nieuw per kind: `must_days` (0=ma … 6=zo) in child_presence. Instellen via
  Configureren → Kinderen → kind → vinkjes "… — altijd een taak".
- scheduler.rotation_assignments: een kind met een vaste taakdag krijgt die dag
  (als het thuis/beschikbaar is) eerst een dagelijkse taak; welke taak wisselt per dag.
  De overige taken rouleren over de andere kinderen. Zonder must_days is de planning
  precies gelijk aan voorheen (getest over 800 dagen).
- Ingesteld: Dana → ma, di, wo.
- Backup van de oude versie: /homeassistant/chorenest_backup_2026-12-16_voor_vaste_taakdagen
- Let op: een HACS-update/herinstallatie van 1.0.3 overschrijft deze en eerdere lokale
  wijzigingen (ruilen, ophaalsensoren).
