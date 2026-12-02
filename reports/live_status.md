# swcast-kp-baseline-v0 – Live-Status

**Vorläufig – maßgeblich erst bei N = 365 Tagen (PREREGISTRATION §5).**

Auswahlregel je Lauftag (§6): Es zählt die früheste ERFOLGREICH erzeugte Vorhersage mit `run_start` ≥ 22:00 UTC und gültigem TSA-Beleg vor der Frist. Ein Fehlschlag (MISSED) verbraucht den Tag nicht — ein gelungener Wiederholungslauf desselben Tages zählt dann; ein späterer erfolgreicher Wiederholungslauf NACH dem ersten Erfolg wird dagegen ignoriert.

Noch keine gültige Vorhersage seit Live-Start (kein `forecasts/START.md`).

| Vorlauftag | n (gepaart) | SWPC fehlt | GFZ-Lücke | BSS swcast | BSS SWPC | ΔBSS [95%-KI] | Einordnung |
| --- | --- | --- | --- | --- | --- | --- | --- |
| +1 | 0 | 0 | 0 | nan | nan | +nan [+nan, +nan] | zu wenig Daten |
| +2 | 0 | 0 | 0 | nan | nan | +nan [+nan, +nan] | zu wenig Daten |
| +3 | 0 | 0 | 0 | nan | nan | +nan [+nan, +nan] | zu wenig Daten |

## Eingangsdrift (nur beschreibend, kein Erfolgskriterium)

Mittelwert der Tag+1-Hauptmodell-Merkmale über alle Live-Läufe mit gültigem L1 gegen `scaler_mean`/`scaler_scale` aus dem Training (PREREGISTRATION §9: rein beobachtend, ändert `swcast-kp-baseline-v0` nicht). Großes |z| kann z. B. auf eine anders kalibrierte aktive rtsw-Sonde hindeuten (siehe `l1_source` je Lauf).

| Merkmal | n | Mittelwert live | scaler_mean | scaler_scale | z |
| --- | --- | --- | --- | --- | --- |
| `persistence` | 113 | 3.0118 | 2.7849 | 1.3618 | +0.1666 |
| `recurrence` | 113 | 2.8496 | 2.7779 | 1.3658 | +0.0525 |
| `climatology` | 113 | 0.1442 | 0.0737 | 0.0407 | +1.7340 |
| `l1_bz_gsm` | 113 | 0.0879 | -0.0376 | 2.6466 | +0.0474 |
| `l1_by_gsm` | 113 | -0.0015 | -0.0680 | 3.4846 | +0.0191 |
| `l1_speed` | 113 | 415.2639 | 423.6772 | 98.2150 | -0.0857 |
| `l1_dyn_pressure` | 113 | 628473.9899 | 1027266.9654 | 815463.5142 | -0.4890 |
| `l1_newell` | 113 | 3175.4530 | 3585.9968 | 3161.7895 | -0.1298 |
