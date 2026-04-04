Author: Daniel Batubenga


# Kubernetes & Cilium Cluster Automation via Ansible

Este repositório contém uma IaC completa que automatiza o provisionamento de um cluster Kubernetes 1.35 com kubeadm.

## Principais Tecnologias e Camadas
- **Container Runtime**: Docker integrado via `cri-dockerd`.
- **Orquestrador**: Kubernetes v1.35 via `kubeadm`.
- **Rede e Segurança (CNI)**: **Cilium** (removi o Kube-Proxy e adicionei como LoadBalancer IPAM nativo com L2 Announcements).
- **Observabilidade de Rede**: Hubble UI expondo que expoe a topologia em tempo real pelo navegador.
- **API Gateway (Ingress)**: **Kong Gateway** exposto localmente como serviço do tipo LoadBalancer, deixei configurado para exportar métricas para (`prometheus.io/scrape`).

---

## 🚀 Primeiros Passos (Getting Started)

Para orquestrar este cluster do zero ou plugar novos *nodes* futuramente, siga os passos abaixo.

### 1. Preparação do Ambiente
Garanta que a máquina orquestradora atenda aos requisitos:
- **Ansible** instalado (`sudo apt install ansible`).
- Chaves SSH copiadas para os Nós de destino (ex: `ssh-copy-id user@suasmaquinas`) garantindo navegação sem necessidade de senha `sudo`.

### 2. Configuração do Inventário (`hosts`)
Edite o arquivo `hosts` na raiz para apontar para o IP das suas máquinas reais:

```ini
[Master]
seu-master-ip

[Worker]
seu-worker-ip
```

### 3. Variáveis de Ambiente Globais (`group_vars/all.yml`)
Todas as configurações mutáveis ficam agrupadas no arquivo [group_vars/all.yml](group_vars/all.yml). 
- Modifique `cilium_l2_interface` para ser o nome correto da Placa de Rede da sua máquina ligada à internet (ex: `ens33` ou `eth0`).
- Modifique `cilium_lb_ipam_start` e `stop` para um range livre na sua rede Wi-fi ou Switch local onde os LoadBalancers poderão existir virtualmente.

### 4. Executando o Deploy
Tudo pronto! Com sua infra planificada e configurada localmente, dispare a execução mestre com:

```bash
ansible-playbook -i hosts site.yml
```

---


