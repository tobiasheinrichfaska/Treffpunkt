# Auftrag: Wire-Wort „Treffpunkt voll“ auf `relay-voll` umstellen

> Nachricht aus der Arbeit am Paket `device-sync` (2026-12-07, Sitzung mit Tobias). Klein, eine Wort-Änderung.

## Was und warum

Das Paket `device-sync` (gemeinsamer Relay-Client, Protokolldokument `docs/relay-protocol.md` dort, Punkt 9) beschreibt
den Fehler „das ganze Relay kennt schon die Höchstzahl an Geräten (`devicesTotal`)“ mit einem **neutralen Wort**:

| Wort (Wire) | Name im Paket | Status | Klasse |
| ----------- | ------------- | ------ | ------ |
| `relay-voll` | `relay-full` | 503 | refused (viel später noch einmal versuchen) |

Der Treffpunkt sendet dafür heute `treffpunkt-voll` (`src/treffpunkt.ts`, Fehlertabelle, Zeile um 147). Das Paket
darf den Produktnamen nicht in seinen öffentlichen Dateien tragen; deshalb wurde am 2026-11-22 `relay-voll` festgelegt.
Der Treffpunkt ist die **einzige bekannte Stelle**, an der der echte Server vom Protokolldokument abweicht.

## Wirkung ohne die Änderung

Der Client im Paket kennt `treffpunkt-voll` nicht und liest die 503 als `unavailable` (später erneut versuchen, kein
Token). Nichts bricht; er kann nur „Relay voll“ nicht von einem gewöhnlichen Ausfall unterscheiden. Bestätigt gegen
den echten Treffpunkt (Paket-Test `tests/relay-real/client.real.test.ts`, `devicesTotal` auf 1 gesenkt).

## Zu ändern

1. `src/treffpunkt.ts`: Schlüssel `'treffpunkt-voll'` der Fehlertabelle → `'relay-voll'` (Status 503 und Text bleiben).
2. `src/grenzen.ts`: Kommentar zu `devicesTotal` („`treffpunkt-voll`“) nachziehen.
3. `tests/aufnahme.test.ts`: erwartetes Wort anpassen.
4. `docs/schnittstelle.md`: Wort in der Fehlertabelle ersetzen.

## Zu bedenken

- **Reihenfolge beim Rollout:** Alte Apps, die das alte Wort kennen, lesen das neue als unbekannte 503. Der Paket-Client
  behandelt beides als `unavailable`, es gibt also keinen Bruch; die Umstellung kann jederzeit mit dem nächsten Image
  kommen.
- Danach im Paket-Repo prüfen: `npm run test:relay-real` (Umgebungsvariable `RELAY_REAL_PATH` zeigt auf dieses Repo),
  die „bekannte Abweichung“ in `tests/relay-real/conformance.real.test.ts` und Punkt 9 im Protokolldokument können dann
  entfallen. Bitte dem Paket-Repo Bescheid geben, wenn das Wort umgestellt ist.
