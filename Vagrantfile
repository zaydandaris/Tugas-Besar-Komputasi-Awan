Vagrant.configure("2") do |config|
  # Pilih sesuai OS Anda: "ubuntu/jammy64" untuk Windows/Intel atau "bento/ubuntu-22.04" untuk Mac M1/M2/M3
  config.vm.box = "ubuntu/jammy64"

  # Definisi 3 VM untuk Sistem Kas Kos
  nodes = [
    ["db-kos", "192.168.56.11", "VM-DB-KeuanganKos"],
    ["backend-kos", "192.168.56.10", "VM-Backend-KeuanganKos"],
    ["frontend-kos", "192.168.56.12", "VM-Frontend-KeuanganKos"]
  ]

  nodes.each do |name, ip, vname|
    config.vm.define name do |machine|
      machine.vm.hostname = name
      machine.vm.network "private_network", ip: ip
      machine.vm.provider "virtualbox" do |vb|
        vb.name = vname
        vb.memory = "1024"
      end

      # Eksekusi Lokal: Menginstal Ansible di setiap VM untuk konfigurasi mandiri
      machine.vm.provision "shell", inline: <<-SHELL
        echo "Menginstal Ansible di #{name}..."
        sudo apt-get update -y
        sudo apt-get install -y ansible
        echo "Menjalankan Playbook untuk #{name}..."
        sudo ansible-playbook /vagrant/playbook.yml -c local -e "target_node=#{name}"
      SHELL
    end
  end
end