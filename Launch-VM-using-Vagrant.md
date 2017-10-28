# -*- mode: ruby -*-
# vi: set ft=ruby :

$NUM_CPUS = (ENV['NUM_CPUS'] || 2).to_i
$MEMORY = (ENV['MEMORY'] || 1024).to_i
$num_node = (ENV['NUM_NODES'] || 1)
$node_ip_base = "192.168.13."
$node_nfs_ip_base = "192.168.14."
$first_ip_suffix = "11"
$master_ip = $node_ip_base + $first_ip_suffix
$master_nfs_ip = $node_nfs_ip_base + $first_ip_suffix
$node_ips     = $num_node.times.collect { |n| $node_ip_base +     "#{$first_ip_suffix.to_i + 1 + n }"}
$node_nfs_ips = $num_node.times.collect { |n| $node_nfs_ip_base + "#{$first_ip_suffix.to_i + 1 + n }"}

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/trusty64"
  config.vm.provider "virtualbox" do |vb|
    vb.memory = $MEMORY
    vb.cpus = $NUM_CPUS
    config.vm.synced_folder '.', '/home/vagrant/iCan', type: "nfs"
  end
  
  config.vm.provider 'virtualbox' do |vb|
      vb.gui = false
      vb.customize ['setextradata', :id, 'GUI/ScaleFactor', '2.00']
  end
  config.vm.define "ican-master", primary: true do |master|
    master.vm.hostname = "ican-master"
    master.vm.network "private_network", ip: "#{$master_ip}",
                      virtualbox__intnet: "ican-test"
    master.vm.provision "shell", inline: <<-EOF
      echo "master provisioned with address #{$master_ip}"
    EOF
    master.vm.network "private_network", ip: "#{$master_nfs_ip}"
  end

  $num_node.times do |i|
    node_vm_name = "ican-#{i}"
    config.vm.define node_vm_name do |node|
      node_ip = $node_ips[i]
      node_nfs_ip = $node_nfs_ips[i]
      node.vm.hostname = node_vm_name
      node.vm.network "private_network", ip: "#{node_ip}",
                      virtualbox__intnet: "ican-test"
      node.vm.provision "shell", inline: <<-EOF
        echo "Node #{i} provisioned with address #{node_ip}"
      EOF
      node.vm.network "private_network", ip: "#{node_nfs_ip}"
    end
  end
end