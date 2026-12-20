[![Leon Lammerich · Full Stack Developer](assets/header.svg)](https://leonlammerich.com/)

**Deutsch** · [English](https://github.com/thedawnpirate1-spec/thedawnpirate1-spec/blob/main/README.en.md)

**Hi, ich bin Leon, Full-Stack-Entwickler aus der Region Bonn.** Ich entwickle Webanwendungen mit Angular, TypeScript und Python. Am liebsten begleite ich ein Projekt von der ersten Oberfläche bis zum API-Design und den Tests. Ich bin offen für Kundenprojekte und Stellen im Frontend, Backend oder in der Full-Stack-Entwicklung, auch remote.

[![Portfolio](assets/portfolio.svg)](https://leonlammerich.com/) [![LinkedIn](assets/linkedin.svg)](https://www.linkedin.com/in/leon-lammerich-800733406/)

## Join · Vom Teamprojekt zur eigenen API

**Angular · TypeScript · Django REST Framework · SQLite**

Verschiebe als Gast eine Aufgabe auf dem Board und lade die Seite neu. Die Karte bleibt an ihrem neuen Platz. Falls das Speichern fehlschlägt, springt sie zurück.

[![Join mit vier Spalten und drei Beispielaufgaben](assets/join.png)](https://leonlammerich.com/join/)

Das Angular-Board entstand im Team. Für meine Portfolio-Version habe ich Supabase durch eine eigene Django-API ersetzt. Sie verwaltet Anmeldungen, Kontakte, Aufgaben und Teilaufgaben.

**Im Entwicklungsbranch** können Teams mehrere Projekte und Boards anlegen. Die API prüft bei jedem Zugriff, wer Aufgaben lesen oder bearbeiten darf. Wer in einem Kommentar erwähnt wird, kann die Aufgabe direkt aus der Benachrichtigung öffnen.

[Als Gast ausprobieren](https://leonlammerich.com/join/) · [Entwicklungsstand mit Teamfunktionen](https://github.com/thedawnpirate1-spec/Join/tree/feature/sprint-7-reliability)

## In Entwicklung · Windows-Anwendung

Neben meinen Webprojekten arbeite ich an einer Windows-Anwendung. Für eine interaktive 3D-Ansicht verwende ich denselben JavaScript- und WebGL-Code in der Anwendung und im Browser.

## Weitere Projekte

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/thedawnpirate1-spec/videoflix"><img src="assets/videoflix.svg" alt="Upload → FFmpeg → HLS" width="100%"></a>
<h3>Videoflix</h3>
<p><strong>Django · PostgreSQL · Docker</strong></p>
<p>Mein Backend bereitet Videos im Hintergrund für drei Auflösungen auf. Erst wenn alle Streams bereit sind, erscheint das Video im Katalog.</p>
<a href="https://github.com/thedawnpirate1-spec/videoflix">Code ansehen</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/thedawnpirate1-spec/quizly-backend"><img src="assets/quizly.svg" alt="Whisper → Gemini → Quiz" width="100%"></a>
<h3>Quizly</h3>
<p><strong>Django · Whisper · Gemini</strong></p>
<p>Aus einem YouTube-Video erstellt meine API zehn Quizfragen. Whisper transkribiert den Ton lokal. Gemini formuliert die Fragen aus dem Text.</p>
<a href="https://github.com/thedawnpirate1-spec/quizly-backend">Code ansehen</a> · <a href="https://github.com/thedawnpirate1-spec/quizly-backend/blob/main/docs/API.md">API</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://leonlammerich.com/pokedex/"><img src="assets/pokedex.png" alt="Pokédex" width="100%"></a>
<h3>Pokédex</h3>
<p><strong>JavaScript · PokéAPI</strong></p>
<p>Mein Pokédex lädt die Pokémon direkt aus der PokéAPI und zeigt ihre Eigenschaften auf einzelnen Karten.</p>
<a href="https://leonlammerich.com/pokedex/">Demo</a> · <a href="https://github.com/thedawnpirate1-spec/pokemon">Code</a>
</td>
<td width="50%" valign="top">
<a href="https://leonlammerich.com/el-pollo-loco/"><img src="assets/el-pollo-loco.svg" alt="El Pollo Loco" width="100%"></a>
<h3>El Pollo Loco</h3>
<p><strong>JavaScript · Canvas</strong></p>
<p>In meinem ersten Jump ’n’ Run steuerst du Pepe durch die Wüste. Für die Spielfiguren und ihre Bewegungen verwende ich JavaScript-Klassen.</p>
<a href="https://leonlammerich.com/el-pollo-loco/">Spielen</a> · <a href="https://github.com/thedawnpirate1-spec/El-pollo-Loco">Code</a>
</td>
</tr>
</table>

## Mein Tech-Stack

| Bereich | Technologien |
| --- | --- |
| **Frontend** | <img src="assets/stack/angular.svg" alt="Angular" width="92"> <img src="assets/stack/react.svg" alt="React" width="92"> <img src="assets/stack/nextjs.svg" alt="Next.js" width="92"> <img src="assets/stack/typescript.svg" alt="TypeScript" width="92"> <img src="assets/stack/tailwindcss.svg" alt="Tailwind CSS" width="92"> |
| **Backend** | <img src="assets/stack/python.svg" alt="Python" width="92"> <img src="assets/stack/django.svg" alt="Django" width="92"> <img src="assets/stack/api.svg" alt="REST APIs" width="92"> |
| **Datenbanken** | <img src="assets/stack/postgresql.svg" alt="PostgreSQL" width="92"> <img src="assets/stack/sql.svg" alt="SQLite" width="92"> <img src="assets/stack/superbase.svg" alt="Supabase" width="92"> |
| **Tools** | <img src="assets/stack/git.svg" alt="Git" width="92"> <img src="assets/stack/docker.svg" alt="Docker" width="92"> <img src="assets/stack/vscode.svg" alt="VS Code" width="92"> <img src="assets/stack/jsdoc.svg" alt="JSDoc" width="92"> |
| **KI-Tools** | <img src="assets/stack/claude.svg" alt="Claude" width="92"> <img src="assets/stack/codex.svg" alt="Codex" width="92"> <img src="assets/stack/antigravity.svg" alt="Google Antigravity" width="92"> <img src="assets/stack/gemini.svg" alt="Gemini" width="92"> |
| **Arbeitsweise** | <img src="assets/stack/scrum.svg" alt="Scrum" width="92"> |

## Wie ich Join teste

Meine [Browsertests](https://github.com/thedawnpirate1-spec/Join/blob/feature/sprint-7-reliability/e2e/board.pw.ts) prüfen unter anderem, ob private Aufgaben beim Wechsel ins Teamboard getrennt bleiben und ob eine Erwähnung auf dem Handy und am PC die richtige Aufgabe öffnet.

## Lass uns zusammenarbeiten

- **Du planst eine Website oder Webanwendung?** Erzähl mir, wer sie nutzen soll und was diese Menschen dort erledigen möchten. Eine Skizze reicht für den Anfang.
- **Ihr sucht Verstärkung?** Schreibt mir, woran ihr arbeitet und wo ich euch im Team unterstützen kann.
- **Du möchtest mitentwickeln?** Eröffne gerne ein Issue im passenden Repository.

[Kontaktformular](https://leonlammerich.com/#contact)
