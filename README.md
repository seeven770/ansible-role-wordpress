cat > /root/projet/Roles/ansible-role-wordpress/README.md <<'EOF'
# ansible-role-wordpress

Ce role Ansible permet de deployer automatiquement un site WordPress avec une base MariaDB sur des systemes Debian/Ubuntu et RedHat/Rocky Linux dans un environnement conteneurise.

## Fonctionnalites

- installation des paquets necessaires selon le systeme
- prise en charge de Debian/Ubuntu et RedHat/Rocky
- initialisation et demarrage de MariaDB
- creation de la base de donnees WordPress
- creation de l utilisateur MariaDB pour WordPress
- telechargement et installation de WordPress
- generation du fichier `wp-config.php`
- configuration d Apache
- utilisation de handlers pour redemarrer Apache si necessaire

## Structure du role

- `defaults/main.yml` : variables configurables
- `vars/main.yml` : variables liees au systeme
- `tasks/install.yml` : installation des paquets et creation des dossiers
- `tasks/mariadb.yml` : initialisation et configuration de MariaDB
- `tasks/wordpress.yml` : telechargement et configuration de WordPress
- `tasks/apache.yml` : configuration Apache
- `handlers/main.yml` : redemarrage Apache
- `templates/wp-config.php.j2` : configuration WordPress
- `templates/wordpress.conf.j2` : configuration Apache

## Variables principales

Les variables suivantes peuvent etre modifiees dans `defaults/main.yml` :

- `wordpress_site_name` : nom logique du site
- `wordpress_download_url` : URL de telechargement de WordPress
- `wordpress_archive_path` : chemin local de l archive telechargee
- `wordpress_install_parent` : dossier parent d installation
- `wordpress_install_dir` : dossier final du site WordPress
- `wordpress_db_name` : nom de la base de donnees
- `wordpress_db_user` : utilisateur MariaDB
- `wordpress_db_password` : mot de passe MariaDB
- `wordpress_db_host` : hote MariaDB
- `wordpress_db_user_host` : hote autorise pour l utilisateur MariaDB
- `wordpress_db_port` : port MariaDB
- `wordpress_server_name` : nom du serveur Apache
- `wordpress_apache_listen_port` : port d ecoute Apache
- `wordpress_mariadb_data_dir` : dossier de donnees MariaDB

## Variables liees au systeme

Le role adapte automatiquement :
- les paquets selon Debian ou RedHat
- le nom du service Apache
- l utilisateur Apache
- le chemin de configuration Apache

Ces variables sont definies dans `vars/main.yml`.

## Exemple de playbook

```yaml
---
- name: Deployer WordPress via role
  hosts: all
  become: true

  roles:
    - ansible-role-wordpress
