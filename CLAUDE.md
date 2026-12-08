# boaky.de – Einstieg

Statische Website von BOAKY (GitHub Pages, Domain über `CNAME`): Landingpage DE/EN, „Die Idee“,
Impressum, Datenschutz, Nutzungsbedingungen, Support, Account löschen, Auth-Weiterleitungen
(`auth/`) und Universal Links (`.well-known/apple-app-site-association`).

**Die Wissensbasis für BOAKY liegt im App-Repo `faavvs/faavs-app`:** `CLAUDE.md` und `docs/`.
Lies dort zuerst `CLAUDE.md`; Tonalität und Begriffe in `docs/marketing/positioning.md`.

Wichtig für dieses Repo:
- **Nicht ändern ohne Rücksprache mit app-dev:** `.well-known/apple-app-site-association` und
  `auth/*.html` – davon hängen Login, Passwort-Reset und E-Mail-Änderung in der App ab.
- **Rechtstexte** (Datenschutz, Nutzungsbedingungen, Impressum) nur nach Freigabe durch Martin
  und synchron mit den Texten in der App.
- DE und EN gemeinsam pflegen, `sitemap.xml` bei neuen Seiten ergänzen.
- Änderungen gehen sofort live, sobald sie in `main` sind – deshalb immer als Pull Request.
