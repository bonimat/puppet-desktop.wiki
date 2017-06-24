# Installazione di un ubuntu desktop.
Nella prima fase si predispon una infrastruttura basata su Puppet per l'installazione delle applicazioni che generalmente uso. In una seconda fase invece si utilizzerà Docker per allestire un ambiente di sviluppo che sia facilmente gestibile (creare, modificare, distruggere e poi ricreare).

## Stato iniziale (19/05/2017):
* Ubuntu 16.04.2 LTS
* Java: Java(TM) SE Runtime Environment (build 1.8.0_131-b11)
* Pulse secure
* Git 2.7.4

## Fase 1 : Puppet
Elenco delle applicazioni che si intendono installare oltre le normali previste dalla distribuzioni di ubuntu:
- Terminal
- Atom
- NetBeans
- Docker
- Moodle per docker https://github.com/lucisgit/docker-moodle-dev/tree/master/apache
  docker run --name dev-moodle-fe -p 80:80 -v /home/user/git/moodle:/var/www/moodle -v /home/user/moodledata:/srv/moodledata -d lucisgit/docker-moodle-apache-dev

### Installazione Puppet è sufficiente l'agent):

```
wget https://apt.puppetlabs.com/puppetlabs-release-pc1-xenial.deb
sudo dpkg -i puppetlabs-release-pc1-xenial.deb
sudo apt-get update
sudo apt-get install -y puppet-agent
sudo apt-get upgrade -y
sudo ln -s /opt/puppetlabs/bin/puppet /usr/local/bin/puppet

```



## Fase 2 : Docker
- Mysql
- Apache2
- Php 7
- Moodle

### Appunti puppet
Per creare un nuovo modulo puoi usare il comando :
```
puppet module generate <autore>_<nome modulo>
```