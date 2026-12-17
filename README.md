# Bellezza – KI-gestützte WordPress-Entwicklung und Deployment

**Projektstatus:** dokumentierte KI-gestützte Websiteumsetzung und technische Bereitstellung Oktober–November 2026.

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

## Qualitätssicherung und Ergebnis

Vor größeren Übertragungen wurden Sicherungen und Bestandsaufnahmen angelegt. Rückleseprüfungen kontrollierten Inhalte, Zuordnungen und Einstellungen. Ergänzend dokumentieren die Projektberichte HTTP-Prüfungen von Medien sowie Frontend-Kontrollen von Navigation, Bildern und Darstellung auf Desktop und Mobilgeräten, einschließlich horizontalen Überlaufs.

Das Ergebnis ist ein **belegter technischer Bereitstellungsstand**. Eine Migration ist jedoch keine automatische Go-live- oder Suchmaschinenfreigabe: Der dokumentierte Zielstand war noch von der Suchmaschinenindexierung ausgeschlossen. Dieses Portfolio behauptet weder einen heute erneut geprüften Livezustand noch einen dauerhaft überwachten Produktivbetrieb.

## Technologien und Learnings

**WordPress · Gutenberg · REST-API · HTTPS · PHP · selbstgehostete Webfonts · ODROID C4 · STRATO**

Das Projekt verdeutlicht, wie entscheidend klare Anforderungen, spezialisierte Zuständigkeiten und überprüfbare Abnahmen bei KI-gestützter Arbeit sind. Besonders wichtig waren vollständige Migrationsinventare, konsistentes Mapping und die Trennung von API-Erfolg und tatsächlich geprüfter Darstellung.

## Bewusstes README-only-Portfolio

Dieses Repository ist ausschließlich eine Projektdokumentation für Bewerbungen, insbesondere im Kontext Synera. Es enthält absichtlich **keinen Quellcode, keine Kundendaten, keine Betriebszugänge und keine internen Projektunterlagen**.
