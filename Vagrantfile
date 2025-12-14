# Vagrantfile for 3 control planes, 2 workers, and 1 HAProxy LB using libvirt
Vagrant.configure("2") do |config|
  config.ssh.insert_key = false
  config.vm.synced_folder ".", "/vagrant", disabled: true

  NODES = {
    "lb"  => { ip: "192.168.100.10", memory: 512,  cpus: 1, disk: "10G" },
    "cp1" => { ip: "192.168.100.11", memory: 3072, cpus: 2, disk: "20G" },
    "cp2" => { ip: "192.168.100.12", memory: 3072, cpus: 2, disk: "20G" },
    "cp3" => { ip: "192.168.100.13", memory: 3072, cpus: 2, disk: "20G" },
    "w1"  => { ip: "192.168.100.21", memory: 4096, cpus: 2, disk: "30G" },
    "w2"  => { ip: "192.168.100.22", memory: 4096, cpus: 2, disk: "30G" },
  }

  NODES.each do |name, opts|
    config.vm.define name do |node|
      node.vm.box = "generic/rocky9"
      node.vm.hostname = "k8s-#{name}"

      # Static IP on a libvirt NAT-ed private network
      node.vm.network "private_network",
        ip: opts[:ip],
        libvirt__network_name: "k8s-net",
        libvirt__dhcp_enabled: false,
        libvirt__mode: "nat"

      node.vm.provider :libvirt do |lv|
        lv.cpus   = opts[:cpus]
        lv.memory = opts[:memory]
        lv.nic_model_type = "virtio"
        lv.nested = true
        # Create primary disk with requested size
        lv.storage :file, size: opts[:disk], bus: "virtio"
      end

      # Make hostnames predictable inside VMs
      node.vm.provision "shell", inline: <<-SHELL
        set -euo pipefail
        sudo hostnamectl set-hostname #{name}
      SHELL
    end
  end
end
