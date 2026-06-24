# 🤖 Crypto-Bot — Plateforme de trading crypto (étude de cas)

> Plateforme de trading crypto **conteneurisée**, déployée sur un **cluster Kubernetes
> auto-hébergé (Talos)** piloté en **GitOps (ArgoCD)**, avec un **fallback cloud** —
> pour **~7 €/mois** au lieu de ~283 €/mois en full cloud.

<p>
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white">
  <img alt="Talos"      src="https://img.shields.io/badge/Talos%20Linux-FF7300?logo=talos&logoColor=white">
  <img alt="ArgoCD"     src="https://img.shields.io/badge/GitOps-ArgoCD-EF7B4D?logo=argo&logoColor=white">
  <img alt="GitLab CI"  src="https://img.shields.io/badge/CI%2FCD-GitLab-FC6D26?logo=gitlab&logoColor=white">
  <img alt="FastAPI"    src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
  <img alt="Streamlit"  src="https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="License"    src="https://img.shields.io/badge/licence-MIT-blue">
</p>

> ℹ️ **Étude de cas (portfolio).** Ce dépôt présente l'architecture et **ma contribution**
> à un projet **réalisé en équipe** (formation DataScientest — Data Engineer). Le code
> source vit dans des dépôts privés ; ce repo n'en est **pas un miroir** et ne contient
> **aucun secret** (IP, identifiants, tokens retirés ou jamais inclus).

---

## 🎯 Le projet

**Crypto-Bot** est une plateforme de trading crypto :

- **Backend** FastAPI (Python) — API, gestion des utilisateurs, données de marché (OHLCV).
- **Frontend** Streamlit — interface de visualisation et de pilotage.
- **Données** : PostgreSQL (relationnel) + MinIO (stockage objet S3-compatible).
- **Déploiement** : Kubernetes en GitOps, avec un mode de secours docker-compose sur une VM cloud.

L'enjeu technique n'était pas seulement « faire tourner l'app », mais bâtir une
**infrastructure reproductible, sécurisée et économique**, façon production.

---

## 🏗️ Architecture

Trois architectures ont été évaluées (tout-local, control-plane cloud, hybride) avant de
retenir une **architecture hybride on-premise + cloud** :

- **Serveur auto-hébergé** (Proxmox) → cluster **Talos Kubernetes** 3 nœuds (staging + prod).
- **VM cloud (AWS)** → reverse proxy, backups off-site et **fallback** docker-compose.
- Accès équipe via **Cloudflare Tunnel** (sortant uniquement, **zéro port entrant**),
  accès admin via **Tailscale**.

```mermaid
flowchart LR
    dev([👩‍💻 Dev]) -->|push / tag| app[GitLab · repo app]
    app --> ci{{GitLab CI<br/>test · build · scan}}
    ci -->|push image| reg[(Registry privé)]
    ci -->|commit manifests| infra[GitLab · repo infra]

    subgraph onprem[🏠 Serveur auto-hébergé · Proxmox]
        argo[ArgoCD<br/>pull GitOps]
        subgraph k8s[Cluster Talos K8s · 3 nœuds]
            stg[ns staging]
            prd[ns production]
        end
        argo -->|auto-sync| stg
        argo -->|sync manuel| prd
    end

    infra -. surveille .-> argo
    reg -. pull images .-> k8s

    team([👥 Équipe]) -->|Cloudflare Tunnel| prd
    admin([🛠️ Admin]) -->|Tailscale VPN| argo

    subgraph cloud[☁️ VM cloud AWS]
        nginx[Nginx reverse proxy] -. si cluster down .-> fb[Fallback<br/>docker-compose]
    end
    prd -->|tunnel sortant| nginx

    classDef gitops fill:#fff3e0,stroke:#ef6c00,color:#000;
    classDef store fill:#e3f2fd,stroke:#1565c0,color:#000;
    class argo gitops
    class reg store
```

### Application

```mermaid
flowchart TB
    user([Utilisateur]) --> ing[NGINX Ingress]
    ing --> front[Frontend<br/>Streamlit]
    front --> back[Backend<br/>FastAPI]
    back --> pg[(PostgreSQL)]
    back --> minio[(MinIO · S3)]
    back -.->|clés API chiffrées| sec[[Sealed Secrets]]

    classDef db fill:#e3f2fd,stroke:#1565c0,color:#000;
    classDef sec fill:#ede7f6,stroke:#5e35b1,color:#000;
    class pg,minio db
    class sec sec
```

### 💰 Pourquoi l'hybride ? Le coût.

| Cloud managé équivalent | Architecture hybride (retenue) |
|---|---|
| EKS + 3× EC2 + RDS + DocumentDB + ALB + EBS | Serveur (amorti) + VM cloud minimale + tunnels free-tier |
| **~283 €/mois** | **~7 €/mois** |

➡️ **~280 €/mois de coûts cloud managés évités**, pour une infra **reconstructible depuis Git** (~30 min).

> **Hypothèses :** comparaison des coûts **récurrents** (opex), à **matériel existant** (serveur
> amorti) — hors **capex** matériel et temps d'exploitation. Le point clé n'est pas le montant
> exact, mais la démarche **build-vs-buy** et le dimensionnement sous contrainte.

---

## 🔄 GitOps « pull » (et pas « push »)

Choix structurant du projet : un **vrai GitOps pull-based** avec **ArgoCD**, où **Git est la
seule source de vérité** — par opposition au « faux GitOps » où la CI déploie directement
(`argocd app sync`) et casse tout si le pipeline tombe.

```mermaid
flowchart TD
    trig1([push branche staging]):::trig --> CI
    trig2([tag vX.X]):::trig --> CI

    subgraph CI[GitLab CI]
        direction LR
        lint[Lint · Ruff] --> test[Tests] --> build[Build image] --> scan[Scan Trivy] --> push[Push registry] --> mani[update:manifests<br/>commit repo infra]
    end

    mani --> argo{ArgoCD détecte<br/>le commit}
    argo -->|staging| auto[✅ Auto-sync<br/>rolling update]
    argo -->|production| manual[⏸️ OutOfSync →<br/>sync MANUEL après revue]

    classDef trig fill:#e8f5e9,stroke:#2e7d32,color:#000;
    classDef ci fill:#fce4ec,stroke:#c2185b,color:#000;
    class auto,manual ci
```

```
push staging → CI (test → build image → maj manifests + commit) 
             → ArgoCD détecte le commit → auto-sync → rolling update

tag vX.X     → CI (… commit manifests prod)
             → ArgoCD affiche OutOfSync → sync MANUEL (revue avant prod)
```

| Application ArgoCD | Sync | Stratégie |
|---|---|---|
| `staging` | **Auto** + prune + selfHeal | chaque commit CI ⇒ rollout |
| `production` | **Manuel** | revue avant sync, tag versionné |
| `monitoring` | **Auto** | Loki + Promtail + Grafana |

---

## 🔐 Sécurité

- **Talos Linux** : OS Kubernetes immuable, **sans SSH**, piloté par API.
- **Zéro port entrant** : tunnels sortants uniquement (Cloudflare / WireGuard).
- **Sealed Secrets** : secrets **chiffrés dans Git**, déchiffrés seulement dans le cluster.
- **RBAC** par namespace, conteneurs **non-root**, bases en **ClusterIP** (jamais exposées).
- **Supply-chain** : images applicatives depuis un registry privé ; scans **Trivy** en CI.

---

## 🧰 Stack technique

| Domaine | Technologies |
|---|---|
| Application | FastAPI · Streamlit · Python |
| Données | PostgreSQL · MinIO (S3) |
| Conteneurs | Docker · docker-compose |
| Orchestration | **Kubernetes** sur **Talos Linux** · Proxmox |
| GitOps / Déploiement | **ArgoCD** · **Kustomize** (base + overlays) |
| CI/CD | **GitLab CI** · Ruff · Trivy · Hadolint · pre-commit |
| Réseau / LB | MetalLB · NGINX Ingress · Cloudflare Tunnel · Tailscale |
| Secrets | **Sealed Secrets** |
| Observabilité | **Loki + Promtail + Grafana** |
| Résilience | Fallback docker-compose (VM cloud) · backups `pg_dump` (CronJob) |

### Organisation des dépôts

Le projet est découpé en **3 dépôts indépendants** (groupe GitLab `dst_crypto`) :

```mermaid
flowchart LR
    subgraph dst[GitLab · groupe dst_crypto]
        app[crypto-bot-app<br/>monorepo · backend FastAPI + frontend Streamlit]
        models[crypto-bot-models<br/>MVP ML · models-training<br/>signaux BUY/SELL/HOLD]
        infra[crypto-bot-infra<br/>manifests K8s · Kustomize · ArgoCD]
    end

    models -.->|contrat de données<br/>OHLCV + signal · cible| app
    app -->|CI : build images +<br/>commit maj manifests| infra
    infra -->|source de vérité| argo([ArgoCD → cluster K8s])

    classDef repo fill:#eef2ff,stroke:#4f46e5,color:#000;
    class app,models,infra repo
```

> Le lien `crypto-bot-models ⇢ crypto-bot-app` est un **contrat de données** (format OHLCV +
> convention de signal `BUY=1 / SELL=-1 / HOLD=0`) : le projet ML reste **indépendant**, l'app
> consomme l'artefact de modèle validé + le signal. *(Architecture cible — RFC en cours.)*

---

## 👤 Ma contribution

Projet mené **en équipe** (4 personnes). J'ai contribué principalement sur les volets
**CI/CD, plateforme et sécurité**, côté application comme infrastructure. Les choix
d'architecture ont été discutés et décidés **collectivement**.

**Application & CI/CD**
- **Initialisation du monorepo** backend + frontend et de sa structure.
- **RFC d'architecture** : mutualisation de la couche data (contrat OHLCV + convention de
  signal entre l'app et le projet ML), **proposée à l'équipe**.
- **Conception et maintenance du pipeline GitLab CI** : lint (Ruff), tests d'intégration,
  build d'images, rapports de tests, **déduplication des pipelines**, Hadolint, centralisation
  des versions Docker.
- **Sécurité & supply-chain** : scans **Trivy**, bascule vers GHCR/quay.io quand une image
  upstream est compromise/indisponible, `defusedxml`, migration **Pydantic V1→V2**, PyJWT.
- **Expérience développeur** : Makefile dev local, build avec cache, scripts `dev-up/down`,
  pre-commit conditionnel.
- **Refactors** : retrait complet de MongoDB (inutilisé), corrections Airflow (healthchecks,
  races au démarrage).

**Infrastructure & GitOps**
- **Sealed Secrets** (dont le chiffrement des clés d'API utilisateurs).
- **Manifests Kubernetes / Kustomize** : nettoyage, CI de validation des manifests.
- **Gestion des images & registry** (migration des chemins, versions MinIO).
- **Documentation d'onboarding** (accès cluster, ArgoCD/Grafana, Tailscale).

> 🔎 *Périmètre indicatif, retracé depuis l'historique Git.*

---

## 📌 À retenir

Ce projet illustre une démarche **DevOps / Platform Engineering** de bout en bout :
conteneurisation, **CI/CD** robuste, **GitOps** pull-based, **Kubernetes** auto-hébergé,
**sécurité** (secrets chiffrés, zéro port entrant, supply-chain) et **optimisation des coûts**.

---

## Auteur

Nathalie Iara Avril — [@Datiara](https://github.com/Datiara)
