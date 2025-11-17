# Are You Fake News: Ein KI-gestütztes System zur Erkennung von Nachrichtenverzerrungen und Fehlinformationen

## Einleitung

In einer Zeit, in der die digitale Informationsflut stetig zunimmt und die Grenzen zwischen seriösem Journalismus und Desinformation zunehmend verschwimmen, wird die Fähigkeit, vertrauenswürdige Nachrichtenquellen von manipulativen oder unzuverlässigen zu unterscheiden, zu einer essentiellen Kompetenz. Das Open-Source-Projekt "Are You Fake News" adressiert genau diese Herausforderung durch den Einsatz modernster Technologien aus den Bereichen Natural Language Processing (NLP) und Deep Learning. Das System analysiert Nachrichtenwebsites in Echtzeit und liefert umfassende Bewertungen hinsichtlich politischer Ausrichtung, journalistischer Genauigkeit und inhaltlicher Charakteristika.

Dieses ambitionierte Projekt kombiniert Webscaping-Technologien, maschinelles Lernen und eine skalierbare Microservice-Architektur, um Nutzern ein leistungsfähiges Werkzeug zur Medienkompetenz an die Hand zu geben. Mit einer Trainingsdatenbank von über 3000 kategorisierten Nachrichtenquellen und einem auf Convolutional Neural Networks basierenden Klassifikationsmodell bietet "Are You Fake News" eine datengetriebene Perspektive auf die Glaubwürdigkeit und Ausrichtung von Nachrichtenmedien.

## Die technologische Grundlage

### Architektur und Design

Das Herzstück von "Are You Fake News" ist eine moderne Microservice-Architektur, die aus sieben spezialisierten Komponenten besteht. Diese modulare Struktur ermöglicht nicht nur eine klare Trennung der Verantwortlichkeiten, sondern auch eine flexible Skalierbarkeit und einfache Wartbarkeit. Die Hauptkomponenten kommunizieren über HTTP-REST-APIs und nutzen JSON als Datenaustauschformat.

Der **Web Service** bildet die Benutzerschnittstelle und ist als Flask-Anwendung implementiert. Hier können Nutzer die URL einer Nachrichtenwebsite eingeben, die sie analysieren möchten. Der Service validiert die Eingabe und leitet die Anfrage an den Control Flow Service weiter.

Der **Control Flow Service** fungiert als Orchestrator des gesamten Systems. Er koordiniert die Kommunikation zwischen allen anderen Services, implementiert die Caching-Logik und verwaltet die Interaktion mit externen AWS Lambda-Funktionen. Diese zentrale Komponente ist entscheidend für die Effizienz des Gesamtsystems, da sie redundante Verarbeitungen durch ein intelligentes Caching-System mit einer fünfstündigen Gültigkeitsdauer vermeidet.

Der **Predict Service** stellt das neuronale Herzstück des Systems dar. Hier wird ein vortrainiertes Convolutional Neural Network (CNN) geladen, das Artikeltexte in 2000-dimensionale Vektoren transformiert und anschließend Wahrscheinlichkeitswerte für 17 verschiedene Klassifikationslabels berechnet. Die Verwendung von TensorFlow und Keras ermöglicht eine effiziente Inferenz, auch wenn große Mengen von Artikeln gleichzeitig verarbeitet werden müssen.

Der **Plotter Service** übernimmt die Visualisierung der Analyseergebnisse. Mit Matplotlib werden drei verschiedene Diagramme generiert: eines für das politische Spektrum, eines für die Genauigkeitsbewertung und eines für inhaltliche Charakteristika wie Satire, Verschwörungstheorien oder Hassrede. Diese visuellen Darstellungen machen die komplexen Klassifikationsergebnisse für Nutzer leicht verständlich und interpretierbar.

### Datenspeicherung und -verwaltung

MongoDB dient als zentrale Datenbank des Systems und verwaltet mehrere spezialisierte Collections. Die **articles**-Collection enthält die rohen Artikeltexte samt ihrer Bias-Labels, die als Trainingsdaten dienen. Die **queries**-Collection speichert Nutzeranfragen und deren Ergebnisse, während die **cache**-Collection kürzlich analysierte Websites vorhält, um redundante Verarbeitungen zu vermeiden. Die **all_sources**-Collection enthält die Masterliste von über 3000 kategorisierten Nachrichtenquellen, die aus den renommierten Datenbanken OpenSources.co und MediaBiasFactCheck.com zusammengetragen wurden.

### Externe Dienste und Cloud-Integration

Das System nutzt AWS Lambda-Funktionen für ressourcenintensive I/O-Operationen. Die **Scraper Lambda** durchsucht eine eingereichte Website nach Artikel-URLs mittels der Newspaper-Bibliothek. Die **Meta Scraper Lambda** extrahiert anschließend den Volltext dieser Artikel. Diese Auslagerung an serverlose Funktionen ermöglicht eine hohe Parallelisierung und reduziert die Last auf den Hauptservices erheblich.

Optional können generierte Visualisierungen auch auf Google Cloud Storage oder Amazon S3 gespeichert werden, was in verteilten Deployment-Szenarien von Vorteil ist.

## Der Analyseprozess im Detail

### Datensammlung und -aufbereitung

Wenn ein Nutzer eine Nachrichtenwebsite zur Analyse einreicht, durchläuft das System einen mehrstufigen Verarbeitungsprozess. Zunächst prüft der Control Flow Service, ob die Website bereits innerhalb der letzten fünf Stunden analysiert wurde. Falls ja, werden die gespeicherten Ergebnisse aus der MongoDB abgerufen und direkt zurückgegeben – ein effizienter Mechanismus, der sowohl Rechenressourcen spart als auch die Antwortzeit drastisch reduziert.

Bei einer neuen oder veralteten Anfrage wird die AWS Lambda Scraper-Funktion aufgerufen, die die Website nach Artikel-URLs durchsucht. Die Newspaper3k-Bibliothek, eine leistungsstarke Python-Bibliothek für Nachrichtenextraktion, identifiziert automatisch Nachrichtenartikel und deren URLs. Das System verarbeitet bis zu 100 Artikel pro Anfrage, um eine repräsentative Stichprobe zu gewährleisten, ohne die Performance zu beeinträchtigen.

Anschließend werden diese URLs an die Meta Scraper Lambda gesendet, die in einem hochgradig parallelisierten Prozess den Volltext jedes Artikels extrahiert. Dabei kommt erneut die Newspaper-Bibliothek zum Einsatz, die HTML-Inhalte intelligent analysiert und den Haupttext von Werbung, Navigationselementen und anderen Störfaktoren trennt.

Ein wichtiger Filterungschritt folgt: Das System verwendet die langdetect-Bibliothek, um die Sprache der Artikel zu identifizieren. Nur englischsprachige Artikel mit mindestens 200 Wörtern werden zur weiteren Verarbeitung zugelassen. Diese Einschränkung ist notwendig, da das neuronale Netzwerk ausschließlich auf englischen Texten trainiert wurde und kurze Texte nicht genügend Kontext für eine zuverlässige Klassifikation bieten.

### Natural Language Processing und Klassifikation

Der extrahierte und gefilterte Text wird nun zum Predict Service gesendet. Hier erfolgt zunächst eine Vektorisierung mittels eines vortrainierten Keras Tokenizers. Dieser transformiert jeden Artikeltext in eine Sequenz von Integer-Werten, wobei jede Zahl einem Wort im gelernten Vokabular von etwa 20.000 Wörtern entspricht. Die Sequenzen werden auf eine einheitliche Länge von 2000 Dimensionen gebracht – kürzere Texte werden gepaddet, längere abgeschnitten.

Das Convolutional Neural Network verarbeitet diese Vektorrepräsentationen durch mehrere Faltungsschichten, die charakteristische Textmuster erkennen. Im Gegensatz zu traditionellen Feedforward-Netzwerken sind CNNs besonders effektiv bei der Erkennung lokaler Muster und N-Gramme, was für die Identifikation stilistischer Merkmale und Formulierungsmuster in Texten von großem Vorteil ist.

Die finale Ausgabeschicht des Netzwerks produziert 17 unabhängige Wahrscheinlichkeitswerte zwischen 0 und 1 – einen für jede Klassifikationskategorie. Diese Multi-Label-Klassifikation ermöglicht es, dass ein Artikel gleichzeitig mehrere Eigenschaften aufweisen kann, etwa "left-center" in der politischen Ausrichtung, "high" in der Genauigkeit und "pro-science" in den inhaltlichen Charakteristika.

### Aggregation und Visualisierung

Da typischerweise Dutzende von Artikeln analysiert werden, müssen die individuellen Vorhersagen zu einer Gesamtbewertung der Website aggregiert werden. Das System berechnet den Median der Scores über alle analysierten Artikel hinweg. Die Verwendung des Medians statt des Durchschnitts macht die Bewertung robuster gegenüber Ausreißern – einzelne atypische Artikel können das Gesamtergebnis nicht verzerren.

Diese aggregierten Scores werden an den Plotter Service übermittelt, der drei aussagekräftige Visualisierungen generiert. Die Diagramme verwenden Farbcodierungen, um die Interpretation zu erleichtern: Das politische Spektrum wird auf einer Links-Rechts-Achse dargestellt, die Genauigkeitsbewertung verwendet ein Ampelsystem, und die inhaltlichen Charakteristika werden als Balkendiagramm präsentiert.

## Die Trainingsdaten: Grundlage für verlässliche Vorhersagen

### Datenquellen und Qualitätssicherung

Die Qualität jedes Machine-Learning-Modells hängt fundamental von der Qualität seiner Trainingsdaten ab. "Are You Fake News" nutzt zwei etablierte und in der Medienforschung anerkannte Datenquellen: OpenSources.co und MediaBiasFactCheck.com.

OpenSources.co war eine Community-getriebene Datenbank, die Nachrichtenquellen nach verschiedenen Kriterien kategorisierte. MediaBiasFactCheck.com ist eine professionelle Website, die seit Jahren Medienquellen analysiert und nach ihrer politischen Ausrichtung sowie ihrer faktischen Genauigkeit bewertet. Die Kombination dieser beiden Quellen schafft eine umfassende und ausgewogene Datenbasis.

Der **Gather Data Service** übernimmt die Aufgabe, von diesen über 3000 kategorisierten Nachrichtenquellen Artikel zu sammeln. Für jede Quelle werden die Bias-Labels (politische Ausrichtung, Genauigkeit, inhaltliche Charakteristika) aus den beiden Datenbanken extrahiert und harmonisiert. Da die Kategorisierungsschemata nicht vollständig übereinstimmen, implementiert das System komplexe Mapping-Regeln mit über 100 Ersetzungsmustern, um die Labels zu standardisieren.

### Der Crawling-Prozess

Der Webcrawler nutzt wiederum die Newspaper-Bibliothek, um von jeder Nachrichtenquelle automatisch Artikel zu entdecken und herunterzuladen. Ein Thread-Pool mit 150 gleichzeitigen Workern ermöglicht eine massive Parallelisierung. Für jede Quelle werden bis zu 1000 Artikel gesammelt, wobei strenge Qualitätskriterien angewendet werden.

Jeder Artikel muss mehrere Filter passieren: Die Spracherkennung stellt sicher, dass nur englische Texte gespeichert werden. Eine Mindestlänge von 200 Wörtern garantiert, dass genügend Kontext für die Klassifikation vorhanden ist. Duplikate werden über MD5-Hashing der URLs identifiziert und ausgeschlossen.

Der gesamte Crawling-Prozess für alle 3000 Quellen dauert etwa 6 bis 12 Stunden und erzeugt eine umfangreiche Datenbank mit Zehntausenden klassifizierten Artikeln. Diese werden in der MongoDB gespeichert, wobei jeder Artikel seinen Volltext, Titel, URL, Quelle und die zugehörigen Bias-Labels enthält.

### Klassenausgleich und Datenqualität

Ein bekanntes und im Code dokumentiertes Problem ist das Klassenungleichgewicht in den Trainingsdaten. Einige wichtige Kategorien, insbesondere "hate" (Hassrede) und "conspiracy" (Verschwörungstheorien), sind in den gesammelten Daten unterrepräsentiert. Dies liegt daran, dass es weniger Nachrichtenquellen gibt, die ausschließlich oder überwiegend solche Inhalte veröffentlichen.

Dieses Ungleichgewicht kann die Vorhersagegenauigkeit für diese Kategorien beeinträchtigen. Eine mögliche Lösung, die in den Code-Kommentaren als zukünftige Verbesserung erwähnt wird, wäre die Implementierung eines "Load Balancers", der während des Crawlings aktiv unterrepräsentierte Kategorien bevorzugt, um eine ausgewogenere Datenverteilung zu erreichen.

## Deployment und Skalierbarkeit

### Containerisierung mit Docker

Das gesamte System ist vollständig containerisiert, wobei jeder Microservice sein eigenes Dockerfile besitzt. Dies ermöglicht eine konsistente Deployment-Umgebung über verschiedene Plattformen hinweg – von der lokalen Entwicklermaschine bis zur Cloud-Infrastruktur.

Docker Compose orchestriert alle Services für Entwicklungs- und Testzwecke. Eine einzige Konfigurationsdatei definiert alle Services, ihre Abhängigkeiten, Port-Mappings und gemeinsam genutzten Volumes. Mit einem simplen `docker-compose up` Befehl lässt sich das gesamte System starten.

Zwei persistente Volumes sind definiert: **mongodbdata** für die Datenbankpersistenz und **plotterplots** für die gemeinsame Nutzung generierter Visualisierungen zwischen Plotter und Web Service.

### Kubernetes für Produktionsumgebungen

Für produktionsreife Deployments bietet das Projekt Kubernetes-Manifeste. Diese YAML-Konfigurationen definieren Deployments für jeden Service, ClusterIP Services für die interne Kommunikation und PersistentVolumeClaims für die Datenspeicherung.

Kubernetes ermöglicht horizontale Skalierung der zustandslosen Services. Der Predict Service, der CPU-intensive Berechnungen durchführt, kann auf mehrere Pods repliziert werden, um die Last zu verteilen. Ein Load Balancer verteilt eingehende Anfragen automatisch auf die verfügbaren Instanzen.

Die Kubernetes-Konfiguration unterstützt auch die Integration mit Google Cloud Storage über gcsfuse, wodurch generierte Plots in der Cloud gespeichert werden können – eine wichtige Funktion für verteilte Deployments, in denen nicht alle Pods auf dasselbe lokale Dateisystem zugreifen können.

## Herausforderungen und bekannte Limitationen

### Veraltete Abhängigkeiten

Eine der größten Herausforderungen des Projekts sind die veralteten Technologie-Versionen. Das System basiert auf Python 3.6, das bereits 2021 das End-of-Life erreicht hat und keine Sicherheitsupdates mehr erhält. TensorFlow 1.5.0 stammt aus dem Jahr 2018 und weist über 100 bekannte Sicherheitslücken (CVEs) auf. Flask 0.12.2 ist ebenfalls mehrere Jahre alt.

Diese Abhängigkeiten zu modernisieren ist nicht trivial, da insbesondere der Sprung von TensorFlow 1.x zu 2.x Breaking Changes mit sich bringt. Das gesamte Model-Training und die Inferenz-Pipeline müssten angepasst werden. Dennoch ist diese Modernisierung dringend erforderlich, insbesondere für Produktionsumgebungen, in denen Sicherheit höchste Priorität haben muss.

### Sicherheitsprobleme

Die Code-Analyse hat mehrere kritische Sicherheitslücken identifiziert. Am gravierendsten ist die Verwendung der `eval()`-Funktion zur Verarbeitung von Daten. Diese Funktion führt beliebigen Python-Code aus und stellt eine massive Code-Injection-Schwachstelle dar. Ein Angreifer könnte durch manipulierte Daten die vollständige Kontrolle über den Server erlangen.

Weitere Probleme umfassen Flask im Debug-Modus in Produktionsumgebungen (ermöglicht Remote-Code-Execution über den interaktiven Debugger), schwache Secret-Key-Generierung (nur 10 Millionen mögliche Werte, leicht durch Brute-Force angreifbar) und fehlende Eingabevalidierung.

### Architektonische Einschränkungen

Die Abhängigkeit von hartcodierten AWS Lambda-Endpoints macht das System unflexibel. Ein Deployment in einer anderen AWS-Region oder die Verwendung alternativer Scraping-Mechanismen erfordert Code-Änderungen. Eine bessere Lösung wäre die Verwendung von Umgebungsvariablen für alle externen Endpunkte.

Der Cache-Mechanismus weist einen Logikfehler auf, der in den Code-Kommentaren selbst dokumentiert ist: Der Timestamp wird bei der Prüfung aktualisiert, nicht bei erfolgreichem Abschluss. Dies führt dazu, dass häufig angefragte Websites effektiv "ausgesperrt" werden, da ihr Cache-Eintrag bei jeder Prüfung erneuert wird.

## Zukunftsperspektiven und Verbesserungspotenzial

### Technologische Modernisierung

Der offensichtlichste Verbesserungsbereich ist die Aktualisierung aller Abhängigkeiten. Python 3.11 bietet nicht nur Sicherheitsupdates, sondern auch erhebliche Performance-Verbesserungen. TensorFlow 2.x bringt ein deutlich verbessertes API-Design, bessere Performance und erweiterte Funktionalität. Flask 2.x bietet async/await-Unterstützung, was die Concurrent-Performance verbessern könnte.

### Modellverbesserungen

Die aktuelle CNN-Architektur könnte durch moderne Transformer-Modelle wie BERT oder RoBERTa ersetzt werden. Diese Modelle haben in vielen NLP-Aufgaben State-of-the-Art-Ergebnisse erzielt und könnten die Klassifikationsgenauigkeit erheblich verbessern. Allerdings würden sie auch deutlich mehr Rechenressourcen erfordern.

Eine weitere Verbesserung wäre die Implementierung von Explainability-Techniken wie LIME oder SHAP. Diese würden es ermöglichen, nicht nur Vorhersagen zu liefern, sondern auch zu erklären, welche Textpassagen oder Formulierungen zu einer bestimmten Klassifikation geführt haben. Dies würde das Vertrauen der Nutzer in das System stärken und wertvolle Einblicke in Bias-Muster liefern.

### Erweiterung der Funktionalität

Das System könnte um mehrere Funktionen erweitert werden: Unterstützung für mehrere Sprachen durch Verwendung multilingualer Modelle, Analyse einzelner Artikel statt ganzer Websites, historische Trend-Analyse zur Verfolgung von Veränderungen in der Berichterstattung einer Quelle über Zeit, und eine Browser-Extension für die nahtlose Integration in den täglichen Nachrichtenkonsum.

## Gesellschaftliche Relevanz und ethische Überlegungen

In einer Zeit, in der Desinformation und polarisierte Berichterstattung ernsthafte Bedrohungen für demokratische Prozesse darstellen, sind Werkzeuge zur Medienkompetenz von unschätzbarem Wert. "Are You Fake News" bietet einen datengetriebenen Ansatz, der Nutzern hilft, die Quellen ihrer Informationen kritisch zu bewerten.

Gleichzeitig ist es wichtig zu betonen, dass kein algorithmisches System perfekt ist. Die Klassifikationen sollten als Hinweise verstanden werden, nicht als absolute Wahrheiten. Nutzer sollten ermutigt werden, mehrere Quellen zu konsultieren und ihre eigene kritische Denkfähigkeit einzusetzen.

Die Transparenz als Open-Source-Projekt ist hierbei ein großer Vorteil: Die Methodik, die Trainingsdaten und der Code sind öffentlich einsehbar und können von der Community überprüft und verbessert werden. Dies steht im Kontrast zu proprietären "Black Box"-Systemen, bei denen die Funktionsweise intransparent bleibt.

## Fazit

"Are You Fake News" demonstriert eindrucksvoll, wie moderne Machine-Learning-Technologien zur Bekämpfung von Desinformation eingesetzt werden können. Die Kombination aus sorgfältig kuratierten Trainingsdaten, einem robusten neuronalen Netzwerk und einer skalierbaren Microservice-Architektur resultiert in einem praktikablen Werkzeug für die Medienkompetenz.

Trotz der identifizierten technischen Schulden und Sicherheitsprobleme – die typisch für Open-Source-Projekte in aktiver Entwicklung sind – bietet das System eine solide Grundlage. Mit den empfohlenen Modernisierungen und Sicherheitshärtungen könnte es zu einem wertvollen Dienst für ein breites Publikum werden.

Die fundamentale Architektur ist durchdacht und folgt bewährten Patterns. Die Verwendung von Microservices, Containerisierung und Cloud-Integration zeigt ein modernes Verständnis von Software-Engineering. Mit entsprechender Wartung und Weiterentwicklung hat dieses Projekt das Potenzial, einen bedeutenden Beitrag zur Bekämpfung von Fehlinformationen in der digitalen Ära zu leisten.

In einer Welt, in der die Fähigkeit, vertrauenswürdige Informationen zu identifizieren, zunehmend kritisch wird, stellt "Are You Fake News" ein wichtiges Werkzeug dar – eines, das durch technologische Innovation und offene Zusammenarbeit stetig verbessert werden kann.
