# SAÉ 5.02 – Home lab automatisé avec Ansible

Ce dépôt permet de reconstruire et d'exploiter les services de mon home lab **uniquement à partir de playbooks Ansible** :
- le déploiement depuis une machine vierge ;
- la sécurisation ;
- la sauvegarde et la restauration ;
- la supervision ;
- la vérification automatique.

Le code est d'abord testé sur une maquette VirtualBox (branche `dev`), puis appliqué au serveur réel (branche `prod`).

Chaque push est vérifié par GitHub Actions avec `yamllint` et `ansible-lint` (profil `production`).

---

## Architecture

| VM | IP | RAM / vCPU | Rôle |
|---|---|---|---|
| vm-manager | 192.168.56.10 | 1 Go / 1 | Contrôleur Ansible, clone du dépôt, ansible-vault |
| vm-services | 192.168.56.11 | 3 Go / 2 | 7 conteneurs : AdGuard, Caddy, homepage, Dockge, Prometheus, Grafana, cAdvisor |
| vm-backup | 192.168.56.12 | 1 Go / 1 | Dépôt de sauvegarde restic, accessible en SFTP uniquement |

- **Réseau** : la carte 1 est en NAT (accès Internet), la carte 2 en réseau host-only `192.168.56.0/24`.
- **Système** : Ubuntu Server 26.04 LTS minimized.
- **Liens entre les machines** :
  - vm-manager pilote les autres VM en SSH, avec une clé.
  - Les clients utilisent AdGuard (`vm-services:53`) comme DNS. AdGuard renvoie tous les noms `*.lab` vers `192.168.56.11`.
  - Caddy (443) termine le HTTPS avec sa propre autorité de certification, puis transmet aux conteneurs par le réseau Docker `proxy_net`.
  - Prometheus collecte les métriques de node-exporter (port 9100, sur les 3 VM) et de cAdvisor. Grafana les affiche.
  - Chaque nuit, vm-services chiffre ses données avec restic et les envoie à vm-backup en SFTP.

## Contenu du dépôt

```
ansible.cfg              configuration d'Ansible (inventaire, vault, cache des faits)
requirements.yml         collections Ansible nécessaires
site.yml                 déploiement complet (tags : common, docker, services, dns,
                         proxy, backup, hardening, monitoring)
backup.yml               sauvegarde immédiate
restore.yml              restauration, puis réapplication de site.yml
verify.yml               tests de bon fonctionnement (ne modifie rien)
inventories/dev/         maquette VirtualBox (hosts.yml, variables, vault.yml chiffré)
inventories/prod/        serveur réel
group_vars/              variables communes à tous les inventaires (ports UFW par groupe)
roles/                   common, docker, dns, reverse_proxy, backup, hardening, monitoring
scripts/                 création de l'image de base et déploiement de la maquette
.github/workflows/       CI (yamllint + ansible-lint)
```

---

## 1. Prérequis

**Sur le PC hôte (Windows) :**
- VirtualBox 7, et au moins **8 Go de RAM libres** (les VM en utilisent 5).
- La **virtualisation matérielle utilisée directement par VirtualBox**. Si le journal `VBox.log` d'une VM contient `fall back to NEM`, c'est que Windows occupe VT-x : les VM seront très lentes et pourront se figer. Il faut alors désactiver l'hyperviseur de Windows (`bcdedit /set hypervisorlaunchtype off`) et l'Intégrité de la mémoire, puis redémarrer.
- Un réseau host-only VirtualBox avec l'adresse `192.168.56.1`.
- Un accès à Internet, pour les paquets et les images Docker.

**Ce qu'il faut avoir :**
- l'OVA de base, produite par `scripts/setup-base.sh` ;
- le **mot de passe du vault**, conservé dans un gestionnaire de mots de passe.

## 2. Déployer la maquette de zéro

### 2.1 Créer les VM (PowerShell, sur le PC)

```powershell
# Placer SAE5-05_base.ova a cote du script, puis :
.\scripts\deploy-lab.ps1
```

Le script importe les 3 VM et leur donne une adresse MAC fixe. Au premier démarrage, chaque VM en déduit toute seule son nom et son IP.

### 2.2 Préparer vm-manager

```bash
ssh ansible@192.168.56.10
sudo apt update && sudo apt install -y ansible git

# Cle SSH d'Ansible, copiee sur les autres VM (mot de passe de l'image de base)
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
ssh-copy-id ansible@192.168.56.11
ssh-copy-id ansible@192.168.56.12

# Cloner le depot (cle de deploiement GitHub configuree dans ~/.ssh/config)
git clone git@github.com:Shemseddine-Mammad/sae502-homelab.git
cd sae502-homelab && git switch dev

# Mot de passe du vault : HORS du depot
nano ~/.vault_pass && chmod 600 ~/.vault_pass

ansible-galaxy collection install -r requirements.yml
ansible all -m ping
```

Avant le premier déploiement, mettre la **clé publique SSH de son propre PC** dans `inventories/dev/group_vars/all/vars.yml` (variable `hardening_admin_keys`). Le rôle `hardening` désactive la connexion SSH par mot de passe, et il refuse de s'exécuter si aucune clé d'administration n'est déclarée.

### 2.3 Déployer et vérifier

```bash
ansible-playbook site.yml        # environ 7 minutes sur une VM vierge
ansible-playbook verify.yml      # tous les tests doivent etre au vert
```

### 2.4 Accéder aux services depuis le PC

1. Ajouter au fichier hosts de Windows (en administrateur) :
   `192.168.56.11 accueil.lab adguard.lab dockge.lab grafana.lab prometheus.lab`
2. Récupérer le certificat racine de Caddy (copié par Ansible dans `~/caddy-root-vm-services.crt` sur vm-manager), puis l'importer :
   ```powershell
   scp ansible@192.168.56.10:caddy-root-vm-services.crt $HOME\Downloads\
   Import-Certificate -FilePath $HOME\Downloads\caddy-root-vm-services.crt -CertStoreLocation Cert:\CurrentUser\Root
   ```
3. Ouvrir `https://accueil.lab`. Dockge demande de créer le compte administrateur à la première visite.

---

## 3. Exploitation courante

Toutes les commandes se lancent depuis `~/sae502-homelab` sur vm-manager.

| Besoin | Commande |
|---|---|
| Tout (re)déployer | `ansible-playbook site.yml` |
| Ne rejouer qu'une partie | `ansible-playbook site.yml --tags proxy` (voir `--list-tags`) |
| Vérifier que tout fonctionne | `ansible-playbook verify.yml` |
| Sauvegarder maintenant | `ansible-playbook backup.yml` |
| Restaurer la dernière sauvegarde | `ansible-playbook restore.yml` |
| Restaurer une sauvegarde précise | `ansible-playbook restore.yml -e backup_snapshot=1a2b3c4d` |
| Après la restauration d'un snapshot VirtualBox | ajouter `--flush-cache` (le cache des faits est périmé) |

**Ce qui est sauvegardé** : `/opt/sae502` (configurations et données des services, autorité de certification de Caddy, compte Dockge, données Grafana) et `/opt/stacks`. Deux éléments sont exclus, car ils se reconstruisent tout seuls : le cache d'AdGuard et les métriques Prometheus. La rétention est de 7 sauvegardes quotidiennes et 4 hebdomadaires.

**Principe de la restauration** : les données viennent de la sauvegarde, la configuration vient d'Ansible. `restore.yml` arrête les services, vide le stockage de Caddy (pour ne pas mélanger deux autorités de certification), restaure, puis rejoue `site.yml`.

### Scénario de reprise après la perte de vm-services

```bash
# vm-services remise a neuf (nouvelle VM ou snapshot vierge)
ansible-playbook site.yml --flush-cache   # environ 7 min
ansible-playbook restore.yml              # environ 30 s
ansible-playbook verify.yml
```

---

## 4. Ajouter un service

1. Ajouter le conteneur dans le `compose.yaml.j2` d'un rôle, sur le réseau `proxy_net`, **sans publier de port**.
2. Ajouter une entrée à `proxy_services` dans `roles/reverse_proxy/defaults/main.yml` :
   ```yaml
   - name: monservice
     upstream: monservice:8080
     description: Ce que fait le service
   ```
   Le Caddyfile, la page d'accueil et les tests HTTPS de `verify.yml` sont générés à partir de cette liste.
3. Si le service a des données, vérifier qu'elles sont sous `/opt/sae502`, pour qu'elles soient sauvegardées.
4. `ansible-playbook site.yml --tags proxy`, puis `ansible-playbook verify.yml`.

## 5. Secrets

- Les secrets sont dans `inventories/<env>/group_vars/all/vault.yml`, **chiffré** avec ansible-vault.
- Le mot de passe du vault est dans `~/.vault_pass` sur vm-manager, jamais dans le dépôt (`.gitignore`). Pour la CI, il est dans le secret GitHub `ANSIBLE_VAULT_PASSWORD`.
- Lire ou modifier le vault : `ansible-vault view|edit inventories/dev/group_vars/all/vault.yml`.

## 6. Qualité du code

```bash
yamllint .
ansible-lint        # profil production
```

Les exceptions sont limitées et justifiées dans le code (`# noqa`) :
- `no-handler` sur le remplacement de la configuration d'AdGuard : l'ordre doit être arrêt, remplacement, démarrage, alors qu'un handler ne s'exécuterait qu'en fin de play ;
- `command-instead-of-module` sur curl dans `verify.yml` : il faut `--resolve`, que le module `uri` ne propose pas.

## 7. Dépannage

| Symptôme | Cause et solution |
|---|---|
| VM figée, messages `soft lockup` ou `rcu_preempt ... stall` | VirtualBox en mode NEM (Hyper-V), ou PC hôte à court de RAM : voir les prérequis |
| `Could not get lock /var/lib/dpkg/lock-frontend` | Mises à jour automatiques au démarrage. Les tâches apt attendent jusqu'à 10 min (`lock_timeout`) |
| Le playbook reste bloqué juste après l'activation d'UFW | `rm -f ~/.ansible/cp/*`, puis relancer |
| AdGuard ne résout pas les noms Internet | Réseau qui bloque le DNS direct : en dev, AdGuard interroge le relais VirtualBox `10.0.2.3` |
| `502` sur un service | Le conteneur est arrêté ou démarre encore : `ansible-playbook site.yml --tags proxy` ou `--tags monitoring` |
| Grafana ne démarre jamais | Limite mémoire trop basse : 768 Mo minimum |
