# Ansible Linux Hardening

Projet de sécurisation automatisée d'une machine virtuelle Debian 13.

## Mon environnement

J'ai utilisé Ubuntu sous WSL2 comme contrôleur Ansible et une VM Debian sous VirtualBox comme serveur.

La communication entre les deux machines se fait par SSH.

## Playbooks

- hardening.yml : sécurisation de SSH
- firewall.yml : configuration de UFW et Fail2ban
- site.yml : déploiement complet
- verify.yml : vérification de la configuration

## Utilisation

Le serveur de test doit porter le nom ansible-lab. Il doit être accessible par clé SSH avec un utilisateur disposant des droits sudo.

Ansible et la collection community.general doivent être installés.

Adapter inventory.example.ini puis le copier sous le nom inventory.ini.

    ansible-playbook -i inventory.ini site.yml -K
    ansible-playbook -i inventory.ini verify.yml -K

## Retour sur le projet

J'ai rencontré une difficulté avec l'authentification SSH par clé. Le chargement de ma clé dans ssh-agent m'a permis de résoudre le problème.

Après le déploiement, j'ai relancé les playbooks et vérifié qu'aucune modification supplémentaire n'était nécessaire.

Les résultats sont disponibles dans docs/tests.md.
