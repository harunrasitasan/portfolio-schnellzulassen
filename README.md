# Projektbeschreibung: schnellzulassen.de – ein Zulassungsdienst wird digital

> Projektbeschreibung von **Harun Rasit Asan** (Fachinformatiker für Daten- und Prozessanalyse).
> Die Webseite gehört Shafi Balakarzai, dem Inhaber des Zulassungsdienstes. Ich habe die Webseite von Grund auf aufgebaut und betreue seitdem Technik, Prozesse und Design.
> Der Quellcode ist Geschäftscode und nicht öffentlich. Dieses Repository enthält nur die Beschreibung und wenige kurze Auszüge.

![Startseite von schnellzulassen.de](bilder/startseite.png)

> **Hinweis:** Diese Projektbeschreibung ist Teil meines Bewerbungsportfolios, keine Anleitung zum Nachbauen.

## Auf einen Blick

| | |
|---|---|
| **Was** | Webseite eines privaten Zulassungsdienstes: Fahrzeuge online ab- und anmelden lassen |
| **Live** | [schnellzulassen.de](https://schnellzulassen.de) (seit 2026) |
| **Meine Rolle** | Anforderungen, Prozessgestaltung, Umsetzung mit KI-Werkzeugen, Tests, Freigabe, Betrieb |
| **Schwerpunkte** | End-to-End-Prozess für Privat- und Geschäftskunden, Workflow-Automatisierung, Datenschutz, Qualitätssicherung |
| **Technik** | React, TypeScript, Express + tRPC, MySQL, Stripe, Brevo, Cloudflare R2, Railway |

## 1. Ausgangslage

Ein Zulassungsdienst erledigt für Privat- und Geschäftskunden (z. B. Autohäuser) die An- und Abmeldung von Fahrzeugen. Vorher kamen alle Aufträge **nur persönlich ins Büro**:

- Kunden mussten zu den Öffnungszeiten vorbeikommen und ihre Unterlagen mitbringen.
- Fehlte ein Dokument, war ein zweiter Besuch nötig.
- Auftrag, Bezahlung und Beleg liefen vor Ort und von Hand.
- Kunden fragten nach, wie weit ihr Auftrag ist.
- Nach Abschluss gab es keinen festen Schritt, um nach einer Bewertung zu fragen.

Das kostete Kunden wie Inhaber Zeit, begrenzte den Dienst auf Kunden aus der Umgebung und machte den Ablauf von der Anwesenheit einzelner Personen abhängig.

## 2. Ziel

Ein durchgängiger, digitaler Ablauf vom Auftrag bis zur Bewertung:

1. Kunden geben ihren Auftrag vollständig online auf, inklusive Unterlagen.
2. Bezahlt wird direkt online; Rechnung und Bestätigung kommen automatisch.
3. Der Inhaber sieht alle Aufträge an einer Stelle und bearbeitet sie dort.
4. Wiederkehrende Aufgaben (Erinnerungen, Bewertungsanfragen, Kontrollen) laufen ohne manuelles Zutun.
5. Kundendaten sind geschützt (DSGVO), und Fehler fallen auf, bevor sie Kunden treffen.

## 3. Der Prozess von Anfang bis Ende

```mermaid
flowchart TD
    A([Kunde startet Auftrag<br/>Abmeldung oder Anmeldung]) --> B[4-Schritte-Formular<br/>Fahrzeug, Kennzeichen, Kontaktdaten]
    B --> C[Upload der Unterlagen<br/>privat gespeichert]
    C --> D{Sofort bezahlen?}
    D -- ja --> E[Stripe Checkout]
    D -- später --> R[Zahlungserinnerung<br/>einmalig nach 24 h]
    R --> E
    E --> F[Stripe-Webhook<br/>Zahlung bestätigt]
    F --> G[Rechnung als PDF<br/>automatisch erzeugt]
    G --> H[Mails: Bestätigung + Rechnung an Kunden,<br/>Benachrichtigung an Inhaber]
    F -. Webhook schlägt fehl .-> N[Geplante Aufgabe:<br/>Rechnung nachholen]
    N --> G
    H --> I[Admin-Bereich:<br/>Inhaber prüft Unterlagen<br/>und bearbeitet den Auftrag]
    I --> J{Erledigt?}
    J -- ja --> K[Status „abgeschlossen“<br/>Abschluss-Mail an Kunden]
    J -- storniert --> S[Erstattung über Stripe]
    K --> L[Bewertungs-Mail<br/>am Folgetag, 18 Uhr]
    L --> M([Ende])
```

Die Auftragsstatus sind bewusst einfach gehalten: **neu → in Bearbeitung → abgeschlossen** (oder **storniert**). Die Zahlung hat einen eigenen Status: **ausstehend → bezahlt** (oder **fehlgeschlagen**). So kann man jederzeit sehen, wo ein Auftrag steht, und jede Automatisierung weiß, welche Aufträge sie anfassen darf.

### Eigener Ablauf für Geschäftskunden

Autohäuser und Gewerbekunden haben andere Anforderungen als Privatkunden: viele Fahrzeuge, wiederkehrende Aufträge und Bezahlung auf Rechnung statt sofort online. Dafür gibt es einen eigenen Bereich mit eigenem Prozess:

```mermaid
flowchart TD
    A([Unternehmen registriert sich<br/>mit geschäftlicher E-Mail]) --> B{Firmendaten<br/>vollständig?}
    B -- ja --> C[Konto aktiv]
    B -- nur Visitenkarte hochgeladen --> P[Status „in Prüfung“<br/>Inhaber trägt Daten ein und gibt frei]
    P --> C
    C --> D[Anmeldung ohne Passwort<br/>über einmaligen Link per E-Mail]
    D --> E[Auftrag mit beliebig vielen Fahrzeugen<br/>und Unterlagen]
    E --> F[Bestätigung an Kunden,<br/>Benachrichtigung an Inhaber]
    F --> G[Bearbeitung im Admin-Bereich]
    G --> H([Rechnung mit 14 Tagen Zahlungsziel])
```

Prozessentscheidungen dabei:

- **Kein Passwort:** Geschäftskunden melden sich über einen einmaligen, kurz gültigen Link per E-Mail an. Es gibt keine Passwörter, die vergessen oder weitergegeben werden können.
- **Freigabe durch den Inhaber:** Wer nur eine Visitenkarte hochlädt, kommt in den Status „in Prüfung“ und kann erst bestellen, wenn der Inhaber das Konto freigegeben hat. Konten lassen sich im Admin-Bereich auch sperren.
- **Auf Rechnung statt Online-Zahlung:** Für Geschäftskunden entfällt Stripe. Die Preise sind eigene Geschäftskundenpreise und zentral hinterlegt.

<img src="bilder/geschaeftskunden.png" alt="Bereich für Geschäftskunden" width="720">

### So sieht es für Kunden aus

**Anmeldung:** Fahrzeug und Kennzeichen-Wunsch wählen, Unterlagen hochladen, Kennzeichen kommen per Post.

<img src="bilder/anmelden.png" alt="Fahrzeug-Anmeldung auf der Startseite" width="720">

**Auf dem Smartphone:** Abmeldung, Anmeldung und Geschäftskunden-Bereich.

| Abmeldung | Anmeldung | Geschäftskunden |
|---|---|---|
| <img src="bilder/startseite-mobil.png" alt="Abmeldung auf dem Smartphone" width="220"> | <img src="bilder/anmelden-mobil.png" alt="Anmeldung auf dem Smartphone" width="220"> | <img src="bilder/geschaeftskunden-mobil.png" alt="Geschäftskunden-Bereich auf dem Smartphone" width="220"> |

## 4. Architektur

Die Anwendung verbindet mehrere externe Dienste über Schnittstellen: Zahlungen und Zahlungsbestätigungen (API und Webhook), E-Mail-Versand (HTTP-API) und Dateiablage (S3-kompatible API).

```mermaid
flowchart TB
    Browser[Browser<br/>React, Vite, Tailwind] -- tRPC --> Server
    subgraph Railway [Railway, EU]
        direction LR
        Server[Server<br/>Node, Express, tRPC] --> DB[(MySQL<br/>Drizzle ORM)]
    end
    Server <--> Stripe[Stripe<br/>Checkout + Webhook]
    Server --> Brevo[Brevo<br/>E-Mail-Versand]
    Server --> R2[(Cloudflare R2<br/>Unterlagen, Rechnungen)]
```

| Baustein | Aufgabe |
|---|---|
| **React 19, TypeScript, Vite, Tailwind CSS** | Webseite, Formulare, Nummernschild-Konfigurator, Admin-Bereich |
| **Express + tRPC** | Typsichere Schnittstelle zwischen Browser und Server |
| **MySQL + Drizzle ORM** | Aufträge, Rechnungen, Geschäftskunden; Schema-Änderungen nur über Migrationen, die beim Start automatisch laufen |
| **Stripe** | Bezahlung (Checkout), Bestätigung per Webhook, Erstattungen |
| **Brevo (HTTP-API)** | Versand der E-Mails |
| **Cloudflare R2** | Private Ablage für Unterlagen und Rechnungs-PDFs (EU) |
| **Railway** | Hosting von Server und Datenbank in der EU |

## 5. Automatisierungen

Ein kleiner Zeitplaner im Server ruft geschützte Aufgaben zu festen Zeiten auf (deutsche Uhrzeit). Alle Aufgaben sind **idempotent**: Jede Bestellung bekommt ein Kennzeichen („Mail verschickt“), damit ein doppelter Aufruf keine Mail doppelt auslöst.

| Aufgabe | Wann | Was sie tut |
|---|---|---|
| Zahlungserinnerung | täglich 9:00 | Unbezahlte Aufträge, älter als 24 h, bekommen **einmal** eine Erinnerung mit Zahlungslink |
| Bewertungs-Mail | täglich 18:00 | Abgeschlossene Aufträge bekommen am Folgetag eine Bitte um Bewertung |
| Brevo-Sperrliste | täglich 8:30 | Prüft, ob Adressen beim Mail-Dienst gesperrt sind, damit wichtige Mails nicht unbemerkt ausbleiben |
| Rechnung nachholen | alle 15 Minuten | Findet bezahlte Aufträge ohne Rechnung und erstellt sie nachträglich |

### Beispiel: Rechnung nachholen – mit Stichtag und Zeitfenster

Normalerweise erzeugt der Stripe-Webhook direkt nach der Zahlung die Rechnung. Fällt dabei kurz ein Dienst aus, ist der Auftrag bezahlt, aber ohne Rechnung. Die Aufgabe holt das nach.

Wichtig war mir dabei eine Prozessfrage: **Darf die Automatisierung auch alte Aufträge anfassen?** Nein – sonst bekämen Kunden plötzlich Mails zu Aufträgen von vor Monaten. Deshalb gibt es drei Grenzen:

- **Stichtag:** Beim ersten Lauf wird die aktuelle Uhrzeit gespeichert. Alles davor bleibt unberührt.
- **Zeitfenster:** nur Zahlungen der letzten 48 Stunden.
- **Wartezeit:** erst 10 Minuten nach der Zahlung, damit der Webhook in Ruhe fertig werden kann.

```ts
export const NACHHOL_ZEITFENSTER_MS = 48 * 60 * 60 * 1000;
export const NACHHOL_WARTEZEIT_MS = 10 * 60 * 1000;

/** Zeitfenster der Zahlungen, für die eine Rechnung nachgeholt werden darf.
 *  Beginnt frühestens am Stichtag. null, wenn (noch) nichts in Frage kommt. */
export function berechneNachholFenster(now: Date, stichtag: Date): { von: Date; bis: Date } | null {
  const von = new Date(Math.max(stichtag.getTime(), now.getTime() - NACHHOL_ZEITFENSTER_MS));
  const bis = new Date(now.getTime() - NACHHOL_WARTEZEIT_MS);
  return von < bis ? { von, bis } : null;
}
```

Ist der gespeicherte Stichtag unlesbar, pausiert die Aufgabe lieber, statt ihn zu überschreiben. Wird etwas nachgeholt, bekommt der Inhaber eine Benachrichtigung.

### Beispiel: Zahlung genau einmal verbuchen

Stripe kann denselben Webhook mehrfach schicken. Damit Rechnung und Mails trotzdem nur einmal entstehen, wird die Zahlung mit einer **einzigen, bedingten Datenbank-Änderung** „beansprucht“: Sie greift nur, wenn der Auftrag noch auf „ausstehend“ steht. Nur wer die Änderung tatsächlich durchführt, macht weiter.

```ts
const result = await db.update(bestellungen).set({
  zahlungStatus: "bezahlt",
  stripePaymentIntentId: paymentIntentId,
  bezahltAm: new Date(),
}).where(and(
  eq(bestellungen.id, id),
  eq(bestellungen.stripeSessionId, sessionId),
  eq(bestellungen.zahlungStatus, "ausstehend"),
  ne(bestellungen.status, "storniert"),
  ne(bestellungen.status, "abgeschlossen"),
));
return getAffectedRows(result) === 1; // nur der erste Aufruf gewinnt
```

## 6. Sicherheit und Datenschutz (Überblick)

Die Seite verarbeitet personenbezogene Daten und Fahrzeugunterlagen. Deshalb gilt:

- **Private Unterlagen:** Dokumente liegen nicht öffentlich. Abrufen kann man sie nur über signierte, zeitlich begrenzte Links.
- **Begrenzte Anfragen:** Formulare und Login sind gegen massenhafte Anfragen begrenzt (Rate-Limits).
- **Admin-Login:** Jede Anmeldung im Admin-Bereich löst eine Benachrichtigung aus, damit fremde Zugriffe auffallen.
- **Nur notwendige Cookies:** keine Tracking-Cookies.
- **Daten in der EU:** Hosting, Datenbank und Dateiablage liegen in der EU.

## 7. Qualität und Ablauf von Änderungen

- **Rund 230 automatisierte Tests** (Vitest), u. a. für Preise, Rechnungen, Webhook, Erstattungen, Zugriffsrechte und die geplanten Aufgaben.
- **TypeScript-Prüfung** vor jeder Änderung.
- **Fester Ablauf:** eigener Branch → Pull Request → Prüfung und Freigabe durch mich → automatisches Deployment bei Railway.
- Größere Änderungen (z. B. Datenschutzerklärung, Preise) gibt der Inhaber frei.

```mermaid
flowchart LR
    A[Anforderung] --> B[Branch] --> C[Umsetzung<br/>+ Tests] --> D[Pull Request] --> E{Prüfung<br/>+ Freigabe} -- ok --> F[Deploy<br/>Railway]
    E -- Nacharbeit --> C
```

## 8. Meine Rolle und Arbeitsweise

Ich habe das Projekt von der ersten Anforderung bis zum laufenden Betrieb verantwortet. Den Programmcode habe ich nicht von Hand geschrieben, sondern **KI-gestützt mit Claude Code** umgesetzt. Mein Schwerpunkt liegt deshalb auf dem, was eine Lösung tragfähig macht: den Prozess verstehen, Anforderungen festlegen, Ergebnisse prüfen und den Betrieb sichern.

| Aufgabe | Was das konkret hieß |
|---|---|
| **Anforderungen** | Mit dem Inhaber den bisherigen Ablauf im Büro aufgenommen und festgehalten, wo Zeit verloren geht |
| **Prozessgestaltung** | Statusmodell, Reihenfolge der E-Mails und Regeln für Automatisierungen festgelegt (z. B. nur eine Zahlungserinnerung, Stichtag beim Rechnungs-Nachholen) |
| **Vermittlung** | Wünsche des Inhabers in klare Regeln übersetzt und technische Entscheidungen verständlich erklärt |
| **Entscheidungen** | Dienste ausgewählt (Stripe, Brevo, Cloudflare R2, Railway) und Prioritäten gesetzt |
| **Umsetzung mit KI** | Aufgaben genau beschrieben, Ergebnisse gelesen, hinterfragt und nachbessern lassen |
| **Qualität** | Jede Änderung mit Tests und im Browser geprüft und erst danach freigegeben |
| **Betrieb** | Überwachung, Fehleranalyse und Abstimmung mit dem Inhaber; wichtige Abläufe mit Checklisten dokumentiert |

**Was ich daraus mitnehme:** KI beschleunigt die Umsetzung stark. Entscheidend bleibt, was davor und danach passiert: den Prozess verstehen, Anforderungen genau formulieren, Grenzfälle durchdenken, Ergebnisse kritisch prüfen und Verantwortung für den Betrieb übernehmen.

## 9. Ergebnis

- Zusätzlich zum Büro kommen über die Webseite jede Woche über 10 weitere Zulassungen dazu, unter anderem von 3 neu gewonnenen festen Geschäftskunden.
- Aufträge kommen vollständig und strukturiert an, inklusive Unterlagen.
- Zahlung, Rechnung und Bestätigung laufen ohne Handarbeit.
- Erinnerungen und Bewertungsanfragen laufen automatisch und nur einmal je Auftrag.
- Fehler im Zahlungsablauf werden automatisch erkannt und nachgeholt.
- Geschäftskunden bestellen wiederkehrend online und auf Rechnung, ohne Anrufe oder Besuche im Büro.
- Der Inhaber konzentriert sich auf die eigentliche Arbeit: die Zulassung.

---

*Stand: Dezember 2026. Zahlen und Technik beschreiben diesen Stand; die Webseite wird weiter betreut. Alle Angaben ohne Kundendaten. Screenshots zeigen nur die öffentliche Webseite ohne Eingaben. Veröffentlicht mit Zustimmung des Inhabers.*
