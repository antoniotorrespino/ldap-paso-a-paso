# -*- mode: ruby -*-
# vi: set ft=ruby :
#
# Práctica: Configuración de un servidor LDAP paso a paso
# Dominio: antoniotorres.test  |  Red: 192.168.57.0/24

Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm64"
  config.vm.box_check_update = false

  config.vm.provider "virtualbox" do |vb|
    vb.memory = 512
    vb.cpus = 1
  end

  # ---------------------------------------------------------
  # Servidor DNS  -> dns.antoniotorres.test (192.168.57.5)
  # ---------------------------------------------------------
  config.vm.define "dns" do |dns|
    dns.vm.hostname = "dns.antoniotorres.test"
    dns.vm.network "private_network", ip: "192.168.57.5"
    dns.vm.provision "shell", inline: <<~'SHELL'
      apt-get update
      DEBIAN_FRONTEND=noninteractive apt-get install -y bind9 bind9utils dnsutils

      cat > /etc/bind/named.conf.options <<'EOF'
      options {
        directory "/var/cache/bind";
        recursion yes;
        allow-query { any; };
        forwarders { 8.8.8.8; 1.1.1.1; };
        dnssec-validation no;
        listen-on { any; };
        listen-on-v6 { none; };
      };
      EOF

      cat > /etc/bind/named.conf.local <<'EOF'
      zone "antoniotorres.test" {
        type master;
        file "/var/lib/bind/db.antoniotorres.test";
      };
      EOF

      cat > /var/lib/bind/db.antoniotorres.test <<'EOF'
      $TTL 86400
      @       IN SOA dns.antoniotorres.test. admin.antoniotorres.test. (
                      2026121101 ; serial
                      3600       ; refresh
                      1800       ; retry
                      604800     ; expire
                      86400 )    ; negative TTL
      @       IN NS  dns.antoniotorres.test.
      dns     IN A   192.168.57.5
      negocio IN A   192.168.57.7
      ldap    IN A   192.168.57.8
      EOF

      chown bind:bind /var/lib/bind/db.antoniotorres.test
      named-checkconf
      named-checkzone antoniotorres.test /var/lib/bind/db.antoniotorres.test
      systemctl restart named
    SHELL
  end

  # ---------------------------------------------------------
  # Servidor de negocio (web) -> negocio.antoniotorres.test (192.168.57.7)
  # ---------------------------------------------------------
  config.vm.define "negocio" do |negocio|
    negocio.vm.hostname = "negocio.antoniotorres.test"
    negocio.vm.network "private_network", ip: "192.168.57.7"
    negocio.vm.provision "shell", inline: <<~'SHELL'
      apt-get update
      DEBIAN_FRONTEND=noninteractive apt-get install -y apache2 ldap-utils curl
      systemctl enable --now apache2
    SHELL
  end

  # ---------------------------------------------------------
  # Servidor LDAP -> ldap.antoniotorres.test (192.168.57.8)
  # (OpenLDAP se instala a mano en el apartado 4.2)
  # ---------------------------------------------------------
  config.vm.define "ldap" do |ldap|
    ldap.vm.hostname = "ldap.antoniotorres.test"
    ldap.vm.network "private_network", ip: "192.168.57.8"
    ldap.vm.provision "shell", inline: <<~'SHELL'
      apt-get update
    SHELL
  end
end