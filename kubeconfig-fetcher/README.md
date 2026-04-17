# Ansible Kubernetes Cluster kubeconfig Fetcher

Obter e gerenciar kubeconfig do cluster Kubernetes HA em máquinas de controle e bastians via Ansible.

## Escopo

- Conectar remotamente aos control planes para copiar o `admin.conf`.
- Validar acesso ao cluster Kubernetes localmente com `kubectl`.
- Compartilhar kubeconfig via Git para múltiplos ambientes de controle.
- Funcionar como repositório mínimo e independente do projeto principal.

## Pré-requisitos

- Garantir acesso SSH com chave para o usuário ansible na porta 37389 nos control planes.
- Garantir sudo sem prompt para o usuário ansible.
- Quando a chave privada estiver armazenada em caminho protegido, como `/home/ansible/.ssh/id_rsa`, executar os comandos com `sudo`.
- Instalar `ansible` na máquina de controle (versão 2.10+).
- Instalar `kubectl` opcionalmente para validação local (recomendado).

## Configuração inicial

### Clonar o repositório

```bash
git clone https://github.com/erivandosena/kubernetes-kubeadm.git
cd kubeconfig-fetcher
```

### Ajustar inventário conforme o ambiente

Editar `inventory/hosts.ini` com os IPs dos control planes:

```bash
vim inventory/hosts.ini
```

Exemplo de configuração:

```ini
[k8s_masters]
controlplane1 ansible_host=10.180.0.xxx
controlplane2 ansible_host=10.180.0.xxx
controlplane3 ansible_host=10.180.0.xxx

[all:vars]
ansible_user=ansible
ansible_port=22
ansible_ssh_private_key_file=/home/ansible/.ssh/id_rsa
```

Adaptar conforme o ambiente:

- `ansible_host`: IP ou hostname de cada control plane.
- `ansible_port`: Porta SSH padrão.
- `ansible_ssh_private_key_file`: Caminho da chave privada local do usuário ansible.

### Validar conectividade

Testar conexão SSH antes de executar o playbook:

```bash
ssh -i /caminho/da/chave -p 22 ansible@10.180.0.xxx 'sudo cat /etc/kubernetes/admin.conf' | head -n 5
```

## Obter kubeconfig

### Executar playbook de fetch

Definir as variáveis de ambiente e executar:

```bash
export ANSIBLE_CONFIG=$PWD/ansible.cfg

ansible-playbook -i inventory/hosts.ini playbooks/fetch-kubeconfig.yml
```

Caso a chave privada esteja em caminho protegido:

```bash
sudo ANSIBLE_CONFIG=$PWD/ansible.cfg ansible-playbook -i inventory/hosts.ini playbooks/fetch-kubeconfig.yml
```

**O playbook executará automaticamente:**

1. Buscar o `admin.conf` do primeiro control plane.
2. Armazenar cópia em `./artifacts/admin.conf` (para versionamento ou backup).
3. Copiar para `~/.kube/config` com permissões `600` (padrão kubectl).
```

### Desabilitar cópia automática para ~/.kube/config

Caso não deseje copiar automaticamente para `~/.kube/config`, executar com:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/fetch-kubeconfig.yml -e install_to_kubeconfig_home=false
```

Neste caso, o `admin.conf` ficará disponível apenas em `./artifacts/admin.conf` para uso manual.

### Validar acesso ao cluster

Instalar `kubectl` se não estiver disponível:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl
kubectl version --client
```

**Após executar o playbook de fetch, o kubeconfig já estará instalado em `~/.kube/config`.**

Validar acesso ao cluster:

```bash
kubectl get nodes -o wide
```

Saída esperada:

```
NAME            STATUS   ROLES           AGE     VERSION   INTERNAL-IP
controlplane1   Ready    control-plane   365d     v1.35.3   10.180.0.xxx
controlplane2   Ready    control-plane   365d     v1.35.3   10.180.0.xxx
worker1         Ready    <none>          365d     v1.35.3   10.180.0.xxx
worker2         Ready    <none>          365d     v1.35.3   10.180.0.xxx
```

### Usar kubeconfig localmente

**Padrão (recomendado):** O kubeconfig já está instalado em `~/.kube/config` após executar o playbook:

```bash
kubectl get pods -A
kubectl get nodes
kubectl get services -A
```

**Alternativas:**

Opção 1: Usar arquivo explicitamente (quando `install_to_kubeconfig_home=false`):

```bash
kubectl --kubeconfig ./artifacts/admin.conf get pods -A
```

Opção 2: Instalar manualmente em `~/.kube/config` (se usar `install_to_kubeconfig_home=false`):

```bash
mkdir -p ~/.kube
cp ./artifacts/admin.conf ~/.kube/config
chmod 600 ~/.kube/config
kubectl get pods -A
```

## Troubleshooting

### Erro: "No hosts matched"

Validar se o grupo `k8s_masters` existe no inventário:

```bash
ansible-inventory -i inventory/hosts.ini --list
```

### Erro: "Permission denied (publickey)"

Validar acesso SSH e permissões da chave privada:

```bash
ssh -i /caminho/da/chave -p 22 ansible@10.180.0.xxx 'echo ok'

ls -l /caminho/da/chave
```

A chave deve ter permissões `600`.

### Erro: "admin.conf: No such file or directory"

Validar que o cluster foi inicializado e que o usuário ansible possui sudo sem prompt:

```bash
ssh -i /caminho/da/chave -p 22 ansible@10.180.0.xxx 'sudo ls -la /etc/kubernetes/admin.conf'
```

## Observações operacionais

- O arquivo `~/.kube/config` contém credenciais de acesso ao cluster; **proteger localmente** como um segredo.
- Uma cópia também é mantida em `./artifacts/admin.conf` para backup e versionamento (gitignored).
- O playbook cria automaticamente `~/.kube/` com permissões `700` se não existir.
- O kubeconfig é instalado com permissões `600` conforme os padrões de segurança kubectl.
- Ao clonar este repositório em um novo bastian, apenas ajustar `inventory/hosts.ini` com os IPs corretos do ambiente e executar o playbook.
- Para desabilitar a cópia automática para `~/.kube/config`, executar com `-e install_to_kubeconfig_home=false`.
- Para múltiplos clusters, considerar branches Git ou estrutura de subdireórios:

```
kubeconfig-fetcher/
├── cluster-C1/
│   ├── inventory/
│   ├── artifacts/
│   └── playbooks -> ../playbooks (symlink)
├── cluster-C2/
│   ├── inventory/
│   ├── artifacts/
│   └── playbooks -> ../playbooks (symlink)
```

## Referência

Este repositório é um subconjunto mínimo do projeto [k8s-ha-cluster-ansible](../k8s-ha-cluster-ansible). Para referência completa, gerenciamento do cluster ou modificações na infraestrutura, consultar o projeto principal.
