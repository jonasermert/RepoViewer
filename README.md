# RepoViewer · GitHub mit Flutter

## Inhaltsverzeichnis

**[Deutsch](#deutsch)** · [Rundgang in zwei Minuten](#rundgang-in-zwei-minuten) · [Screenshots](#screenshots-der-anmeldung)

**[English](#english)** · [Two-minute tour](#two-minute-tour) · [Screenshots](#sign-in-screenshots)

<details open>
<summary><strong>Deutsch · Kapitelübersicht</strong></summary>

1. **App kennenlernen**
   - [Tech-Stack-Übersicht](#tech-stack-übersicht)
   - [FAQ (Deutsch)](#faq-deutsch)
   - [Rundgang in zwei Minuten](#rundgang-in-zwei-minuten)

2. **Oberfläche und Navigation**
   - [Screenshots der Anmeldung](#screenshots-der-anmeldung)
   - [Navigationsfluss](#navigationsfluss)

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

## Development prerequisites

Use the Flutter SDK with a bundled Dart SDK satisfying the declared constraint `>=3.0.1 <4.0.0` in [pubspec.yaml](pubspec.yaml). The repository does not pin a Flutter version. Dependency constraints and existing source APIs need to be reconciled before assuming compatibility with a current SDK.

For mobile development, prepare an Android device/emulator and Android toolchain, or macOS with Xcode and the iOS toolchain. Platform folders exist for Android, iOS, Linux, macOS, Windows and web, but their presence does not establish working support. The authentication UI uses `dart:io` and the older mobile WebView API; web and desktop support have not been established.

Check the local toolchain and fetch the declared dependencies from the project root:

```sh
git clone https://github.com/jonasermert/RepoViewer.git
cd RepoViewer
flutter doctor
flutter pub get
```

## GitHub OAuth configuration

Register a GitHub OAuth App in your GitHub account's developer settings. Set its authorization callback URL to `http://localhost:3000/callback`, matching `GithubAuthenticator.redirectUrl` in [github_authenticator.dart](lib/auth/infrastructure/github_authenticator.dart). The authorization WebView intercepts this redirect in the app. The old README's `http://localhost:8080` homepage value was not the callback configured in the source.

The [.env.sample](.env.sample) file documents the expected variable names. A local configuration would look like this:

```dotenv
CLIENT_ID=your_oauth_app_client_id
CLIENT_SECRET=your_oauth_app_client_secret
```

Copy the sample only as a starting point:

```sh
cp .env.sample .env
```

Creating this file alone does not configure the current app. The authenticator imports `flutter_dotenv`, but that package is absent from the declared dependencies, `.env` is not declared as a Flutter asset, and [main.dart](lib/main.dart) does not load dotenv before starting the app. Complete that wiring before attempting OAuth sign-in.

The current [.gitignore](.gitignore) also does not exclude `.env`; add a local exclusion or an appropriate ignore rule before placing real credentials there. Do not commit credentials. A secret bundled into a distributed client cannot be treated as confidential, so review the OAuth design before distributing an app built from this learning project.

## Code generation and local checks

The project uses Freezed and AutoRoute generators, with generated Dart files already checked in. After changing their source models or routes, regenerate them with:

```sh
dart run build_runner build --delete-conflicting-outputs
```

During development, the equivalent watch command is:

```sh
dart run build_runner watch --delete-conflicting-outputs
```

Once the existing source and dependency issues are resolved, use Flutter's analysis, test and run commands:

```sh
flutter analyze
flutter test
flutter run
```

These commands are provided for the repair and development workflow; successful analysis, tests or startup are not claimed for the current snapshot.

## Known limitations in the current checkout

The app entry point refers to `AppWidget`, while [app_widget.dart](lib/core/presentation/app_widget.dart) declares `AppWiget` and contains syntax errors such as `asnyc`. Imports also contain inconsistent package names and paths, including `repoviwer`, `resocoder_repo_viewer` and differing `infrastructure`/`infrastracture` spellings. Several imports therefore do not match the checked-in files.

The authenticator expects `credential_storage/credential_storage.dart`, while the repository contains `credentials_storage/credentials_storage.dart`. Some directly imported packages, including `flutter_dotenv`, `http`, `path` and `path_provider`, are not declared as direct dependencies.

The declared `webview_flutter: ^4.2.1` dependency conflicts with older calls such as `WebView`, `WebView.platform` and `SurfaceAndroidWebView`. The repository needs an API migration or an intentional dependency alignment before those screens can build.

The only checked-in test, [test/widget_test.dart](test/widget_test.dart), is the default counter example and refers to `MyApp`, which the current entry point does not define. It does not validate RepoViewer's behavior.

The [Dart workflow](.github/workflows/dart.yml) installs a standalone Dart SDK and invokes `dart pub get`, `dart analyze` and `dart test`. It does not install Flutter despite this package depending on the Flutter SDK, so it is not a working Flutter validation setup as written.

## Project organization

[lib/auth](lib/auth) contains authentication state, OAuth integration, credential storage and sign-in UI. [lib/github](lib/github) groups shared GitHub models, repository search, starred repositories and detail views. [lib/search](lib/search) contains search history and search UI, while [lib/core](lib/core) holds shared presentation, routing, networking and database support. [lib/splash](lib/splash) contains the splash screen.

Features generally separate `application`, `domain`, infrastructure and `presentation` concerns. Hooks/Riverpod provide state management, Dio handles API requests, Freezed models immutable data, AutoRoute handles navigation and Sembast provides local persistence. Existing folder spelling is retained in repository links and source references.

## Makefile notes

The [Makefile](Makefile) includes convenience targets, but some have broader side effects than their names suggest. `make run_mobile` wraps `flutter run`, and `make build_runner` cleans and regenerates generated code.

`make run_unit` currently prints a message without running tests because its test command is commented out. Use `flutter test` directly when validating tests.

`make upgrade` removes the lockfile through its clean dependency, upgrades major dependency versions and invokes icon generation even though `flutter_launcher_icons` is not declared in pubspec.yaml. `make build_ios_mobile` also invokes a commit target that stages all changes and opens an interactive commit. Use explicit Flutter commands when you need predictable setup or validation steps.

## Project context and license

This repository records coursework from the [Reso Coder Academy](https://resocoder.com/). It contains no LICENSE file, so this README does not assign an open-source license.

[Back to contents](#inhaltsverzeichnis) · [Deutsch](#deutsch)
