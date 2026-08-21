# Instalação do servidor

## Sobre

O servidor foi configurado utilizando o Debian GNU/Linux, instalado em um computador dedicado para funcionar como servidor local.

A instalação foi realizada de forma minimalista, sem ambiente gráfico, mantendo apenas os componentes necessários para administração e execução dos serviços. O intuito de não ter ambiente gráfico foi extrair o maximo dos componentes, ja que o uso de uma interface exigiria mais do hardware de forma desnecessária.

## Hardware utilizado

- **Processador:** Intel Celeron J1800
- **Memória RAM:** 4 GB
- **Armazenamento:** 320 GB
- **Sistema:** Debian GNU/Linux 13 (Trixie)
- **Arquitetura:** x86_64

## Objetivo do servidor

O objetivo deste projeto é transformar um computador antigo em um servidor para estudos de Administração de Sistemas, Linux, Redes e Serviços de Infraestrutura. A ideia é mostrar que até hardwares "ultrapassados" possam ter valor ainda.

## O servidor será utilizado para

- Armazenamento e compartilhamento de arquivos
- Acesso remoto através de SSH
- Gerenciamento de usuários e permissões
- Prática de administração de sistemas Linux
- Configuração e gerenciamento de serviços de rede

*O Debian foi instalado utilizando um pendrive bootavel*.

Como foi informado mais acima durante a instalação, foi escolhido o modo de instalação sem ambiente gráfico, deixando o servidor preparado para ser administrado principalmente através do terminal.

Após a instalação, o sistema foi atualizado para garantir que os pacotes instalados estivessem em suas versões mais recentes disponíveis nos repositórios configurados.

sudo apt update
sudo apt upgrade

Após a conclusão da instalação e das atualizações, o servidor ficou disponível para iniciar as configurações de rede e dos serviços. Agora ja estaria disponivel para uso então cabe ao administrador saber direcionar a melhor forma de uso desse servidor. Abaixo temos uma imagem do sistema ja funcionando, onde comprova a instalação do servidor: 

![alt text](debianterminal-1.png)

SISTEMA OPERACIONAL: Debian GNU/linux;
VERSÃO : 13.

Também podemos ver o partcionamento do disco com o comando lsblk.<br>
Observação: Essa imagem foi feita atraves do acesso remoto pelo windows usando Samba onde iremos explicar na sessão do Samba e tambem acesso remoto.