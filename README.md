# Bellezza – KI-gestützte WordPress-Entwicklung und Deployment

**Projektstatus:** KI-gestützte Websiteumsetzung und technische Bereitstellung Oktober–November 2026; aktueller Produktivbetrieb von Stefan Flotzinger bestätigt (Stand: 17. Dezember 2026).

**Website:** [bellezzakosmetik-in.de](https://bellezzakosmetik-in.de/)

## Projektüberblick

Bellezza ist ein Praxisprojekt zur Umsetzung einer WordPress-Website mit KI-Agenten. Im Mittelpunkt standen die strukturierte Entwicklung von Inhalten, Bildmaterial, Gestaltung und Funktionen sowie die nachvollziehbare Übertragung einer lokalen Entwicklungsinstallation auf ein externes Zielsystem. Dieses Portfolio dokumentiert den Arbeitsablauf, die eingesetzten Technologien und die fachliche Steuerung – nicht die Entwicklung einer selbst programmierten Webanwendung.

## Meine Rolle und die Zusammenarbeit mit KI

Ich, **Stefan Flotzinger**, formulierte Anforderungen und Ziele, bewertete die Ergebnisse und erteilte die erforderlichen Freigaben. Die eigenständige operative Durchführung erfolgte durch einen koordinierenden KI-Agenten und spezialisierte Agenten für Softwareentwicklung, WordPress, Gestaltung, Marketing und IT.

Mein persönlicher Beitrag lag damit in der Aufgabenstellung, der Bewertung von Gestaltung und Funktion, der Priorisierung von Anpassungen und der Entscheidung über weitere Arbeitsschritte. Technische Umsetzung und Prüfungen durch die Agenten werden hier transparent als solche ausgewiesen. Ich beanspruche weder die eigenhändige Programmierung des eingesetzten Codes noch die alleinige technische Ausführung.

## Ablauf und technischer Umfang

Die WordPress-Entwicklungsinstanz lief auf einem **ODROID C4 im lokalen Netzwerk**. Die Übertragung auf die externe **STRATO-WordPress-Installation** erfolgte über eine autorisierte **HTTPS-REST-API**.

Der dokumentierte Migrationsumfang umfasste:

- Seiten und Beiträge einschließlich Gutenberg-Inhalten, Medien und Alt-Texten;
- Navigation, Header und Footer, Templates und Template-Parts;
- selbstgehostete Schriften sowie relevante Website- und Theme-Konfiguration;
- die Anpassung interner URLs und referenzierter WordPress-IDs an das Zielsystem.

Eine wichtige Aufgabe war das **URL- und ID-Mapping**: Plausible Links allein reichen nicht aus, wenn Navigationseinträge oder Inhaltsblöcke weiterhin auf IDs der Entwicklungsinstallation verweisen. Die übertragenen Ressourcen wurden deshalb nach dem Schreiben erneut ausgelesen und mit dem vorgesehenen Zielzustand verglichen.

Für individuelle Meta-Descriptions wurde wegen einer dokumentierten Plugin-Inkompatibilität ein **serverseitiges PHP-Snippet** eingesetzt. Dabei musste auch die in WordPress gesondert behandelte Beitragsübersicht berücksichtigt werden. Diese Umsetzung stammt aus der agentengestützten technischen Arbeit; das Repository enthält das Snippet nicht.

## Infrastruktur und Kommunikationswege

![Bellezza – Infrastruktur und agentengestützter Entwicklungs- und Deploymentprozess](assets/bellezza-infrastruktur.png)

Bellezza – KI-gestützter Entwicklungs- und Deploymentprozess. Entwicklungszeit Oktober–November 2026; Website produktiv in Betrieb gemäß Bestätigung von Stefan Flotzinger.

## Qualitätssicherung und Ergebnis

Vor größeren Übertragungen wurden Sicherungen und Bestandsaufnahmen angelegt. Rückleseprüfungen kontrollierten Inhalte, Zuordnungen und Einstellungen. Ergänzend dokumentieren die Projektberichte HTTP-Prüfungen von Medien sowie Frontend-Kontrollen von Navigation, Bildern und Darstellung auf Desktop und Mobilgeräten, einschließlich horizontalen Überlaufs.

Die Website ist nach Bestätigung von Stefan Flotzinger **produktiv und in Betrieb**. Am **17. Dezember 2026 um 12:15 Uhr CET** war sie öffentlich mit **HTTP 200** erreichbar; die HTTP-zu-HTTPS-Weiterleitung sowie TLS-Zertifikatskette und Hostname wurden erfolgreich geprüft. Der historische Indexierungsausschluss während der Migration beschreibt nicht den aktuellen Betriebsstatus. Die Momentaufnahme ist keine Garantie für dauerhafte Verfügbarkeit, vollständige Funktion, Suchmaschinenindexierung oder rechtliche Konformität.

## Technologien und Learnings

**WordPress · Gutenberg · REST-API · HTTPS · PHP · selbstgehostete Webfonts · ODROID C4 · STRATO**

Das Projekt verdeutlicht, wie entscheidend klare Anforderungen, spezialisierte Zuständigkeiten und überprüfbare Abnahmen bei KI-gestützter Arbeit sind. Besonders wichtig waren vollständige Migrationsinventare, konsistentes Mapping und die Trennung von API-Erfolg und tatsächlich geprüfter Darstellung.

## Portfolio ohne Quellcode

Dieses Repository ist eine Projektdokumentation für Bewerbungen, insbesondere im Kontext Synera. Es umfasst diese README und ein Infrastrukturdiagramm, aber absichtlich **keinen Quellcode, keine Kundendaten, keine Betriebszugänge und keine internen Projektunterlagen**.
