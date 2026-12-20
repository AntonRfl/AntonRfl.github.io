---
layout: default
title: "Konsens in verteilten Systemen mit dem Raft-Algorithmus"
description: "Technische Analyse von Raft: Von Leader Election und Log Replication bis hin zu Terms und Safety-Garantien in verteilten Systemen."
category: software-engineering
lang: de
permalink: /software-engineering/raft-consensus-algorithmus/
en_url: /en/software-engineering/raft-consensus-algorithm/
---

# Konsens in verteilten Systemen mit Raft

Verteilte Systeme sind dafür gedacht die Verfügbarkeit von applications, indem mehrere Knoten dieselben Daten und Dienste bereitstellen. Mit dieser Redundanz entsteht auch die Herausforderung, einen konsistenten und Systemzustand über alle Knoten hinweg sicherzustellen. Wie stellt ein `etcd`-Cluster trotzdem sicher, dass alle Knoten denselben Value für einen Key sehen, wenn einzelne Nachrichten verloren gehen oder Knoten temporär nicht erreichbar sind?

Dieses Problem läast sich mit dem **Raft-Konsens-Algorithmus** lösen. Er ist das Herzstück von Systemen wie CockroachDB, MongoDB und HashiCorp Vault.

## 1.Fehlermodelle in verteilten Systemen

Netzwerkverbindungen sind nicht immer zuverlässig. Nachrichten können verloren gehen oder verspätet eintreffen, und einzelne Knoten können zeitweise nicht erreichbar sein. Ohne einen Consensus-Mechanismus kann der Cluster dadurch in widersprüchliche Zustände geraten.

Um widersprüchliche Datenstände zu vermeiden, müssen Lese- und Schreibzugriffe eindeutig geordnet werden. Für Clients wirkt das System dadurch wie eine einzige Datenkopie.

![Split-Brain Szenario]({{ site.baseurl }}/assets/images/software-engineering/raft-consensus-algorithmus/split-brain-partition.png){: style="display: block; width: 100%; max-width: 100%; height: auto; margin: 1.5rem auto;"}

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

![Raft Zustandsmaschine]({{ site.baseurl }}/assets/images/software-engineering/raft-consensus-algorithmus/node-state-machine.png){: style="display: block; width: 100%; max-width: 100%; max-height: 520px; object-fit: contain; margin: 1.5rem auto;"}



## 4. Log Replication & Quorum-Sicherheit

Der Leader ist für die Replikation des Logs verantwortlich. Sobald ein Client eine Anfrage sendet, fügt der Leader diese seinem Log hinzu und schickt sie über `AppendEntries` an alle Follower.

<div class="callout">
<strong>Das Quorum-Prinzip: </strong> Ein Log-Eintrag muss auf der Mehrheit der Knoten gespeichert sein, damit er als committed gilt: $(n/2) + 1$. Bei 5 Knoten wären dies mindestens 3 Knoten den Erhalt bestätigen. Sind nicht mehr genügend Knoten erreichbar, kann der Leader keine neuen Einträge mehr committen. Sobald wieder genügend Knoten verfügbar sind, kann die Replikation fortgesetzt werden.
</div>

### Der Ablauf einer Replikation:

1. **Phase 1 (Uncommitted):** Der Leader sendet den Log-Eintrag. Follower speichern ihn, führen ihn aber noch nicht aus.
2. **Phase 2 (Commit):** Sobald das Quorum erreicht ist, erhöht der Leader seinen `commitIndex`. In der nächsten Nachricht erfahren die Follower davon und "committen" den Eintrag ebenfalls in ihre lokale State-Machine.

![Log Replication]({{ site.baseurl }}/assets/images/software-engineering/raft-consensus-algorithmus/log-replication-flow.png){: style="display: block; margin-left: auto; margin-right: auto; max-width: 100%; height: auto;"}

### Beispiel: Technisches Event-Log

```log
[Term 5] Leader elected: Node A
[Client] Request received: SET status = "active"
[Node A] Log Entry appended (Index 12)
[Node A] Replicating Entry 12 to followers
[Node B] Entry 12 replicated
[Node C] Entry 12 replicated
[Node A] Quorum reached (3/5)
[Node A] Entry 12 committed
[Node A] Applying Entry 12 to State Machine
```

### Vorher-Nachher: Log Replication

Der folgende Vergleich zeigt, wie ein neuer Log Entry auf die verschiedenen Nodes repliziert wird.

**Before Replication**

```text
Leader A:    [1] [2] [3]
Follower B:  [1] [2]
Follower C:  [1] [2] [3]
Follower D:  [1] [2]
Follower E:  [1] [2] [3]
```

**After Replication**

```text
Leader A:    [1] [2] [3] [4]
Follower B:  [1] [2] [3] [4]
Follower C:  [1] [2] [3] [4]
Follower D:  [1] [2] [4]
Follower E:  [1] [2] [3] [4]
```
**Was passiert, wenn ein Follower hinterherhinkt?**

Ein Follower kann durch einen Netzwerkausfall oder einen Neustart Log-Einträge verpassen. Der Leader erkennt das, wenn ein Follower die `AppendEntries`-Nachricht nicht bestätigen kann.

In diesem Fall geht der Leader im Log zurück und versucht erneut, die fehlenden Einträge zu übertragen. Das wiederholt er so lange, bis der Follower wieder auf dem aktuellen Stand ist.

```log
[Term 5] Node A: State = Leader
[Term 5] Node A -> Node D: AppendEntries (Index 4)
[Term 5] Node D -> Node A: AppendEntries rejected
[Term 5] Node A: Log inconsistency detected
[Term 5] Node A: Retrying with previous log entries
[Term 5] Node A -> Node D: AppendEntries (Index 3, 4)
[Term 5] Node D -> Node A: AppendEntries successful
[Term 5] Node D: Log synchronized
```

**Kommunikation und Konsistenz im Cluster**

Bisher ging es vor allem darum, wie der Leader neue Log Entries an die Follower verteilt. Dafür müssen die Nodes natürlich miteinander kommunizieren können. Raft verwendet dafür RPCs. Vereinfacht gesagt: Ein Node schickt eine Anfrage an einen anderen Node und wartet auf eine Antwort.

Die wichtigste Nachricht ist `AppendEntries`. Damit überträgt der Leader neue Log Entries. Gibt es gerade nichts zu übertragen, schickt er einfach einen leeren Aufruf. Damit die Follower noch wisesn, dass der Leader aktiv ist und keine neue Election notwendig ist.

```mermaid
flowchart TD
    A["Leader A"] -->|"AppendEntries / Heartbeat"| B["Follower B"]
    A -->|"AppendEntries / Heartbeat"| C["Follower C"]
    B -->|"Antwort / Bestätigung"| A
    C -->|"Antwort / Bestätigung"| A
```

**Was passiert, wenn die Nachrichten nicht mehr ankommen?**

In einem verteilten System kann die Netzwerkverbindung jederzeit unterbrochen werden. Ein Node kann ausfallen, eine Nachricht kann verloren gehen oder zwei Teile des Clusters können vorübergehend nicht mehr miteinander kommunizieren (Netzwerkpartition)

Nehmen wir wieder unser Cluster mit fünf Nodes. A ist der Leader. Durch eine Netzwerkpartition wird das Cluster in zwei Gruppen aufgeteilt:

```mermaid
flowchart TB
    subgraph G1["Gruppe 1 – 3 von 5 Nodes"]
        A["A – Leader"]
        B["B – Follower"]
        C["C – Follower"]
        A --- B
        A --- C
    end

    X["Netzwerkpartition"]

    subgraph G2["Gruppe 2 – 2 von 5 Nodes"]
        D["D – Follower"]
        E["E – Follower"]
        D --- E
    end

    G1 --- X
    X --- G2

    style G1 fill:#12351f,stroke:#22c55e,color:#fff
    style G2 fill:#38200e,stroke:#f97316,color:#fff
    style X fill:#292929,stroke:#888,color:#fff
```

`Gruppe 1` kann weiterhin miteinander kommunizieren. `A` erreicht `B` und `C` und hat damit ein Quorum von 3 aus 5 Nodes. Der Leader kann also weiterhin neue Log Entries committen.

In `Gruppe 2` sehen `D` und `E` bekommen Heartbeats mehr von `A`. Sie wissen nicht, dass `A` auf der anderen Seite noch aktiv ist. Für sie ist der Leader nicht mehr erreichbar.

**Was machen D und E jetzt?**

Wenn über einen bestimmten Zeitraum keine Heartbeats ankommen, läuft der Election Timeout ab. Einer der beiden Follower startet daraufhin eine neue Leader Election und wird zum Candidate. Dafür erhöht er seinen Term und bittet die anderen Nodes um Stimmen.

```mermaid
flowchart TD
    A["D und E erhalten keine Heartbeats"]
    B["Election Timeout läuft ab"]
    C["D oder E wird Candidate"]
    D["Candidate erhöht seinen Term"]
    E["Candidate fordert Stimmen an"]
    F{"Mehrheit erreicht?"}
    G["Kein neuer Leader"]
    H["Neue Leader Election erfolgreich"]

    A --> B --> C --> D --> E --> F
    F -->|"Nein – nur 2 von 5"| G
    F -->|"Ja – mindestens 3 von 5"| H

    style G fill:#38200e,stroke:#f97316,color:#fff
    style H fill:#12351f,stroke:#22c55e,color:#fff
```
Währenddessen arbeitet A in Gruppe 1 ganz normal weiter. Das ist der entscheidende Punkt: Ein Leader kann weiterhin existieren, aber nur dann neue Einträge committen, wenn er eine Mehrheit der Nodes erreicht.

**Was passiert, wenn das Netzwerk wieder funktioniert?**

Die Trennung ist nicht dauerhaft. Sobald die Netzwerkverbindung wiederhergestellt ist, können D und E erneut mit A kommunizieren. Sie gleichen ihre Logs mit dem Leader ab und erhalten fehlende Einträge.

Eine Besonderheit gibt es dabei: Falls D oder E während der Trennung einen höheren Term gestartet haben, bekommt A diesen bei der erneuten Kommunikation mit. Da ein Node mit einem älteren Term nicht Leader bleiben darf, tritt A zurück. Danach kann das Cluster wieder einen Leader wählen.

```mermaid
flowchart TD
    A["Netzwerkverbindung wird wiederhergestellt"]
    B["Alle Nodes können wieder kommunizieren"]
    C["A erhält Nachricht mit höherem Term"]
    D["A tritt als Leader zurück"]
    E["Leader Election im gesamten Cluster"]
    F["Neuer Leader wird gewählt"]
    G["Logs werden abgeglichen"]
    H["Fehlende Log Entries werden repliziert"]
    I["Cluster arbeitet wieder normal"]

    A --> B --> C --> D --> E --> F --> G --> H --> I

    style I fill:#12351f,stroke:#22c55e,color:#fff
```
**Consistency und State Machine Replication**

Das Ganze hängt eng mit einem weiteren wichtigen Thema verteilter Systeme zusammen: Consistency und Replication. Wenn Daten auf mehreren Nodes gespeichert werden, muss sichergestellt werden, dass nicht jeder Node irgendwann einen völlig anderen Stand hat.

Raft löst das über das gemeinsame Log. Alle Nodes orientieren sich an derselben Reihenfolge der Log Entries. Sobald ein Eintrag committed ist, wird er auf den Nodes in dieser Reihenfolge ausgeführt.

Dieses Prinzip nennt sich State Machine Replication. Jeder Node besitzt dabei seine eigene State Machine. Alle bekommen dieselben committed Befehle und führen sie in derselben Reihenfolge aus. Dadurch kommen sie zum gleichen Ergebnis.

```mermaid
flowchart TD
    L["Gemeinsames committed Log"]
    L --> E1["1. SET A = 10"]
    L --> E2["2. SET B = 20"]
    L --> E3["3. SET A = 15"]

    E1 --> N1["Node A"]
    E2 --> N1
    E3 --> N1

    E1 --> N2["Node B"]
    E2 --> N2
    E3 --> N2

    E1 --> N3["Node C"]
    E2 --> N3
    E3 --> N3

    N1 --> S1["State Machine"]
    N2 --> S2["State Machine"]
    N3 --> S3["State Machine"]

    S1 --> R["A = 15, B = 20"]
    S2 --> R
    S3 --> R

    style R fill:#12351f,stroke:#22c55e,color:#fff
```
Voraussetzung dafür ist, dass die State Machine deterministisch arbeitet. Das bedeutet: Derselbe Befehl muss bei jedem Node zum selben Ergebnis führen. Wenn alle Nodes dieselben committed Einträge in derselben Reihenfolge ausführen, erreichen sie auch denselben Zustand.

Raft kümmert sich also darum, dass sich die Nodes auf eine gemeinsame Reihenfolge der Änderungen einigen. Die State Machine setzt diese Änderungen anschließend auf jedem Node um.


## 5. Raft Safety: Die Leader Completeness Property

Bisher haben wir gesehen, wie Log Entries repliziert und committed werden. Aber was passiert, wenn der aktuelle Leader ausfällt und ein neuer Leader gewählt werden muss? Könnte dabei ein bereits committed Log Entry verloren gehen?

Genau das verhindert die **Leader Completeness Property**.

Sie besagt, dass jeder neu gewählte Leader alle Log Entries enthalten muss, die bereits in vorherigen Terms committed wurden. Ein neuer Leader darf also keinen veralteten Log-Stand haben, durch den bereits bestätigte Einträge verloren gehen.

### Wie verhindert Raft das?

Dafür gibt es eine besondere Regel bei der Leader Election. Wenn ein Candidate über `RequestVote` Stimmen von anderen Nodes anfordert, prüfen diese zunächst, wie aktuell sein Log ist.

Dafür vergleicht Raft zwei Werte:

- `lastLogTerm`: Der Term des letzten Log Entry.
- `lastLogIndex`: Der Index des letzten Log Entry.

Zuerst wird der Term verglichen. Ist dieser gleich, entscheidet der Index. Ein Candidate mit einem älteren Log bekommt keine Stimme von einem Node, dessen Log aktueller ist.

### Beispiel: Ein veralteter Node möchte Leader werden

Nehmen wir wieder ein Cluster mit fünf Nodes. Leader A hat einen neuen Log Entry an B und C repliziert. Damit ist der Eintrag auf drei von fünf Nodes vorhanden und committed.

```mermaid
flowchart TB
    subgraph C["Cluster – Term 5"]
        A["Node A – Leader"]
        B["Node B – Follower"]
        D["Node C – Follower"]
        E["Node D – Follower"]
        F["Node E – Follower"]
    end

    A -->|"Log Entry 12"| B
    A -->|"Log Entry 12"| D

    A -.->|"Keine Bestätigung"| E
    A -.->|"Keine Bestätigung"| F

    style A fill:#12351f,stroke:#22c55e,color:#fff
    style B fill:#12351f,stroke:#22c55e,color:#fff
    style D fill:#12351f,stroke:#22c55e,color:#fff
```

Jetzt fällt A aus. Node D versucht daraufhin, neuer Leader zu werden. Allerdings fehlt ihm Log Entry 12.

```mermaid
flowchart TB
    D["Node D startet Leader Election"]
    R["RequestVote an andere Nodes"]
    B["Node B – besitzt Log Entry 12"]
    C["Node C – besitzt Log Entry 12"]
    X["D besitzt Log Entry 12 nicht"]
    V["B und C verweigern ihre Stimme"]
    F["D erreicht kein Quorum"]

    D --> R
    R --> B
    R --> C
    D --> X
    B --> V
    C --> V
    X --> V
    V --> F

    style F fill:#38200e,stroke:#f97316,color:#fff
```

`D` kann damit keine Mehrheit erreichen und wird nicht zum Leader. Ein anderer Candidate mit einem ausreichend aktuellen Log kann dagegen gewählt werden.

**Warum ist das so wichtig?**

Ohne diese Regel könnte ein neuer Leader einen Log-Stand besitzen, in dem bereits committed Änderungen fehlen. Dadurch könnten bestätigte Einträge bei einer späteren Replikation überschrieben werden.

Die Leader Completeness Property stellt sicher, dass ein neu gewählter Leader bereits committed Einträge mitbringt. Damit bleiben diese Änderungen auch nach einem Leader-Wechsel erhalten.

Noch eine wichtige Besonderheit: Ein Log Entry aus einem vorherigen Term wird nicht allein dadurch committed, dass er auf einer Mehrheit der Nodes liegt. Der aktuelle Leader muss zunächst einen Eintrag aus seinem eigenen Term committen. Dadurch gelten auch die vorherigen Einträge als committed.
