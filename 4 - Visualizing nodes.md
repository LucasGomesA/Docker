Para seguir adiante, é necessário que se instale o VsCode usando:

To advance, it is necessary to install VsCode using the command:

    snap install --classic code

---
Depois de instalar o VsCode, abra-o e, em seguida, rode o terminal dentro do VsCode e entre no modo superusuário usando:

After installation, open VsCode and run a terminal inside VsCode, then enter the superuser mode using:

    su

    (seguido da senha)
    (followed by password)

---
Siga os seguintes comandos após, para acessar os arquivos:

Follow the next commands to access the files needes:

1:

    cd /Linux-Docker

2:

    code . --no-sandbox --user-data-dir

    (faça QUESTÃO de que o diretório que você está acesando no VsCode é confiável)
    (BE SURE the directory you are opening is SAFE and TRUSTED before doing it)

---
Ao abrir a nova janela, abra outro terminal e rode:

After the new window opens, open another terminal and run:

    containerlab graph -t lab-ebpf.clab.yml

---
Depois vá a extensões e procure e baixe "simple browser multi";

Next, go to extensions and search and download "simple browser multi";

---
Depois de baixado, volte aos arquivos e presione:

Having finished downloading, go to files and press:

    ctl + shift + P

    (para rodar comandos)
    (to run commands)
  
---
Procure e selecione:

Search and select:

    Simple Browser Multi:Show

---
E escreva:

Then write:

    http://localhost:50080
  
---
Finalmente, você agora vê sua topologia!!!

Finally, you can now visualize your topology!!!
