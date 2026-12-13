# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Imagen base de Debian 12
  config.vm.box = "debian/bookworm64"

  # Maquina ns1 (servidor DNS primario)
  config.vm.define "ns1" do |ns1|
    ns1.vm.hostname = "ns1.pablo.test"
    ns1.vm.network "private_network", ip: "192.168.57.10"

    # Instalo bind9 y copio los archivos de configuracion y zonas
    ns1.vm.provision "shell", inline: <<-SHELL
      apt-get update
      apt-get install -y bind9 bind9utils bind9-doc dnsutils

      cp /vagrant/config/ns1/named.conf.options /etc/bind/named.conf.options
      cp /vagrant/config/ns1/named.conf.local /etc/bind/named.conf.local
      cp /vagrant/config/ns1/db.pablo.test /etc/bind/db.pablo.test
      cp /vagrant/config/ns1/db.192.168.57 /etc/bind/db.192.168.57

      chown root:bind /etc/bind/db.*
      systemctl restart bind9
    SHELL
  end

  # Maquina ns2 (servidor DNS secundario)
  config.vm.define "ns2" do |ns2|
    ns2.vm.hostname = "ns2.pablo.test"
    ns2.vm.network "private_network", ip: "192.168.57.11"

    # En el secundario solo copio options y local, las zonas las baja de ns1
    ns2.vm.provision "shell", inline: <<-SHELL
      apt-get update
      apt-get install -y bind9 bind9utils bind9-doc dnsutils

      cp /vagrant/config/ns2/named.conf.options /etc/bind/named.conf.options
      cp /vagrant/config/ns2/named.conf.local /etc/bind/named.conf.local

      systemctl restart bind9
    SHELL
  end

  # Tercera maquina en la misma red para hacer pruebas de dig y AXFR
  config.vm.define "cliente" do |cliente|
    cliente.vm.hostname = "cliente.pablo.test"
    cliente.vm.network "private_network", ip: "192.168.57.20"

    cliente.vm.provision "shell", inline: <<-SHELL
      apt-get update
      apt-get install -y dnsutils
      echo "nameserver 192.168.57.10" > /etc/resolv.conf
      echo "nameserver 192.168.57.11" >> /etc/resolv.conf
    SHELL
  end
end