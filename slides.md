---
theme: default
title: Kata Schéma d'architecture
info: |
  Draft du kata "Schéma d'archi" : lire, challenger et produire un schéma d'architecture.
class: text-center
transition: slide-left
mdc: true
---

# Draft Kata<br>Schéma archi

<!--
Slide de titre.
-->

---
layout: image
image: /trone.jpg
backgroundSize: cover
---

---

# Déroulé

| # | Séquence | Durée |
|---|----------|------:|
| 1 | Tour de table : avez-vous déjà fait des schémas ? | 10 min |
| 2 | Objectif | 10 min |
| 3 | Base / fondamentaux des schémas | 30 min |
| 4 | Exercice 1 : schéma à challenger | 40 min |
| 5 | Exercice 2 : schéma à créer | 60 min |
| 6 | *(Option)* Exercice 3 : schéma à créer 2 | 60 min |
| 7 | Règles d'or | 30 min |
| 8 | Conclusion | 10 min |

---

# Tour de table

- Présentation de chaque personne : nom, prénom, poste, ancienneté
- Avez-vous déjà fait des schémas ? Si oui, lesquels ?

---
layout: image-right
image: /gregor-hohpe.png
backgroundSize: cover
---

# Gregor Hohpe

<blockquote class="text-2xl! leading-relaxed mt-8">

*Being an architect is simple: you just have to be better than Jean-Remy. Luckily, he's already done the hard part: he set the bar very low.*

</blockquote>

---

# Objectif

- Savoir lire un schéma (fonctionnel, applicatif, technique)
- Savoir produire un schéma
- En gros : être plus fort que JRR

---

# Base / fondamentaux

- Présenter différents modèles (C4, ArchiMate, …)
- Donner le vocabulaire global : acteur, systèmes, flux, représentation…
- Mettre en place quelques conventions : sens de lecture, flèches, légende…

---

# Schéma à challenger

Groupes de 2, 3 ou 4 personnes.

Répondre à trois questions :

1. Qu'est-ce que le schéma montre, quelle vue ?
2. À qui est-il destiné ?
3. Qu'est-ce qui manque ? Qu'est-ce qui est en trop ? Qu'est-ce qui n'est pas logique ?

---
layout: center
---

<img src="/schema-a-challenger.png" class="max-h-[30rem] mx-auto" alt="Schéma d'architecture à challenger : flux entre utilisateurs, CDN, API Gateway, services, Kafka, bases de données et SI legacy" />

<!--
Schéma volontairement imparfait : doublons (order-svc v2 / v3), points d'interrogation (gRPC ?, Elastic ?), TODO, mélange de niveaux (t3.medium), absence de légende.
-->

---

# Schéma à composer

Partir d'un cas fictif et demander de le schématiser à partir de ces indications :

- Quel est le but de l'application ?
- Qu'est-ce que je veux montrer ?
- À qui le schéma est-il destiné ?

**Exemples**
- Application de réservation de salles pour Ippon
- Application de formation pour les collaborateurs

> **Important :** faire mieux que JRR. En même temps, est-ce si dur ?

---

# Règles d'or de la schématisation

- Donner les règles principales d'un schéma : légende, date, version, niveau de détail, public visé…
- Rappeler que si JRR peut le faire, tout le monde peut le faire, même Arthur

<v-click>

<blockquote class="text-xl! mt-6">

Si un schéma est cohérent, un lecteur peut dire en une phrase ce qu'il comprend.

</blockquote>

</v-click>

---
layout: center
class: text-center
---

# Conclusion

ROTI · Feedback
