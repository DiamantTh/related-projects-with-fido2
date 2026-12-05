# Kalender, Kontakte und DAV

Lizenz dieser Seite: [CC BY-SA 4.0](../LICENSE.md)

CalDAV- und CardDAV-Server sowie Kalender- und Kontaktplattformen. Groupware-Suiten mit breiterem Schwerpunkt bleiben in ihrer passenden Hauptkategorie.

| Projekt | Sprache | Impl. | MFA/2FA | Passwordless | Ausblick | Links |
| --- | --- | --- | --- | --- | --- | --- |
| Baïkal | PHP | Kein Nachweis | Kein Nachweis | Kein Nachweis | Offen | [Site](https://sabre.io/baikal/) · [Code](https://github.com/sabre-io/Baikal) · [MFA #1462 (Duplikat)](https://github.com/sabre-io/Baikal/issues/1462) · [MFA #1042 (offen)](https://github.com/sabre-io/Baikal/issues/1042) · [2FA #628 (2016)](https://github.com/sabre-io/Baikal/issues/628) |

Die beiden verlinkten MFA-Issues betreffen das Login der Web-Administration. #1462 wurde als Duplikat von #1042 geschlossen; #1042 ist weiterhin offen. #1042 fordert TOTP; #1462 nennt TOTP und WebAuthn/FIDO2 ausdrücklich. Das ist von der Anmeldung für CalDAV/CardDAV-Clients getrennt zu betrachten. Für eine native FIDO2-/Passkey-Unterstützung Baïkals liegt in diesen Quellen kein Nachweis vor.

## Kritische Einordnung (offen für Ergänzungen)

TOTP ist eine lange etablierte Technik und hätte aus meiner Sicht schon seit Jahren für den Admin-Zugang angeboten werden sollen. Die Forderung nach zweitem Faktor reicht mindestens bis [Issue #628 aus 2016](https://github.com/sabre-io/Baikal/issues/628) zurück; es wurde 2019 mit dem Hinweis geschlossen, dass noch jemand die Umsetzung übernehmen müsse. [Issue #1042](https://github.com/sabre-io/Baikal/issues/1042) fordert TOTP seit 2021 und ist weiterhin offen. [Issue #1462](https://github.com/sabre-io/Baikal/issues/1462) fragte erneut nach nativer MFA mit TOTP und WebAuthn/FIDO2 und wurde als Duplikat geschlossen, ohne inhaltliche Antwort oder konkreten Umsetzungsplan. Es sollte keine unbequeme Nachfrage brauchen, damit diese seit Jahren bekannte Lücke sichtbar wird.

**Weitere persönliche Kritik oder Ergänzungen:** _Hier offen ergänzen._

---

Hinweis: Diese Markdown-Datei wurde mit Unterstuetzung von KI erstellt und anschliessend anhand der verlinkten Quellen strukturiert. Sofern nicht anders angegeben, stehen die Texte und Listen in diesem Repo unter CC BY-SA 4.0. Fehler, veraltete Angaben oder fehlende Projekte bitte per Issue oder Pull Request melden.
