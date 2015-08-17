# SERVER

## En ubuntu 12.04

### Ruby y sus dependencias
```bash
sudo apt-get update
sudo apt-get install -y software-properties-common wget g++ make python-software-properties build-essential
sudo apt-add-repository ppa:brightbox/ruby-ng
sudo apt-get update
sudo apt-get install ruby2.1 ruby2.1-dev git-core curl zlib1g-dev libssl-dev libreadline-dev libyaml-dev  libxml2-dev libxslt1-dev libcurl4-openssl-dev libffi-dev postgresql postgresql-server-dev-9.1 imagemagick cups-bsd libcups2-dev libxslt1-dev cups-pdf  libmagickwand-dev nginx git nodejs redis-server
```

### Instalar gemas sin documentación y actualizar
```bash
echo “gem: --no-ri --no-rdoc” >> ~/.gemrc

# Actualizar gem-system
gem update --system 
---- > Si te tira error de permisos (fix that...)
mkdir /var/lib/gems
chmod -R 777 /var/lib/gems /usr/local/bin /usr/local/lib/
-----> 

gem install bundler
```

### Configurar Postgresql
- Editar el archivo /etc/postgresql/9.1/main/postgresql.conf y cambiar éstas lineas
```bash
listen_addresses = '*' 
password_encryption = on
```

- Editar el archivo /etc/postgresql/9.1/main/pg_hba.conf y cambiar éstas lineas
```
local   all             postgres                                ident
local   all             all                                     md5
host    all             all             127.0.0.1/32            trust
host    all             all             ::1/128                 md5
```
- reiniciar servicio y crear usuario y DB para print_hub
```
sudo service postgresql restart
sudo su postgres
psql

CREATE ROLE print_hub WITH SUPERUSER CREATEDB CREATEROLE LOGIN ENCRYPTED PASSWORD 'print_hub' NOINHERIT VALID UNTIL 'infinity';
CREATE DATABASE print_hub_production;
```

### Configurar usuario de producción y crear directorios
```
sudo useradd --system deployer --group www-data 
sudo passwd deployer [passwd]
sudo mkdir -p /var/rails
sudo chown -R deployer:www-data /var/rails
sudo su deployer
mkdir -p /var/rails/print_hub
mkdir -p /var/rails/print_hub/shared
mkdir -p /var/rails/print_hub/shared/config
```

### Copiar configuraciones (o editarlas a gusto)
```
wget https://raw.githubusercontent.com/Shelvak/print_hub/master/config/app_config.example.yml -O /var/rails/print_hub/shared/config/app_config.yml

wget https://raw.githubusercontent.com/Shelvak/print_hub/master/config/secrets.example.yml -O /var/rails/print_hub/shared/config/secrets.yml
```

### Script de inicio de servicios [Sidekiq, Unicorn]
```
sudo wget https://raw.githubusercontent.com/Shelvak/print_hub/master/config/unicorn_init.sh -O /etc/init.d/unicorn
sudo chmod 777 /etc/init.d/unicorn
sudo update-rc.d unicorn defaults
sudo update-rc.d unicorn enable
# hacer lo mismo para sidekiq
```


# CLIENTE (Dentro de la carpeta print_hub)
### Configurar IP de destino y preferencias en
```
config/deploy.rb
config/deploy/production.rb
```

### Copiar la llave ssh
```
ssh-copy-id deployer@ip
```

### Largamos el deploy
```
cap production deploy log_level=debug 
```
