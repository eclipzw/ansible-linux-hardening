# Ansible Linux Hardening

J'ai réalisé ce projet pour apprendre à automatiser la sécurisation d'un serveur Linux avec Ansible.

## Environnement

- Debian 13
- VirtualBox
- Ubuntu WSL2
- Ansible
- SSH

## Configuration

Le projet comprend plusieurs playbooks permettant de configurer :

- L'authentification SSH par clé
- La désactivation de la connexion SSH en root
- La désactivation de l'authentification SSH par mot de passe
- Le pare-feu UFW
- Fail2ban

## Utilisation

Le serveur de test doit être accessible par SSH avec une clé et un utilisateur disposant des droits sudo.

Ansible doit être installé avec la collection community.general.

Adapter le fichier inventory.example.ini à son environnement et le copier sous le nom inventory.ini.

    ansible-playbook -i inventory.ini site.yml -K

Pour vérifier la configuration :

    ansible-playbook -i inventory.ini verify.yml -K

## Tests

J'ai testé les playbooks sur une machine virtuelle Debian dédiée.

J'ai ensuite relancé la configuration pour vérifier qu'Ansible ne modifiait pas inutilement le serveur.

## Ce que j'ai appris

Ce projet m'a permis de découvrir Ansible, les playbooks YAML, le durcissement Linux et l'idempotence.

Il s'agit d'un projet d'apprentissage et non d'un audit de conformité complet.
