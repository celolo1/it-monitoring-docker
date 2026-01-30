# IT Monitoring Lab (Docker) — Prometheus + Grafana + Node Exporter

Projet de lab personnel orienté **Support IT / Réseaux & Systèmes / Cloud** : déploiement d’une stack de supervision
avec **Docker Compose** pour monitorer une machine (CPU, RAM, disque, réseau) et visualiser via Grafana.

## Stack
- Prometheus (collecte + stockage métriques)
- Node Exporter (métriques système)
- Grafana (dashboards)

## Prérequis
- Docker + Docker Compose

## Démarrage
```bash
docker compose up -d
```

## Accès
- Prometheus : http://localhost:9090
- Grafana : http://localhost:3000 (login: admin / admin)

## Configuration Grafana (rapide)
1. Ouvrir Grafana > **Connections** > **Data sources** > Add data source > **Prometheus**
2. URL : `http://prometheus:9090` puis Save & test
3. Importer un dashboard Node Exporter (ex: ID 1860) :
   Dashboards > New > Import > entrer `1860` > sélectionner la source Prometheus

## Objectif
- Mettre en place une supervision simple et reproductible
- Structurer un projet Docker documenté (usage pro)
- Démontrer des compétences **monitoring + devops + exploitation**

## Auteur
Claver Marcel Ahoue-Otouana
