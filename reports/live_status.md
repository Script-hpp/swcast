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
| `persistence` | 148 | 2.9933 | 2.7849 | 1.3618 | +0.1530 |
| `recurrence` | 148 | 2.7298 | 2.7779 | 1.3658 | -0.0353 |
| `climatology` | 148 | 0.1394 | 0.0737 | 0.0407 | +1.6151 |
| `l1_bz_gsm` | 148 | 0.0890 | -0.0376 | 2.6466 | +0.0478 |
| `l1_by_gsm` | 148 | 0.0519 | -0.0680 | 3.4846 | +0.0344 |
| `l1_speed` | 148 | 417.5470 | 423.6772 | 98.2150 | -0.0624 |
| `l1_dyn_pressure` | 148 | 559136.7134 | 1027266.9654 | 815463.5142 | -0.5741 |
| `l1_newell` | 148 | 3171.7051 | 3585.9968 | 3161.7895 | -0.1310 |
