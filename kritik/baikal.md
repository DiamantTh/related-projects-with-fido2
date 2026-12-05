# Baïkal — Kritik und offene Einordnung

Diese Einordnung betrifft die native Anmeldung an Baïkals Web-Administration. Sie ist von der Anmeldung von CalDAV-/CardDAV-Clients getrennt zu betrachten.

## Belegter Sachstand

- [Issue #628](https://github.com/sabre-io/Baikal/issues/628) fragte 2016 nach optionaler Zwei-Faktor-Authentifizierung für den Admin-Login. Es wurde 2019 geschlossen; der Maintainer schrieb, dass noch jemand die Umsetzung übernehmen müsse.
- [Issue #1042](https://github.com/sabre-io/Baikal/issues/1042) fordert seit 2021 TOTP für die Admin-Seite und ist weiterhin offen.
- [Issue #1462](https://github.com/sabre-io/Baikal/issues/1462) fragte erneut nach nativer MFA für die Web-Administration, einschließlich TOTP und WebAuthn/FIDO2. Es wurde am 4. Dezember 2026 als Duplikat von #1042 geschlossen. Das Issue hat keine Kommentare und enthält keine inhaltliche Antwort oder konkrete Umsetzungszusage.

In den verlinkten Quellen ist keine native TOTP-, WebAuthn- oder Passkey-Anmeldung für die Web-Administration belegt. Die Issues belegen Feature-Anfragen und deren Status, nicht die vollständige Implementierungslage im Quellcode.

## Kritische Einordnung

TOTP ist eine lange etablierte Technik und hätte aus meiner Sicht schon seit Jahren als zweiter Faktor für den Admin-Zugang angeboten werden sollen. Die Anfrage besteht seit 2016 und wurde 2021 erneut gestellt. Dass auch die jüngste Nachfrage ohne inhaltliche Antwort als Duplikat geschlossen wurde, zeigt keine erkennbare Priorisierung oder Roadmap. Es sollte keine unbequeme Nachfrage brauchen, damit diese seit Jahren bekannte Lücke beim Schutz des Admin-Zugangs ernsthaft behandelt wird.

## Eigene Kritik und Ergänzungen

_Hier bleibt Platz für weitere persönliche Kritik, Einordnung oder Ergänzungen._
