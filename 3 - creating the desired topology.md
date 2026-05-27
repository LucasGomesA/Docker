Atualmente, a topologia no código está no arquivo "lab-ebpf.clab.yml", dentro do diretório Linux-Docker;

Currently, the topology inside the code is in the file "lab-ebpf.clab.yml", inside the Linux-Docker directory;

---
A topologia atual é:

The current topology is:

    name: ebpf-lab
    
    topology:
      nodes:
        node-a:
          kind: linux
          image: nicolaka/netshoot:latest
          exec:
            - ip addr add 10.0.0.1/24 dev eth1
    
        node-b:
          kind: linux
          image: nicolaka/netshoot:latest
          # Mount the compiled object file into the node
          binds:
            - xdp_drop.o:/xdp_drop.o
          exec:
            - ip addr add 10.0.0.2/24 dev eth1
    
      links:
        - endpoints: ["node-a:eth1", "node-b:eth1"]

---
Você pode mudar a topologia da maneira como a qual desejar, seja o IP, ordem ou tipo de máquina!

You may change the topology structure as you wish, be its IP, order or type of OS!

---

O próximo passo é a criação da topologia dentro da máquina. Para tal, utilize o comando:

The next step is to create the topology inside the PC. For such, use:

    containerlab deploy -t lab-ebpf.clab.yml --reconfigure

---
Você pode notar que ao aparecer o endereço do nódulo, o IP seja diferente do desejado. Não se assuste, o containerlab cria uma rede de gerenciamento para os nódulos, independente da interface virtual criada entre os nódulos, que é quem possui o IP desejado.

You may notice that after creating the nodes, the IP might differ from the one you chose. DO NOT worry, containerlab creates a management network for the nodes, independent ad maybe different from the virtual interface created between the nodes, wich has the desired IP.

---
Então, agora com a topologia criada, você deve testar a conectividade usando o código:

Thus, after having created the topology, you must run a test to check the connectivity between the nodes by using the code:

    (assumindo que você é um superusuário)
    (assuming you are on superuser)
    
    docker exec -it clab-ebpf-lab-node-a ping -c 3 10.0.0.1
    
    (ou b ao invés de a)
    (or b instead of a)

---
Agora, no próximo arquivo, vamos vizualizar os nódulos.

Now, in the next file, let's visualize the nodes.
