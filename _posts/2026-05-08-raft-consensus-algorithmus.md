---
layout: default
title: "Konsens in verteilten Systemen mit dem Raft-Algorithmus"
description: "Technische Analyse von Raft: Von Leader Election und Log Replication bis hin zu Terms und Safety-Garantien in verteilten Systemen."
category: software-engineering
lang: de
permalink: /software-engineering/raft-consensus-algorithmus/
en_url: /en/software-engineering/raft-consensus-algorithm/
---

<style>
  .callout {
    border-left: 4px solid #b388ff;
    background: #15181e;
    border-radius: 0 8px 8px 0;
    padding: 1rem 1.2rem;
    margin: 1.5rem 0;
  }
  .callout strong { display: block; margin-bottom: 0.3rem; color: #b388ff; }
  
  .spec-box {
    background: #1e2229;
    border: 1px solid #30363d;
    border-radius: 8px;
    padding: 1rem;
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.9rem;
    margin: 1.5rem 0;
  }
  .spec-title { color: #58a6ff; margin-bottom: 0.5rem; font-weight: bold; }
</style>

# Konsens in verteilten Systemen mit Raft

Verteilte Systeme sind dafür gedacht die Verfügbarkeit von applications, indem mehrere Knoten dieselben Daten und Dienste bereitstellen. Mit dieser Redundanz entsteht auch die Herausforderung, einen konsistenten und Systemzustand über alle Knoten hinweg sicherzustellen. Wie stellt ein `etcd`-Cluster trotzdem sicher, dass alle Knoten denselben Value für einen Key sehen, wenn einzelne Nachrichten verloren gehen oder Knoten temporär nicht erreichbar sind?

Dieses Problem läast sich mit dem **Raft-Konsens-Algorithmus** lösen. Er ist das Herzstück von Systemen wie CockroachDB, MongoDB und HashiCorp Vault.

## 1.Fehlermodelle in verteilten Systemen

Netzwerkverbindungen sind nicht immer zuverlässig. Nachrichten können verloren gehen oder verspätet eintreffen, und einzelne Knoten können zeitweise nicht erreichbar sein. Ohne einen Consensus-Mechanismus kann der Cluster dadurch in widersprüchliche Zustände geraten.

<div class="callout">
<strong>Definition: Split-Brain</strong>
Bei einer Network Partition können einzelne Teile des Clusters den Kontakt zueinander verlieren. Arbeiten mehrere Seiten trotzdem weiter und verarbeiten Änderungen, kommt es zu einem Split Brain. Dadurch können widersprüchliche Datenstände entstehen.
</div>

<img
  src="{{ site.baseurl }}/assets/images/software-engineering/raft-consensus-algorithmus/split-brain-partition.png"
  alt="Split-Brain Szenario"
  style="
    display: block;
    width: 100%;
    max-width: 100%;
    height: auto;
    object-fit: contain;
    margin: 1.5rem auto;
  "
>

Um widersprüchliche Datenstände zu vermeiden, müssen Lese- und Schreibzugriffe eindeutig geordnet werden. Für Clients wirkt das System dadurch wie eine einzige Datenkopie.

## 2. Terms und Leader Election

Ein Node befindet sich in einem von drei States:

- **Follower**: Empfängt RPCs vom Leader oder von Candidates.
- **Candidate**: Fordert während einer Election Votes von den anderen Nodes an.
- **Leader**: Verarbeitet Client Requests und repliziert neue Log Entries.

Im normalen Betrieb gibt es einen Leader und die übrigen Nodes sind Follower. Der Candidate-State wird während einer Leader Election verwendet.

Raft teilt den Ablauf in fortlaufend nummerierte **Terms** ein, wobei gilt:

$$
t_1 < t_2 < t_3 < \dots
$$

Ein Term beginnt mit einer Election. Erhält ein Candidate die Majority der Votes, wird er Leader. Kommt keine Majority zustande, kann der Term ohne Leader enden.

Jeder Node speichert seinen aktuellen Term. Empfängt ein Leader oder Candidate eine Nachricht mit einem höheren Term, aktualisiert er seinen Term und wechselt in den Follower-State. Nachrichten mit einem niedrigeren Term werden abgelehnt. So lassen sich Nachrichten von früheren Leadern erkennen.

### Election Timeout

Der Leader sendet regelmäßig Heartbeats über `AppendEntries RPCs` an die Follower. Empfängt ein Follower innerhalb seines **Election Timeout** keinen gültigen RPC, startet er eine neue Leader Election.

Die Election Timeouts werden zufällig gewählt, damit nicht mehrere Nodes gleichzeitig eine Election starten. Nach Ablauf des Timeouts erhöht der Node seinen Term, wechselt in den Candidate-State und stimmt zunächst für sich selbst.

### Beispiel einer Leader Election

In einem Cluster mit drei Nodes kann eine Leader Election folgendermaßen ablaufen:

```log
[Term 4] Node A: Election Timeout
[Term 5] Node A: State changed to Candidate
[Term 5] Node A: Voted for Node A
[Term 5] Node A -> Node B: RequestVote
[Term 5] Node A -> Node C: RequestVote
[Term 5] Node B -> Node A: Vote granted
[Term 5] Node A: Majority reached
[Term 5] Node A: State changed to Leader
[Term 5] Node A -> Followers: AppendEntries heartbeat
```

Node A erhält zwei von drei Votes: den eigenen Vote und den Vote von Node B. Damit erreicht Node A die Majority und wird Leader für Term 5.

### RequestVote RPC

Für die Leader Election sendet der Candidate einen `RequestVote RPC` an die anderen Nodes. Der Request enthält den aktuellen Term, die ID des Candidates sowie Informationen über dessen letzten Log Entry:

<div class="spec-box">
<div class="spec-title">// RequestVote RPC Argumente</div>

type RequestVoteArgs struct {<br>
&nbsp;&nbsp;Term int // Term des Candidates<br>
&nbsp;&nbsp;CandidateId int // ID des Candidates<br>
&nbsp;&nbsp;LastLogIndex int // Index des letzten Log Entry<br>
&nbsp;&nbsp;LastLogTerm int // Term des letzten Log Entry<br>
}

</div>

Ein Node vergibt seinen Vote, wenn beide Bedingungen erfüllt sind:

1. Der Node hat im aktuellen Term noch nicht für einen anderen Candidate gestimmt.
2. Das Log des Candidates ist mindestens so aktuell wie das eigene.

Für die Prüfung des Logs vergleicht Raft zuerst `LastLogTerm`. Ist dieser bei beiden Nodes gleich, entscheidet `LastLogIndex`. Ein Candidate mit einem älteren Log erhält keinen Vote.

### Election Safety

In einem Term kann höchstens ein Leader gewählt werden. Jeder Node vergibt pro Term nur einen Vote und ein Candidate benötigt die Majority aller Votes. Zwei unterschiedliche Candidates können deshalb im selben Term nicht beide eine Majority erreichen.

```mermaid
%%{init: {
  "theme": "dark",
  "themeVariables": {
    "background": "#15181e",
    "primaryColor": "#1e3a5f",
    "primaryTextColor": "#ffffff",
    "primaryBorderColor": "#58a6ff",
    "lineColor": "#8babc7",
    "secondaryColor": "#39205c",
    "tertiaryColor": "#174d32",
    "fontFamily": "JetBrains Mono, monospace"
  }
}}%%
stateDiagram-v2
    direction TB

    [*] --> Follower

    Follower --> Candidate: Election Timeout

    Candidate --> Candidate: Election Timeout
    Candidate --> Leader: Majority of Votes
    Candidate --> Follower: Valid Leader RPC
    Candidate --> Follower: Higher Term detected

    Leader --> Follower: Higher Term detected
```

![Raft Zustandsmaschine]({{ site.baseurl }}/assets/images/software-engineering/raft-consensus-algorithmus/node-state-machine.png)

## 4. Log Replication & Quorum-Sicherheit

Der Leader diktiert die Wahrheit. Sobald ein Client eine Anfrage sendet, fügt der Leader diese seinem Log hinzu und schickt sie per `AppendEntries` an alle Follower.

<div class="callout">
<strong>Das Quorum-Prinzip</strong>
Ein Eintrag gilt erst dann als "Committed" (festgeschrieben), wenn er auf einer <strong>Mehrheit</strong> der Knoten (n/2 + 1) erfolgreich repliziert wurde. Bei 5 Knoten müssen also mindestens 3 Knoten den Erhalt bestätigen.
</div>

In einem Term kann höchstens ein Leader gewählt werden. Jeder Node vergibt pro Term nur einen Vote, und ein Candidate benötigt die Majority aller Votes. Zwei unterschiedliche Candidates können deshalb im selben Term nicht beide eine Majority erreichen.

Geändert wurden: die doppelten Absätze entfernt, die mathematische Folge korrekt formatiert, \\log durch einen echten Markdown-Log-Block ersetzt und RequestVote von Election Safety getrennt.

### Der Ablauf einer Replikation:

1. **Phase 1 (Uncommitted):** Der Leader sendet den Log-Eintrag. Follower speichern ihn, führen ihn aber noch nicht aus.
2. **Phase 2 (Commit):** Sobald das Quorum erreicht ist, erhöht der Leader seinen `commitIndex`. In der nächsten Nachricht erfahren die Follower davon und "committen" den Eintrag ebenfalls in ihre lokale State-Machine.

![Log Replication Flow]({{ site.baseurl }}/assets/images/software-engineering/raft-consensus-algorithmus/log-replication-flow.png)

## 5. Raft Safety: Die Leader Completeness Property

Warum ist Raft sicherer als einfache Mehrheitsentscheidungen? Die Antwort liegt in der **Leader Completeness Property**:
Raft garantiert, dass ein gewählter Leader alle Log-Einträge enthält, die in vorherigen Terms festgeschrieben (committed) wurden. 

Dies wird durch die Wahl-Regel sichergestellt: Ein Knoten mit einem veralteten Log kann niemals die Stimmen eines Knotens erhalten, der bereits einen committed Eintrag besitzt. Damit kann ein committed Eintrag niemals durch eine neue Wahl überschrieben werden.

## 6. Vergleich: Raft vs. Paxos vs. ZAB

| Feature | Raft | Paxos | ZAB (ZooKeeper) |
| :--- | :--- | :--- | :--- |
| **Verständlichkeit** | Hoch (Designziel) | Gering (Akademisch) | Mittel |
| **Struktur** | Starker Leader | Multi-Leader möglich | Leader-basiert |
| **Effizienz** | Hoch durch Batched Logs | Komplex zu optimieren | Sehr hoch |

## Fazit: Warum das für dich wichtig ist

Raft ist das Fundament der modernen Cloud. Ohne diesen Algorithmus gäbe es kein stabiles Kubernetes (via `etcd`) und kein skalierbares Kafka (via `KRaft`). Als Software Engineer ist das Verständnis von Konsens-Algorithmen der Schlüssel, um Systeme zu entwerfen, die nicht nur "funktioniert, wenn alles gut läuft", sondern die auch unter extremen Bedingungen (Netzwerkausfall, Hardwaredefekt) mathematisch beweisbar korrekt bleiben.

Die "Wahrheit" in einem verteilten System ist keine statische Gegebenheit – sie ist das Ergebnis einer kontinuierlichen demokratischen Abstimmung.
