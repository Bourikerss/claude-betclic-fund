---
sport: Football
ligue: Premier League
match: Leeds United vs Everton
date: 2027-01-01T21:00
marche: Buts d'une équipe
selection: 'Everton : plus de 0.5 but'
profil: SAFE
score_confiance: 45
cote_betclic: 1.42
fair_odd_pinnacle: 1.573
probabilite_reelle: 63.58
ev_percent: -5.75
mise_recommandee: 0.53
statut: EN_ATTENTE
profit: 0
type: pari
id: 13207f9928ae7f8b9c7649a7cd22d9db_team_totals_everton-over_+0.5
type_marche: team_totals
cote_source: estimee
cote_estimee: 1.48
mise_percent: 10.0
mise_theorique: 0.53
score_marche: 14.0
score_cote: 9.9
score_stats: 20.9
convergence_stats: 0.696
cote_pinnacle: 1.57
marge_pinnacle_percent: 2.47
marge_betclic_percent: 6.11
bankroll_reference: 5.25
cote_betclic_actuelle: 1.4823698355336006
ev_actuel_percent: -5.75
detecte_le: 2027-01-01T11:30
derniere_maj: 2027-01-01T11:30
sport_key: soccer_epl
event_id: 13207f9928ae7f8b9c7649a7cd22d9db
liens: ['[[Football]]', '[[Premier League]]']
tags: [pari, football, profil/safe]
---

# 🛡️ SAFE — Leeds United vs Everton : Everton : plus de 0.5 but

> [!info] Analyse générée le 01/01/2027 à 11:30
> **Profil** : Safe (Base solide) · **Score d'Opportunité** : **45/100**
> **Sport** : [[Football]] · **Ligue** : [[Premier League]] · **Méthode** : [[Stratégie Analyste Contextuel]] · [[Profils de risque]]
> **Coup d'envoi** : 01/01/2027 21:00

## 🎯 Le pari

| Indicateur | Valeur |
|---|---|
| Marché | Buts d'une équipe |
| Sélection | **Everton : plus de 0.5 but** |
| Cote minimale à exiger sur Betclic | **1.42** |
| Cote Betclic estimée | ≈ 1.48 (non publiée via l'API) |
| Source de la probabilité | modèle de Poisson calé sur Pinnacle |
| Cote juste Pinnacle (sans marge) | 1.573 |
| Probabilité réelle | 63.58 % |
| Expected Value (estimée) | -5.75 % |
| Marge Betclic (1N2 du match) | 6.11 % |

**[[Score d'Opportunité]] : 45/100** = marché 14/35 + cote 9.9/35 + stats 20.9/30 (convergence 70 %)

## 📊 Contexte sportif

| | Leeds United | Everton |
|---|---|---|
| Classement | 5/20 · Premier League | 14/20 · Premier League |
| Bilan saison | 8V-6N-4D | 4V-7N-7D |
| Forme (5 derniers, dernier à droite) | `VNVDV` | `NDDDN` |
| Série en cours | 1 victoire | 1 nul |
| Domicile (dom.) / Extérieur (ext.) | dom. 5V-3N-0D | ext. 1V-3N-5D |
| Buts marqués / match | 1.50 | 1.00 |
| Buts encaissés / match | 0.78 | 1.39 |
| Différence / match | 0.72 | -0.39 |
| Absents / incertains | — | — |

**Derniers matchs — Leeds United**
- 29/12 · Hull City (ext.) 5-0 **V**
- 26/12 · Aston Villa (ext.) 0-2 **D**
- 19/12 · Fulham (dom.) 3-0 **V**
- 12/12 · Liverpool (ext.) 0-0 **N**
- 05/12 · Ipswich Town (dom.) 2-1 **V**

**Derniers matchs — Everton**
- 29/12 · Manchester City (dom.) 0-0 **N**
- 26/12 · Sunderland (dom.) 0-2 **D**
- 20/12 · Nottingham Forest (ext.) 1-2 **D**
- 13/12 · Brighton & Hove Albion (ext.) 1-2 **D**
- 06/12 · Fulham (dom.) 2-2 **N**

*Source : ESPN (classement et calendrier, cache 24 h).*

## 🧠 Argumentaire du pronostic

- Probabilité réelle **63.6 %** (cote juste 1.57), calculée sur les cotes Pinnacle (modèle de Poisson pour les marchés de buts).
- Cote Betclic non publiée via l'API : **exiger au moins 1.42** sur Betclic (estimation ≈ 1.48 avec sa marge 1N2 de 6.1 % sur ce match).
- Buts attendus pour Everton : 0.8 (ligne 0.5)
- Everton : 1.0 buts marqués / 1.4 encaissés par match

## ⚠️ Point de vigilance

> [!warning] Forme en berne : Everton NDDDN sur ses 5 derniers matchs
> - Marge bookmaker : cote 5.8 % sous la cote juste, espérance négative selon Pinnacle (≈ 6 cts perdus par euro misé en moyenne)

## 💰 Gestion de mise

- Mise engagée : **0.53 €** — profil **Safe (Base solide)** : 10 % du solde (0.53 € théoriques, plancher 0.50 €).
- Gain potentiel : **0.75 €** (cote engagée 1.42).
- Paper trading : mise débitée du [[Bankroll|Fonds Claude]] (grand livre `betclic-bot/data/ledger.json`).

## Historique des cotes
- 01/01 11:30 — Betclic ≈ 1.48 (estimée, minimum 1.42) · fair 1.573 · EV -5.75 %

## Suivi

- Réglé automatiquement par `auto_settle` (score final ESPN) au run quotidien suivant le match :
  `statut`, `profit` et `score_final` sont mis à jour ici et au grand livre.

## Notes personnelles

