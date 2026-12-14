# RepoViewer · GitHub mit Flutter

## Inhaltsverzeichnis

**[Deutsch](#deutsch)** · [Rundgang in zwei Minuten](#rundgang-in-zwei-minuten) · [Screenshots](#screenshots-der-anmeldung) · [Build-Hürden](#bekannte-build-hürden)

**[English](#english)** · [Two-minute tour](#two-minute-tour) · [Screenshots](#sign-in-screenshots) · [Build blockers](#known-build-blockers)

<details open>
<summary><strong>Deutsch · Kapitelübersicht</strong></summary>

1. **App kennenlernen**
   - [Tech-Stack-Übersicht](#tech-stack-übersicht)
   - [FAQ (Deutsch)](#faq-deutsch)
   - [Rundgang in zwei Minuten](#rundgang-in-zwei-minuten)

2. **Oberfläche und Navigation**
   - [Screenshots der Anmeldung](#screenshots-der-anmeldung)
   - [Navigationsfluss](#navigationsfluss)

3. **Einrichtung und Zugang**
   - [Lokale Einrichtung](#lokale-einrichtung)
   - [Bekannte Build-Hürden](#bekannte-build-hürden)
   - [GitHub OAuth einrichten](#github-oauth-einrichten)
   - [Codegenerierung und Makefile](#codegenerierung-und-makefile)

4. **Abläufe in der Praxis**
   - [Favoriten seitenweise laden](#favoriten-seitenweise-laden)
   - [Suche und Verlauf](#suche-und-verlauf)
   - [README und Sternstatus](#readme-und-sternstatus)

5. **Technische Umsetzung**
   - [API-Schnittstellen und Endpunkte](#api-schnittstellen-und-endpunkte)
   - [Lokale Daten und Cache](#lokale-daten-und-cache)
   - [Architektur und UML](#architektur-und-uml)
   - [Wichtige Codefragmente](#wichtige-codefragmente)

</details>

<details>
<summary><strong>English · Contents</strong></summary>

1. **Explore the app**
   - [Tech stack overview](#tech-stack-overview)
   - [FAQ (English)](#faq-english)
   - [Two-minute tour](#two-minute-tour)

2. **Interface and navigation**
   - [Sign-in screenshots](#sign-in-screenshots)
   - [Screen flow](#screen-flow)

3. **Setup and access**
   - [Local setup](#local-setup)
   - [Known build blockers](#known-build-blockers)
   - [GitHub OAuth setup](#github-oauth-setup)
   - [Code generation and Makefile](#code-generation-and-makefile)

4. **Workflows**
   - [Loading starred repositories](#loading-starred-repositories)
   - [Search and history](#search-and-history)
   - [README and star status](#readme-and-star-status)

5. **Implementation**
   - [API endpoints](#api-endpoints)
   - [Local data and cache](#local-data-and-cache)
   - [Architecture and UML](#architecture-and-uml)
   - [Key code excerpts](#key-code-excerpts)

</details>

## Deutsch

**RepoViewer ist ein mobiler GitHub-Browser aus dem Flutter Bootcamp der [Reso Coder Academy](https://resocoder.com/).** Du suchst nach `flutter`, öffnest ein Repository und liest die README. Was bleibt davon, wenn unterwegs das Netz ausfällt? Der Suchbegriff kann noch im Verlauf stehen und die README im Speicher liegen. Für die Trefferliste braucht die App wieder eine Verbindung.

**Projektstand** · Der eingecheckte Lernstand enthält Build-Fehler. Die [Aufnahmen](#screenshots-der-anmeldung) zeigen eine frühere Version. Der Rundgang folgt dem Quellcode und funktioniert ohne Installation oder GitHub-Konto.

### Tech-Stack-Übersicht

![RepoViewer mit Flutter und Dart im Zentrum, Riverpod für den Zustand, Dio und Sembast für die Daten sowie Werkzeugen für die Entwicklung.](docs/tech-stack.svg)

Blau steht für Oberfläche, Sprache und Zustandsverwaltung, Türkis für Daten und Zugriff, Orange für Entwicklungswerkzeuge. Die Schriftgröße hebt die wichtigsten Bausteine hervor.

| Bereich | Technologien | Beispiel im Projekt |
|---|---|---|
| Oberfläche | Flutter, Material, AutoRoute | Eine [Zeile der Ergebnisliste](lib/github/repos/core/presentation/repo_tile.dart) übergibt das ausgewählte Repository an die Detailseite. |
| Zustand | Riverpod, Freezed, dartz | Der [Detail-Notifier](lib/github/detail/application/repo_detail_notifier.dart) unterscheidet Laden, Erfolg und Fehler. |
| Anmeldung | oauth2, flutter_secure_storage | Der [Authenticator](lib/auth/infrastructure/github_authenticator.dart) verarbeitet die Antwort von GitHub und übergibt die Zugangsdaten an den [Speicher](lib/auth/infrastructure/credentials_storage/secure_credentials_storage.dart). |
| Netzwerk | Dio, GitHub REST API | Der [Listendienst](lib/github/repos/core/infrastracture/repos_remote_service.dart) fragt einzelne Seiten ab und wertet HTTP-Header aus. |
| Lokale Daten | Sembast | [Suchverlauf](lib/search/infrastracture/search_history_repository.dart) und [Repository-Details](lib/github/detail/infrastracture/repo_detail_local_service.dart) haben eigene Speichergrenzen. |
| README | webview_flutter, url_launcher | Die [Detailseite](lib/github/detail/presentation/repo_detail_page.dart) bettet HTML ein und übergibt weitere Links an einen externen Handler. |

[Abhängigkeiten](pubspec.yaml) · [Aufgelöste Versionen](pubspec.lock) · [Provider für die GitHub-Funktionen](lib/github/core/shared/providers.dart)

### FAQ (Deutsch)

<details>
<summary><strong>Kann ich die App direkt starten?</strong></summary>

Der Einstieg in [main.dart](lib/main.dart) erwartet `AppWidget`. In [app_widget.dart](lib/core/presentation/app_widget.dart) heißt die Klasse `AppWiget`. Dort steht außerdem `asnyc` statt `async`. Schon vor der ersten Anmeldung sind Korrekturen nötig.

</details>

<details>
<summary><strong>Warum sehe ich im Code eine Favoritenliste, aber auf der Startseite nur „Sign Out“?</strong></summary>

Die [Datenquelle](lib/github/repos/starred_repos/infrastracture/starred_repos_repository.dart) und die [wiederverwendbare Liste](lib/github/repos/core/presentation/paginated_repos_list_view.dart) sind vorhanden. Die [Favoritenseite](lib/github/repos/starred_repos/presentation/starred_repos_page.dart) baut bisher nur die Schaltfläche zum Abmelden auf. Der Einstieg in Suche und Liste fehlt dort.

</details>

<details>
<summary><strong>Was sagt die Zahl neben dem Stern aus?</strong></summary>

Die [Listenzeile](lib/github/repos/core/presentation/repo_tile.dart) zeigt mit `stargazersCount` die Anzahl aller Sterne. Ob du selbst einen Stern vergeben hast, fragt der [Detaildienst](lib/github/detail/infrastracture/repo_detail_remote_service.dart) separat ab. Ein Projekt mit vielen Sternen kann in deiner eigenen Liste fehlen.

</details>

<details>
<summary><strong>Warum kann ich eine gespeicherte README lesen, aber den Stern nicht ändern?</strong></summary>

Bei einem erkannten Verbindungsausfall kennzeichnet [Fresh.no](lib/core/domain/fresh.dart) die lokale Kopie als möglicherweise veraltet. Die Detailseite deaktiviert dann den Stern. Sie stellt keine Änderung für einen späteren Versand zurück.

</details>

### Rundgang in zwei Minuten

| Zeit | Öffne | Worauf du achten kannst |
|---|---|---|
| 0:00 | [Die beiden Aufnahmen](#screenshots-der-anmeldung) | Wo endet die Flutter-Oberfläche und wo beginnt die GitHub-Anmeldung? |
| 0:30 | [Suchleiste](lib/search/presentation/search_bar.dart) | Beim Tippen filtert `onQueryChanged` den Verlauf. Erst das Absenden oder die Wahl eines Vorschlags führt zur Ergebnisseite. |
| 1:00 | [Treffer](lib/github/repos/core/presentation/repo_tile.dart) | `RepoDetailRoute(repo: repo)` nimmt das gewählte Objekt mit. Die Detailseite verwendet anschließend `fullName`, etwa `flutter/flutter`. |
| 1:30 | [Detail-Repository](lib/github/detail/infrastracture/repo_detail_repository.dart) | Vergleiche `withNewData`, `notModified` und `noConnection`. In zwei Fällen kommt der Text aus derselben lokalen Datenbank. Nur einer davon bestätigt die Aktualität. |

### Screenshots der Anmeldung

| 1 · Willkommen | 2 · Anmeldung bei GitHub |
|:---:|:---:|
| <img src="09-08-2023_09-23-41.jpg" alt="Repo Viewer mit grüner Schaltfläche Sign In" width="230"> | <img src="09-08-2023_09-23-15.jpg" alt="GitHub-Anmeldung für Repo Viewer" width="230"> |
| [SignInPage](lib/auth/presentation/sign_in_page.dart) | [AuthorizationPage](lib/auth/presentation/authorization_page.dart) |

**Sign In** startet die Autorisierung. Die zweite Aufnahme zeigt das Formular von GitHub. Die [Anmeldeseite](lib/auth/presentation/sign_in_page.dart) wartet über einen `Completer<Uri>` auf die Rückleitung. Die [WebView](lib/auth/presentation/authorization_page.dart) fängt sie ab und gibt die URL an die App zurück.

### Navigationsfluss

Der [Router](lib/core/presentation/routes/app_router.dart) beschreibt sechs Seiten. Gestrichelte Pfeile markieren die Übergänge, für die auf der Favoritenseite noch Bedienelemente fehlen. Die übrigen Pfeile folgen der vorgesehenen Logik im Code.

```mermaid
flowchart TD
    A["Splash"] --> B{"Sitzung vorhanden?"}
    B -->|Nein| C["Sign In"]
    C --> D["GitHub OAuth"]
    B -->|Ja| E["Favoriten"]
    D -->|Erfolg| E
    E -.-> F["Suche"]
    E -.-> G["README"]
    F --> G
```

| Route | Übergabe und Aufgabe |
|---|---|
| [Splash](lib/splash/presentation/splash_page.dart) | Die initiale Seite überbrückt die Prüfung des Anmeldestatus. |
| [`/sign-in`](lib/auth/presentation/sign_in_page.dart) → [`/auth`](lib/auth/presentation/authorization_page.dart) | Die App übergibt die Autorisierungs-URL und eine Funktion für die Rückleitung. |
| [`/starred`](lib/github/repos/starred_repos/presentation/starred_repos_page.dart) | Ziel nach der Anmeldung. Der Router erwartet `StarredReposPage`, die Datei definiert `StarredResposPage`. |
| [`/search`](lib/github/repos/searched_repos/presentation/searched_repos_page.dart) | `searchTerm` bestimmt die erste Trefferseite. Eine weitere Suche ersetzt vorherige Suchseiten bis zur Favoritenroute. |
| [`/detail`](lib/github/detail/presentation/repo_detail_page.dart) | `repo` liefert Titel, Avatar und vollständigen Namen. Die README wird gesondert geladen. |

### Lokale Einrichtung

Für die Bestandsaufnahme brauchst du Git und Flutter. Die [pubspec.yaml](pubspec.yaml) verlangt Dart `>=3.0.1 <4.0.0` und legt keine genaue Flutter-Version fest. Für einen späteren Gerätetest brauchst du die Android-Toolchain mit Emulator oder Gerät bzw. macOS mit Xcode für iOS. Die Anmeldung verwendet `dart:io` und eine mobile WebView. Die vorhandenen Plattformordner belegen keine funktionierende Web- oder Desktop-Version.

```sh
git clone https://github.com/jonasermert/RepoViewer.git
cd RepoViewer
flutter doctor -v
flutter pub get
flutter analyze
```

`flutter doctor -v` prüft die lokale Umgebung. Wenn `flutter pub get` die Pakete auflösen kann, zeigt `flutter analyze` die nächsten Baustellen im Code. Für diese Schritte brauchst du keine OAuth-Zugangsdaten.

### Bekannte Build-Hürden

| Reihenfolge | Befund | Nächster Schritt |
|---|---|---|
| 1 · Einstieg | [main.dart](lib/main.dart) nutzt `ProviderScope` ohne passenden Import. [App-Widget](lib/core/presentation/app_widget.dart) und [Favoritenseite](lib/github/repos/starred_repos/presentation/starred_repos_page.dart) enthalten Syntax- und Namensfehler. | Imports, Klassennamen, Methodenparameter und Router-Instanz angleichen. |
| 2 · Dateipfade | [Provider](lib/github/core/shared/providers.dart) importieren `infrastructure`, viele Ordner heißen `infrastracture`. Im [Detail-Repository](lib/github/detail/infrastracture/repo_detail_repository.dart) steht `resocoder_repo_viewer`, im App-Widget `repoviwer`. | Auf den Paketnamen `repoviewer` vereinheitlichen. Beim [Credential-Speicher](lib/auth/infrastructure/credentials_storage/credentials_storage.dart) auch Singular und Plural prüfen. |
| 3 · Pakete | Unter anderem fehlen `flutter_dotenv`, `http`, `path` und `path_provider` als direkte Abhängigkeiten. Die [Suchleiste](lib/search/presentation/search_bar.dart) verwendet `FloatingSearchBar` ohne passenden Import. | Direkte Imports mit der Paketliste vergleichen und die Suchkomponente klären. |
| 4 · Oberfläche | [Anmeldung](lib/auth/presentation/authorization_page.dart) und [Details](lib/github/detail/presentation/repo_detail_page.dart) verwenden `WebView`. Deklariert ist `webview_flutter: ^4.2.1`. | Beide Seiten gemeinsam auf [Controller und Widget](https://pub.dev/packages/webview_flutter/versions/4.2.1) umstellen. Auch `WebView.platform` und `SurfaceAndroidWebView` prüfen. |
| 5 · Integration | [Core-Provider](lib/core/shared/providers.dart) erzeugen `SembastDatabase()` und `Dio()`. Die Initialisierung von [Sembast](lib/core/infrastracture/sembast_database.dart) und die Registrierung des [OAuth-Interceptors](lib/auth/infrastructure/oauth2_interceptor.dart) fehlen im sichtbaren Startpfad. | Datenbank vor dem ersten Zugriff öffnen, den API-Client konfigurieren und die Liste in die Favoritenseite einbinden. |

### GitHub OAuth einrichten

Der [Authenticator](lib/auth/infrastructure/github_authenticator.dart) erwartet eine GitHub OAuth App. Für einen späteren Integrationstest muss in den [Entwicklereinstellungen](https://github.com/settings/developers) die **Authorization callback URL** mit `http://localhost:3000/callback` übereinstimmen. Der Code fordert `read:user` und `repo` an. Prüfe vor einem Test, welche Berechtigungen dafür nötig sind.

[.env.sample](.env.sample) nennt `CLIENT_ID` und `CLIENT_SECRET`. Da [.gitignore](.gitignore) die Datei `.env` nicht ausschließt, kannst du in einem frischen Klon zuerst eine lokale Git-Regel anlegen. `git check-ignore` sollte die Regel anzeigen. `cp -n` lässt eine vorhandene Datei unangetastet.

```sh
printf '\n/.env\n' >> .git/info/exclude
git check-ignore -v .env
cp -n .env.sample .env
```

**Die Datei allein aktiviert die Anmeldung nicht.** Der Import von `flutter_dotenv` steht bereits im Code. Paket, Asset-Eintrag und Laden vor `runApp` fehlen. Verwende zum Nachvollziehen Platzhalter. Committe keine Zugangsdaten. Ein mit der App ausgeliefertes Secret lässt sich auf dem Gerät auslesen. Beachte vor einer Verteilung die [OAuth-Empfehlungen von GitHub](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/best-practices-for-creating-an-oauth-app).

### Codegenerierung und Makefile

Der [generierte Router](lib/core/presentation/routes/app_router.gr.dart) und Freezed-Dateien liegen bereits im Repository. Korrigiere zuerst die Quelldateien und prüfe die Generatorversionen. Starte die Generierung mit sauberem Arbeitsverzeichnis, da sie widersprüchliche Ausgaben löschen kann.

```sh
dart run build_runner build --delete-conflicting-outputs
git diff --stat
```

Für fortlaufende Änderungen ersetzt `dart run build_runner watch --delete-conflicting-outputs` den einmaligen Build.

| Ziel im [Makefile](Makefile) | Wirkung |
|---|---|
| `make run_mobile` | Ruft `flutter run` auf. |
| `make run_unit` | Gibt einen Hinweis aus. Der Testbefehl ist auskommentiert. |
| `make build_runner` | Bereinigt den Generatorzustand und erzeugt Dateien neu. |
| `make get_pub` und `make upgrade` | Beide löschen über `clean` die Lockdatei. `upgrade` aktualisiert auch Hauptversionen und ruft das nicht deklarierte `flutter_launcher_icons` auf. |
| `make build_ios_mobile` | Kann über das Ziel `commit` alle Änderungen mit `git add .` vormerken und einen interaktiven Commit starten. |

### Favoriten seitenweise laden

Eine Seite umfasst [15 Repositories](lib/github/core/infrastracture/pagination_config.dart). Stell dir vor, du hast 17 Favoriten. Die erste Seite enthält die Einträge 1 bis 15. Die zweite Seite beginnt im [lokalen Speicher](lib/github/repos/starred_repos/infrastracture/starred_repos_local_service.dart) bei Index 15 und enthält noch zwei Einträge.

1. Der [Notifier](lib/github/repos/core/application/paginated_repos_notifier.dart) beginnt mit Seite 1. Beim Nachladen bleiben vorhandene Zeilen sichtbar.
2. Die [Liste](lib/github/repos/core/presentation/paginated_repos_list_view.dart) prüft beim Scrollen, ob höchstens ein Drittel der sichtbaren Höhe bis zum Ende fehlt. Bei 600 Pixeln Höhe liegt die Schwelle 200 Pixel vor dem Ende.
3. Sobald `isNextPageAvailable` eine weitere Seite erlaubt, fordert die Liste sie an. Erst nach Erfolg erhöht der Notifier den Zähler und hängt die Ergebnisse an. Ein Fehler lässt die bisherigen Einträge stehen.

**Warum könnten die letzten zwei Einträge fehlen?** Der [Remote-Service](lib/github/repos/core/infrastracture/repos_remote_service.dart) speichert bei HTTP 200 die neuen Header, liest `maxPage` aber aus `previousHeaders`. Beim ersten Abruf ohne frühere Header fällt der Wert auf 1. Damit kann `page < maxPage` bereits auf Seite 1 falsch sein, obwohl der neue Link-Header eine zweite Seite nennt.

### Suche und Verlauf

Tippe gedanklich `flu` in die [Suchleiste](lib/search/presentation/search_bar.dart). Der [Verlauf](lib/search/infrastracture/search_history_repository.dart) prüft `startsWith(filter)`. Bei den gespeicherten Begriffen `flutter`, `Flutter` und `myflutter` passt nur `flutter`. Großschreibung und die Position am Wortanfang zählen.

Mit dem Absenden wechselt die App zur [Ergebnisseite](lib/github/repos/searched_repos/presentation/searched_repos_page.dart). Der [Suchdienst](lib/github/repos/searched_repos/infrastracture/searched_repos_remote_service.dart) sendet den Begriff als `q` und liest die Treffer aus `items`. Wählst du einen vorhandenen Vorschlag, entfernt die Verlaufstransaktion den Begriff und fügt ihn erneut ein. Die Anzeige kehrt die Reihenfolge um. So steht der Begriff wieder oben.

| Antwort des Listendienstes | [Favoriten](lib/github/repos/starred_repos/infrastracture/starred_repos_repository.dart) | [Suche](lib/github/repos/searched_repos/infrastracture/searched_repos_repository.dart) |
|---|---|---|
| `withNewData` | Seite speichern und anzeigen | Treffer direkt anzeigen |
| `notModified` | Lokale Seite als aktuell zurückgeben | Leere Seite mit `isFresh: false` |
| `noConnection` | Lokale Seite lesen und weitere Seiten anhand der gespeicherten Anzahl bestimmen | Leere Seite ohne weitere Seiten |

Die Suche speichert HTTP-Header, aber keine Trefferseiten. Deshalb kann eine leere Rückgabe auch bedeuten, dass der Server keine neuen Daten gesendet hat. Ein Test sollte diesen Fall von einer erfolgreichen Suche mit null Treffern unterscheiden.

### README und Sternstatus

Das [Detail-Repository](lib/github/detail/infrastracture/repo_detail_repository.dart) behandelt Text und persönlichen Stern getrennt. GitHub kann eine unveränderte README melden, obwohl du zwischenzeitlich im Browser einen Stern vergeben hast. Das Diagramm fasst die lokalen und entfernten Dienste unter dem Repository zusammen.

```mermaid
sequenceDiagram
    participant UI as Detailseite
    participant R as RepoDetailRepository
    participant API as GitHub
    participant DB as Sembast
    UI->>R: getRepoDetail(fullName)
    R->>API: GET README
    alt 200 OK
        API-->>R: Neuer Inhalt
        R->>API: GET Sternstatus
        R->>DB: upsertRepoDetail
        R-->>UI: Fresh.yes
    else 304 Not Modified
        R->>DB: getRepoDetail
        R->>API: GET Sternstatus
        R-->>UI: Fresh.yes
    else Keine Verbindung
        R->>DB: getRepoDetail
        R-->>UI: Fresh.no
    end
```

Bei `notModified` übernimmt der Code den neuen Sternstatus in die zurückgegebene Kopie. Nur `withNewData` schreibt den kompletten Datensatz neu. Ohne Verbindung kann die gespeicherte Kopie daher noch einen älteren Sternstatus enthalten. Fehlt der Eintrag ganz, ist `entity` gleich `null` und die Seite zeigt einen Hinweis.

**Stern ändern.** Der [Notifier](lib/github/detail/application/repo_detail_notifier.dart) merkt sich den bisherigen Zustand und schaltet das Symbol sofort um. Bei einem gemeldeten API-Fehler oder `null` setzt er es zurück. Bei Erfolg markiert er `hasStarredStatusChanged`. Beim Zurückgehen stößt die [Detailseite](lib/github/detail/presentation/repo_detail_page.dart) dann das Neuladen der ersten Favoritenseite an.

### API-Schnittstellen und Endpunkte

[GithubAuthenticator](lib/auth/infrastructure/github_authenticator.dart) öffnet `https://github.com/login/oauth/authorize` und verwendet `https://github.com/login/oauth/access_token` für den Codeaustausch. Für die folgenden Aufrufe ist `https://api.github.com` die Basis. `{owner}/{repo}` steht beispielsweise für `flutter/flutter`.

| Methode und Pfad | Auswertung im Code |
|---|---|
| [`GET /user/starred`](lib/github/repos/starred_repos/infrastracture/starred_repos_remote_service.dart) | `page` und `per_page` bestimmen den Ausschnitt. Die Antwort ist eine Liste. |
| [`GET /search/repositories`](lib/github/repos/searched_repos/infrastracture/searched_repos_remote_service.dart) | Zusätzlich geht `q` an GitHub. Die Liste liegt unter `items`. |
| [`GET /repos/{owner}/{repo}/readme`](lib/github/detail/infrastracture/repo_detail_remote_service.dart) | Der Dienst sendet `If-None-Match` und liest die Antwort als Text. Die WebView erwartet HTML. Das Antwortformat muss bei der Integration überprüft werden. |
| [`GET /user/starred/{owner}/{repo}`](lib/github/detail/infrastracture/repo_detail_remote_service.dart) | Der Code wertet 204 als markiert und 404 als unmarkiert aus. Bei erkanntem Verbindungsverlust liefert er `null`. |
| [`PUT` oder `DELETE /user/starred/{owner}/{repo}`](lib/github/detail/infrastracture/repo_detail_remote_service.dart) | Stern setzen oder entfernen. Der Dienst erwartet 204. |
| [`DELETE /applications/{clientId}/token`](lib/auth/infrastructure/github_authenticator.dart) | Beim Abmelden versucht die App den Token zu widerrufen. Ohne Verbindung löscht sie die lokalen Zugangsdaten. Der Widerruf auf GitHub bleibt dann unbestätigt. |

### Lokale Daten und Cache

[SembastDatabase](lib/core/infrastracture/sembast_database.dart) öffnet `db.sembast` im Dokumentenverzeichnis der App. Der [Zugangsdaten-Speicher](lib/auth/infrastructure/credentials_storage/secure_credentials_storage.dart) verwendet unabhängig davon `oauth_credentials` in Flutter Secure Storage.

| Sembast-Store | Schlüssel | Was bleibt erhalten? |
|---|---|---|
| [`starredRepos`](lib/github/repos/starred_repos/infrastracture/starred_repos_local_service.dart) | Fortlaufender Index ab 0 | Repository-Daten der abgerufenen Seiten. Aus 17 gespeicherten Einträgen ergeben sich zwei lokale Seiten. |
| [`repoDetails`](lib/github/detail/infrastracture/repo_detail_local_service.dart) | Vollständiger Name | Bis zu 50 Details. Beim Aufräumen entfernt der Dienst ältere Einträge nach letzter Nutzung und löscht die zugehörigen README-Header. |
| [`headers`](lib/github/core/infrastracture/github_headers_cache.dart) | Vollständige Anfrage-URI | [ETag und Seiteninformationen](lib/github/core/infrastracture/github_headers.dart). Unterschiedliche Seiten oder Suchbegriffe haben eigene Schlüssel. |
| [`searchHistory`](lib/search/infrastracture/search_history_repository.dart) | Ganzzahl | Bis zu zehn Suchbegriffe. Ein elfter neuer Begriff verdrängt den ältesten. |

**Beim Kontowechsel beachten.** Der Pfad zum Abmelden leert den Zugangsdaten-Speicher. Eine Löschung der vier Sembast-Stores ist dort nicht zu sehen. Insbesondere die Favoriten sind nach Position gespeichert. Prüfe die Trennung nach Konto, bevor mehrere Personen dieselbe Installation nutzen.

### Architektur und UML

Die [Provider](lib/github/core/shared/providers.dart) verbinden die Detailansicht mit ihren Diensten. Das folgende Diagramm zeigt die Abhängigkeiten. Den zeitlichen Ablauf findest du unter [README und Sternstatus](#readme-und-sternstatus).

```mermaid
classDiagram
    RepoDetailPage --> RepoDetailNotifier
    RepoDetailNotifier --> RepoDetailRepository
    RepoDetailRepository --> RepoDetailRemoteService
    RepoDetailRepository --> RepoDetailLocalService
    RepoDetailRemoteService --> GithubHeadersCache
    RepoDetailLocalService --> GithubHeadersCache
    class RepoDetailNotifier {
        getRepoDetail(fullRepoName)
        switchStarredStatus(repoDetail)
    }
    class RepoDetailRemoteService {
        getReadmeHtml(fullRepoName)
        getStarredStatus(fullRepoName)
    }
    class RepoDetailLocalService {
        getRepoDetail(fullRepoName)
        upsertRepoDetail(dto)
    }
```

Der Remote-Service legt Header ab. Der lokale Dienst kennt denselben Header-Cache, weil er beim Entfernen einer README auch deren ETag löschen muss. Sonst könnte eine spätere Anfrage eine unveränderte Version melden, deren Inhalt lokal fehlt.

### Wichtige Codefragmente

**Wann ist eine lokale Kopie aktuell?** Im [Favoriten-Repository](lib/github/repos/starred_repos/infrastracture/starred_repos_repository.dart) bestätigt `notModified` die vorhandene Seite. `Fresh.yes` sagt hier aus, dass GitHub den Stand bestätigt hat. Die eigentlichen Zeilen kommen aus Sembast.

```dart
notModified: (maxPage) async => Fresh.yes(
  await _localService.getPage(page).then(
        (_) => _.toDomain(),
      ),
  isNextPageAvailable: page < maxPage,
),
```

Die [Suche](lib/github/repos/searched_repos/infrastracture/searched_repos_repository.dart) verarbeitet nur `withNewData` gesondert. Alle anderen Varianten landen in dieser Zeile.

```dart
orElse: () => Fresh.no([], isNextPageAvailable: false),
```

Im ersten Beispiel entscheidet `page < maxPage` über das Nachladen. Im zweiten beendet `false` die Suche nach Folgeseiten. Für einen Test reichen vorbereitete Antworten der Dienste. Ein echtes GitHub-Konto ist dafür entbehrlich.

[Zurück zum Inhaltsverzeichnis](#inhaltsverzeichnis) · [English](#english)

## English

**RepoViewer is a mobile GitHub browser from the [Reso Coder Academy](https://resocoder.com/) Flutter Bootcamp.** Imagine searching for `flutter`, opening a repository and reading its README on a train. When the signal drops, the search term can still appear in your history and the README may still be on the device. Fetching the result list again requires a connection.

**Project status** · This learning snapshot has build errors. The [screenshots](#sign-in-screenshots) show an earlier version. You can follow the source tour without installing Flutter or signing in to GitHub.

### Tech stack overview

![RepoViewer centres on Flutter and Dart, with Riverpod for state, Dio and Sembast for data, and development tools below.](docs/tech-stack.svg)

Blue groups the interface, language and state management. Teal covers data and access. Orange marks development tools. Type size highlights the central technologies.

| Area | Technologies | Example in the project |
|---|---|---|
| Interface | Flutter, Material, AutoRoute | A [result row](lib/github/repos/core/presentation/repo_tile.dart) passes the selected repository to the detail screen. |
| State | Riverpod, Freezed, dartz | The [detail notifier](lib/github/detail/application/repo_detail_notifier.dart) tracks loading, success and failure. |
| Sign-in | oauth2, flutter_secure_storage | The [authenticator](lib/auth/infrastructure/github_authenticator.dart) processes GitHub’s response and passes credentials to [storage](lib/auth/infrastructure/credentials_storage/secure_credentials_storage.dart). |
| Network | Dio, GitHub REST API | The [list service](lib/github/repos/core/infrastracture/repos_remote_service.dart) requests one page at a time and reads HTTP headers. |
| Local data | Sembast | [Search history](lib/search/infrastracture/search_history_repository.dart) and [repository details](lib/github/detail/infrastracture/repo_detail_local_service.dart) have separate storage limits. |
| README | webview_flutter, url_launcher | The [detail screen](lib/github/detail/presentation/repo_detail_page.dart) embeds HTML and hands other links to an external handler. |

[Dependencies](pubspec.yaml) · [Resolved versions](pubspec.lock) · [GitHub feature providers](lib/github/core/shared/providers.dart)

### FAQ (English)

<details>
<summary><strong>Can I run this checkout straight away?</strong></summary>

The entry point in [main.dart](lib/main.dart) expects `AppWidget`. The class in [app_widget.dart](lib/core/presentation/app_widget.dart) is called `AppWiget`. The same file spells `async` as `asnyc`. These issues block startup before sign-in.

</details>

<details>
<summary><strong>Why does the starred screen only contain a Sign Out button?</strong></summary>

The project has a [data source](lib/github/repos/starred_repos/infrastracture/starred_repos_repository.dart) and a [reusable list](lib/github/repos/core/presentation/paginated_repos_list_view.dart). The [starred screen](lib/github/repos/starred_repos/presentation/starred_repos_page.dart) currently builds only a sign-out button. It still needs to connect the list and search entry point.

</details>

<details>
<summary><strong>What does the number next to the star mean?</strong></summary>

The [list row](lib/github/repos/core/presentation/repo_tile.dart) displays the total `stargazersCount`. The [detail service](lib/github/detail/infrastracture/repo_detail_remote_service.dart) separately checks whether you have starred the repository. A popular project may be missing from your own list.

</details>

<details>
<summary><strong>Why can I read a cached README but not change the star?</strong></summary>

When the code detects a connection loss, [Fresh.no](lib/core/domain/fresh.dart) marks the local copy as potentially stale. The detail screen disables the star. There is no queue for sending changes later.

</details>

### Two-minute tour

| Time | Open | What to look for |
|---|---|---|
| 0:00 | [Both screenshots](#sign-in-screenshots) | Where does the Flutter interface end and GitHub sign-in begin? |
| 0:30 | [Search bar](lib/search/presentation/search_bar.dart) | As you type, `onQueryChanged` filters history. Submitting or choosing a suggestion opens the search results. |
| 1:00 | [Result row](lib/github/repos/core/presentation/repo_tile.dart) | `RepoDetailRoute(repo: repo)` carries the selected object. The detail screen then uses its `fullName`, such as `flutter/flutter`. |
| 1:30 | [Detail repository](lib/github/detail/infrastracture/repo_detail_repository.dart) | Compare `withNewData`, `notModified` and `noConnection`. Two paths read the same local copy. Only one of those confirms it is up to date. |

### Sign-in screenshots

| 1 · Welcome | 2 · GitHub sign-in |
|:---:|:---:|
| <img src="09-08-2023_09-23-41.jpg" alt="Repo Viewer with a green Sign In button" width="230"> | <img src="09-08-2023_09-23-15.jpg" alt="GitHub sign-in form for Repo Viewer" width="230"> |
| [SignInPage](lib/auth/presentation/sign_in_page.dart) | [AuthorizationPage](lib/auth/presentation/authorization_page.dart) |

**Sign In** starts authorization. The second image shows GitHub’s form. The [sign-in page](lib/auth/presentation/sign_in_page.dart) waits for the redirect using a `Completer<Uri>`. The [WebView](lib/auth/presentation/authorization_page.dart) intercepts the navigation and returns the URL to the app.

### Screen flow

The [router](lib/core/presentation/routes/app_router.dart) defines six screens. Dashed arrows mark transitions that still need controls on the starred screen. Other arrows trace the intended logic in the source.

```mermaid
flowchart TD
    A["Splash"] --> B{"Signed in?"}
    B -->|No| C["Sign In"]
    C --> D["GitHub OAuth"]
    B -->|Yes| E["Starred"]
    D -->|Success| E
    E -.-> F["Search"]
    E -.-> G["README"]
    F --> G
```

| Route | Input and responsibility |
|---|---|
| [Splash](lib/splash/presentation/splash_page.dart) | The initial screen covers the session check. |
| [`/sign-in`](lib/auth/presentation/sign_in_page.dart) → [`/auth`](lib/auth/presentation/authorization_page.dart) | The app passes an authorization URL and a redirect callback. |
| [`/starred`](lib/github/repos/starred_repos/presentation/starred_repos_page.dart) | Destination after sign-in. The router expects `StarredReposPage` while the file defines `StarredResposPage`. |
| [`/search`](lib/github/repos/searched_repos/presentation/searched_repos_page.dart) | `searchTerm` selects the first page of results. A new search replaces earlier search screens back to the starred route. |
| [`/detail`](lib/github/detail/presentation/repo_detail_page.dart) | `repo` supplies the title, avatar and full name. The README loads separately. |

### Local setup

Start with Git and Flutter. The [package manifest](pubspec.yaml) requires Dart `>=3.0.1 <4.0.0` and leaves the Flutter version unpinned. For a later device test, prepare an Android toolchain and emulator or device, or macOS with Xcode for iOS. Sign-in uses `dart:io` and a mobile WebView. Web and desktop support remains unverified despite the platform directories.

```sh
git clone https://github.com/jonasermert/RepoViewer.git
cd RepoViewer
flutter doctor -v
flutter pub get
flutter analyze
```

`flutter doctor -v` checks the local toolchain. If `flutter pub get` resolves the packages, `flutter analyze` can identify source issues. These checks require no OAuth credentials.

### Known build blockers

| Order | Finding | Next step |
|---|---|---|
| 1 · Startup | [main.dart](lib/main.dart) uses `ProviderScope` without its import. The [app widget](lib/core/presentation/app_widget.dart) and [starred screen](lib/github/repos/starred_repos/presentation/starred_repos_page.dart) contain syntax and naming errors. | Align imports, class names, method parameters and the router instance. |
| 2 · Paths | [Providers](lib/github/core/shared/providers.dart) import `infrastructure` while several folders use `infrastracture`. The [detail repository](lib/github/detail/infrastracture/repo_detail_repository.dart) uses `resocoder_repo_viewer` and the app widget uses `repoviwer`. | Use the package name `repoviewer` consistently. Check singular and plural forms in [credential storage](lib/auth/infrastructure/credentials_storage/credentials_storage.dart) too. |
| 3 · Packages | Direct dependencies are missing for `flutter_dotenv`, `http`, `path` and `path_provider`, among others. The [search bar](lib/search/presentation/search_bar.dart) uses `FloatingSearchBar` without a matching import. | Compare direct imports with the manifest and resolve the search component. |
| 4 · Interface | [Authorization](lib/auth/presentation/authorization_page.dart) and [details](lib/github/detail/presentation/repo_detail_page.dart) use `WebView`. The manifest declares `webview_flutter: ^4.2.1`. | Migrate both screens to the [controller and widget API](https://pub.dev/packages/webview_flutter/versions/4.2.1). Review `WebView.platform` and `SurfaceAndroidWebView` as well. |
| 5 · Integration | [Core providers](lib/core/shared/providers.dart) construct `SembastDatabase()` and `Dio()`. The startup path lacks [database initialization](lib/core/infrastracture/sembast_database.dart) and [OAuth interceptor](lib/auth/infrastructure/oauth2_interceptor.dart) registration. | Open the database before first use, configure the API client and connect the starred list to its screen. |

### GitHub OAuth setup

The [authenticator](lib/auth/infrastructure/github_authenticator.dart) expects a GitHub OAuth App. For a future integration test, match the **Authorization callback URL** in [developer settings](https://github.com/settings/developers) to `http://localhost:3000/callback`. The code requests `read:user` and `repo`. Review which permissions the test actually needs.

[.env.sample](.env.sample) names `CLIENT_ID` and `CLIENT_SECRET`. The current [.gitignore](.gitignore) leaves `.env` unprotected. In a fresh clone, add a local Git exclusion first. Check that `git check-ignore` reports the rule. `cp -n` preserves any existing file.

```sh
printf '\n/.env\n' >> .git/info/exclude
git check-ignore -v .env
cp -n .env.sample .env
```

**Creating the file alone will not enable sign-in.** The source imports `flutter_dotenv`, but the package declaration, Flutter asset entry and loading step before `runApp` are missing. Use placeholders for the walkthrough. Keep credentials out of Git. A secret shipped in a mobile app can be extracted from the device. Review [GitHub’s OAuth guidance](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/best-practices-for-creating-an-oauth-app) before distribution.

### Code generation and Makefile

The [generated router](lib/core/presentation/routes/app_router.gr.dart) and Freezed outputs are checked in. Fix the source files and check generator versions first. Start with a clean working tree because generation can delete conflicting outputs.

```sh
dart run build_runner build --delete-conflicting-outputs
git diff --stat
```

For continuous generation, use `dart run build_runner watch --delete-conflicting-outputs` in place of the one-off build.

| [Makefile](Makefile) target | Effect |
|---|---|
| `make run_mobile` | Calls `flutter run`. |
| `make run_unit` | Prints a message. The test command is commented out. |
| `make build_runner` | Cleans generator state and regenerates files. |
| `make get_pub` and `make upgrade` | Both remove the lockfile through `clean`. The upgrade also changes major versions and invokes the undeclared `flutter_launcher_icons` package. |
| `make build_ios_mobile` | Its `commit` prerequisite can stage all changes with `git add .` and start an interactive commit. |

### Loading starred repositories

Each page holds [15 repositories](lib/github/core/infrastracture/pagination_config.dart). With 17 starred projects, page one contains entries 1 through 15. Page two starts at index 15 in [local storage](lib/github/repos/starred_repos/infrastracture/starred_repos_local_service.dart) and contains the remaining two.

1. The [notifier](lib/github/repos/core/application/paginated_repos_notifier.dart) starts at page 1. Existing rows stay visible as the next page loads.
2. On scroll, the [list](lib/github/repos/core/presentation/paginated_repos_list_view.dart) checks whether the remaining distance is at most one third of the viewport height. For a 600-pixel viewport, the threshold is 200 pixels from the end.
3. If `isNextPageAvailable` allows another page, the list requests it. On success the notifier increments its counter and appends the results. A failure preserves the earlier entries.

**Where could the last two entries go?** On HTTP 200 the [remote service](lib/github/repos/core/infrastracture/repos_remote_service.dart) saves the new headers but reads `maxPage` from `previousHeaders`. Without earlier headers the value defaults to 1. The first page can therefore fail the `page < maxPage` check even when the new Link header points to page two.

### Search and history

Imagine typing `flu` into the [search bar](lib/search/presentation/search_bar.dart). The [history repository](lib/search/infrastracture/search_history_repository.dart) checks `startsWith(filter)`. Of three saved terms, `flutter`, `Flutter` and `myflutter`, only `flutter` matches. Case and position both matter.

Submitting opens the [results screen](lib/github/repos/searched_repos/presentation/searched_repos_page.dart). The [search service](lib/github/repos/searched_repos/infrastracture/searched_repos_remote_service.dart) sends the query as `q` and reads matches from `items`. Choosing an existing suggestion removes and reinserts that term in one transaction. The display reverses the order, putting the selected term back on top.

| List service response | [Starred repositories](lib/github/repos/starred_repos/infrastracture/starred_repos_repository.dart) | [Search](lib/github/repos/searched_repos/infrastracture/searched_repos_repository.dart) |
|---|---|---|
| `withNewData` | Store and display the page | Display matches directly |
| `notModified` | Return the local page as current | Empty page with `isFresh: false` |
| `noConnection` | Read the local page and use the stored count to check for more pages | Empty page with no further pages |

Search stores HTTP headers but no result pages. An empty response can therefore mean that the server sent no new data. A test should distinguish this case from a successful search with zero matches.

### README and star status

The [detail repository](lib/github/detail/infrastracture/repo_detail_repository.dart) handles the text and your star separately. GitHub can report an unchanged README even if you have since starred the project in a browser. The diagram groups the local and remote services under the repository.

```mermaid
sequenceDiagram
    participant UI as Detail screen
    participant R as RepoDetailRepository
    participant API as GitHub
    participant DB as Sembast
    UI->>R: getRepoDetail(fullName)
    R->>API: GET README
    alt 200 OK
        API-->>R: New content
        R->>API: GET star status
        R->>DB: upsertRepoDetail
        R-->>UI: Fresh.yes
    else 304 Not Modified
        R->>DB: getRepoDetail
        R->>API: GET star status
        R-->>UI: Fresh.yes
    else No connection
        R->>DB: getRepoDetail
        R-->>UI: Fresh.no
    end
```

For `notModified`, the code updates the star in the returned copy. Only `withNewData` writes the entire record back. The next offline read may therefore show an older star. If there is no record, `entity` is `null` and the screen shows an empty state.

**Changing a star.** The [notifier](lib/github/detail/application/repo_detail_notifier.dart) saves the previous state and flips the icon immediately. A reported API failure or `null` restores the previous state. Success sets `hasStarredStatusChanged`. When you go back, the [detail screen](lib/github/detail/presentation/repo_detail_page.dart) then requests the first page of starred repositories again.

### API endpoints

[GithubAuthenticator](lib/auth/infrastructure/github_authenticator.dart) opens `https://github.com/login/oauth/authorize` and uses `https://github.com/login/oauth/access_token` for the code exchange. The following requests use `https://api.github.com` as their base. For example, `{owner}/{repo}` can stand for `flutter/flutter`.

| Method and path | How the code handles it |
|---|---|
| [`GET /user/starred`](lib/github/repos/starred_repos/infrastracture/starred_repos_remote_service.dart) | `page` and `per_page` select a slice. The response is a list. |
| [`GET /search/repositories`](lib/github/repos/searched_repos/infrastracture/searched_repos_remote_service.dart) | Adds `q` and reads the list from `items`. |
| [`GET /repos/{owner}/{repo}/readme`](lib/github/detail/infrastracture/repo_detail_remote_service.dart) | Sends `If-None-Match` and reads plain text. The WebView expects HTML. Verify the response format during integration. |
| [`GET /user/starred/{owner}/{repo}`](lib/github/detail/infrastracture/repo_detail_remote_service.dart) | Maps 204 to starred and 404 to unstarred. A detected connection loss returns `null`. |
| [`PUT` or `DELETE /user/starred/{owner}/{repo}`](lib/github/detail/infrastracture/repo_detail_remote_service.dart) | Adds or removes a star. The service expects 204. |
| [`DELETE /applications/{clientId}/token`](lib/auth/infrastructure/github_authenticator.dart) | Sign-out attempts to revoke the token. If offline, it clears local credentials. Revocation on GitHub remains unconfirmed. |

### Local data and cache

[SembastDatabase](lib/core/infrastracture/sembast_database.dart) opens `db.sembast` in the app’s documents directory. The separate [credential store](lib/auth/infrastructure/credentials_storage/secure_credentials_storage.dart) uses the key `oauth_credentials` in Flutter Secure Storage.

| Sembast store | Key | What survives? |
|---|---|---|
| [`starredRepos`](lib/github/repos/starred_repos/infrastracture/starred_repos_local_service.dart) | Zero-based index | Repository data for fetched pages. Seventeen stored entries give two local pages. |
| [`repoDetails`](lib/github/detail/infrastracture/repo_detail_local_service.dart) | Full name | Up to 50 records. Cleanup evicts the least recently used records and removes the corresponding README headers. |
| [`headers`](lib/github/core/infrastracture/github_headers_cache.dart) | Full request URI | [ETag and pagination data](lib/github/core/infrastracture/github_headers.dart). Different pages and search terms have separate keys. |
| [`searchHistory`](lib/search/infrastracture/search_history_repository.dart) | Integer | Up to ten terms. An eleventh distinct term displaces the oldest. |

**Switching accounts.** Sign-out clears credential storage. The sign-out path shows no cleanup of the four Sembast stores. Starred entries in particular use positional keys. Check account separation before sharing an installation between users.

### Architecture and UML

The [providers](lib/github/core/shared/providers.dart) connect the detail screen to its services. The diagram shows dependencies. For the order of calls, see [README and star status](#readme-and-star-status).

```mermaid
classDiagram
    RepoDetailPage --> RepoDetailNotifier
    RepoDetailNotifier --> RepoDetailRepository
    RepoDetailRepository --> RepoDetailRemoteService
    RepoDetailRepository --> RepoDetailLocalService
    RepoDetailRemoteService --> GithubHeadersCache
    RepoDetailLocalService --> GithubHeadersCache
    class RepoDetailNotifier {
        getRepoDetail(fullRepoName)
        switchStarredStatus(repoDetail)
    }
    class RepoDetailRemoteService {
        getReadmeHtml(fullRepoName)
        getStarredStatus(fullRepoName)
    }
    class RepoDetailLocalService {
        getRepoDetail(fullRepoName)
        upsertRepoDetail(dto)
    }
```

The remote service saves response headers. The local service shares the header cache because evicting a README also requires deleting its ETag. Keeping that tag could produce an unchanged response for content that is no longer on the device.

### Key code excerpts

**When is a local copy current?** In the [starred repository](lib/github/repos/starred_repos/infrastracture/starred_repos_repository.dart), `notModified` confirms the existing page. Here `Fresh.yes` means GitHub has validated the data. The rows themselves come from Sembast.

```dart
notModified: (maxPage) async => Fresh.yes(
  await _localService.getPage(page).then(
        (_) => _.toDomain(),
      ),
  isNextPageAvailable: page < maxPage,
),
```

The [search repository](lib/github/repos/searched_repos/infrastracture/searched_repos_repository.dart) only handles `withNewData` explicitly. Every other variant reaches this line.

```dart
orElse: () => Fresh.no([], isNextPageAvailable: false),
```

In the first example, `page < maxPage` decides whether to fetch another page. In the second, `false` stops pagination. Tests can supply both responses through fake services without a GitHub account.

## Project context and license

This repository records coursework from the [Reso Coder Academy](https://resocoder.com/). It contains no LICENSE file, so this README does not assign an open-source license.

[Back to contents](#inhaltsverzeichnis) · [Deutsch](#deutsch)
