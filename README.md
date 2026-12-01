# Ansible
-----

#  Automação de Instalação do Docker e Servidor Apache com Ansible

Este repositório contém um playbook Ansible projetado para provisionar e configurar automatizadamente um servidor de aplicação web em instâncias rodando Ubuntu/Linux na AWS (ou em outro provedor).

-----

##  Sobre o Projeto

O playbook realiza todo o processo de preparação do ambiente e inicialização do serviço, cobrindo as seguintes etapas:

1.  **Atualização do Sistema**: Atualiza o cache do gerenciador de pacotes `apt` em distribuições Ubuntu.
2.  **Instalação de Dependências**: Adiciona os pacotes necessários para suporte a repositórios HTTPS (`apt-transport-https`, `ca-certificates`, `curl`, `software-properties-common`).
3.  **Configuração do Docker**:
      - Adiciona a chave GPG oficial do Docker.
      - Adiciona o repositório estável do Docker.
      - Instala a versão mais recente do `docker-ce`.
      - Garante que o serviço do Docker esteja em execução e habilitado para inicializar com o sistema.
      - Instala a biblioteca `python3-docker` necessária para a manipulação de containers via Ansible.
4.  **Implantação do Apache**:
      - Baixa e executa a imagem oficial do Apache (`httpd:latest`).
      - Configura a política de reinicialização como `always`.
      - Mapeia a porta `80` do host para a porta `80` do container.
      - Mapeia o diretório local `/home/ubuntu/site` para o diretório raiz de documentos do Apache (`/usr/local/apache2/htdocs/`).

-----

## Pré-requisitos

  - **Ansible** instalado na máquina de controle (versão 2.9+ recomendada).
  - Acesso SSH com privilégios de `sudo` configurado para o grupo de hosts `aws`.
  - Conteúdo do site estático hospedado no diretório `/home/ubuntu/site` da máquina de destino.

-----

## 📁 Estrutura de Arquivos Sugerida

``` text
.
├── hosts              # Arquivo de inventário contendo o grupo [aws]
├── playbook.yml       # Playbook principal com as tarefas de instalação e deploy
└── README.md          # Documentação do projeto

```

-----

## 🚀 Como Executar

1.  **Clone o repositório:**
    
    ``` bash
    git clone [link ]
    cd seu-repositorio
    
    ```

2.  **Ajuste o arquivo de inventário (`hosts`)** garantindo que o grupo `aws` aponte para seus servidores/instâncias destino.

3.  **Execute o Playbook:**
    
    ``` bash
    ansible-playbook -i hosts playbook.yml
    
    ```

-----

## 🌐 Verificação

Após a execução bem-sucedida, acesse o endereço IP público ou DNS da sua instância no navegador:

``` text
http://<IP_DO_SERVIDOR>

```

-----


