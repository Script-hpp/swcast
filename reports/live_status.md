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
| `persistence` | 128 | 2.9844 | 2.7849 | 1.3618 | +0.1465 |
| `recurrence` | 128 | 2.7448 | 2.7779 | 1.3658 | -0.0242 |
| `climatology` | 128 | 0.1422 | 0.0737 | 0.0407 | +1.6848 |
| `l1_bz_gsm` | 128 | 0.0620 | -0.0376 | 2.6466 | +0.0377 |
| `l1_by_gsm` | 128 | -0.2672 | -0.0680 | 3.4846 | -0.0572 |
| `l1_speed` | 128 | 416.7850 | 423.6772 | 98.2150 | -0.0702 |
| `l1_dyn_pressure` | 128 | 580849.4069 | 1027266.9654 | 815463.5142 | -0.5474 |
| `l1_newell` | 128 | 3203.9113 | 3585.9968 | 3161.7895 | -0.1208 |
