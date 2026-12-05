# Open IAM P&I LOGA Adapter

<!--
**Rolle:** Rang 6 der Source Precedence — verweist auf die kanonischen
Quellen, dupliziert sie nicht. Regeln: Baseline-Regelwerk
`modul-02-harness-bootstrap.md` §Ziel-Form: Projekt-README.
Hinweis: Die repo-lokale Source Precedence in harness/README.md führt die Projekt-README auf Rang 7.
-->

**Projektstatus:** Spezifikationsphase (Draft). Noch keine lauffähige Adapterimplementierung.

## Was ist Open IAM P&I LOGA Adapter?

Open IAM P&I LOGA Adapter ist eine geplante, eigenständig veröffentlichbare Erweiterung für
[Open IAM](https://github.com/pt9912/open-iam). Sie bindet [P&I LOGA](https://www.pi-ag.com/)
als führende Identitätsquelle über einen noch zu bestätigenden Scout-Webservice an.

Ziel ist die automatisierte Übernahme von Personalbeständen für den Identitätslebenszyklus, ohne manuelle
Dateiübertragung und ohne Änderungen im HR-System. Der Adapter soll als Bibliothek in eine Open-IAM-Installation
integriert werden können, ohne eine eigene Server-Runtime oder Datenbank zu benötigen.

## Was kann ich heute tun?

<!--
Regeln dieser Sektion: ehrlicher Ist-Stand — was **jetzt** läuft, nicht was
geplant ist. Keine Erfolgsmeldung ohne lauffähigen Beleg.
-->

- Den fachlichen Entwurf im [Lastenheft](spec/lastenheft.md) nachvollziehen und prüfen.
- Die [Spezifikation](spec/specification.md) und die [Architektur](spec/architecture.md) diskutieren.
- Die vorgesehenen Harness-Werkzeuge über das Root-Makefile aufrufen.

```bash
make help
make gates
```

Ein produktiver Personalabruf, eine veröffentlichte Adapterbibliothek und eine nachgewiesene
Kompatibilitätsmatrix stehen noch aus. Lokale Testdoubles und separate Live-Tests sind Teil des geplanten Lieferumfangs.

## Warum Open IAM P&I LOGA Adapter?

P&I LOGA verwaltet Personaldaten, die für die Steuerung des Identitätslebenszyklus relevant sind.
Open IAM soll diese Daten als führende Quelle nutzen können, ohne dass der Betreiber regelmäßig Dateien
exportieren und übertragen muss.

Das eigenständige Adapterprojekt ermöglicht eine vom Open-IAM-Kern getrennte Entwicklung und Veröffentlichung.
Lokale HTTP-Testdoubles sollen reproduzierbare Builds ermöglichen. Die Produktabnahme benötigt zusätzlich
einen autorisierten P&I LOGA-Testmandanten mit synthetischen Daten.

## Kerngedanke

P&I LOGA bleibt das führende HR-System. Der Adapter liest den Personalbestand über den Scout-Webservice (Kandidat) und
stellt ihn über
den öffentlichen Quellvertrag `IdentitySource` als vollständigen Snapshot für Open IAM bereit.

```mermaid
flowchart LR
    HR[P&I LOGA] -->|HTTPS / Report| Adapter[Open IAM P&I LOGA Adapter]
    Adapter -->|IdentitySource / SourceSnapshot| IAM[Open IAM]
```

Die fachliche Verantwortung für Mapping, Identitätsabgleich, Freigaben, Lebenszyklusentscheidungen und
Provisionierung verbleibt bei Open IAM. Schreibende Zugriffe auf P&I LOGA gehören nicht zum initialen Lieferumfang.

Die technischen Details sind in der [Spezifikation](spec/specification.md) und der
[Architektur](spec/architecture.md) beschrieben.

## Was macht es vertrauenswürdig?

<!--
Gates: welche Sensors laufen — nur existierende nennen; halluzinierte
Gates sind die häufigste Form von Harness-Lüge, Baseline-Regelwerk
`modul-13-quality-gates.md`.
-->

- **Prozess:** [AGENTS.md](AGENTS.md) (Hard Rules), [Harness](harness/README.md) (Source Precedence, Gates).
- **Verträge:** [Lastenheft](spec/lastenheft.md) (`LH-*`-IDs mit Akzeptanzkriterien).
- **Gates:** In der Referenzvorlage bindet `make gates` `environment-check`, `baseline-verify` und `docs-check-host`
  ein.
  Ein erfolgreicher Lauf ist noch nicht nachgewiesen; adapterspezifische Code- und Test-Gates stehen aus.
- **Auditierbarkeit:** Entscheidungen in [docs/plan/adr/](docs/plan/adr/), Planung in
  [docs/plan/planning/](docs/plan/planning/). Die [Roadmap](docs/plan/planning/in-progress/roadmap.md)
  dient als Einstieg in die weitere Planung.
- **Testbarkeit:** Port-Contract-Tests und lokale HTTP-Integrationstests und Live-Tests gegen einen
  P&I LOGA-Testmandanten sind vorgesehen.
- **Lizenzabgrenzung:** Die Veröffentlichung unter MIT ist vorgesehen. P&I LOGA bleibt ein externes HR-System.
  API-Nutzungsbedingungen und Zugangsrechte sind vor Freigabe zu prüfen.

Weiterführende externe Dokumentation: [P&I Produktübersicht](https://www.pi-ag.com/okosystem) und
[Scout-Ausgabeformate](https://www.ekom21.de/loesungen/p-i-logaall-in/).

Der offizielle Webservice-Vertrag, die Authentifizierung und ein realer Testmandant fehlen noch.
