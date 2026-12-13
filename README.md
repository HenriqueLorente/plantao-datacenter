<p align="center"><img src="img/logo.png" alt="Plantão Datacenter" width="520"></p>

<p align="center"><b>Você é o plantonista da madrugada de um datacenter. Os chamados não param de chegar.</b><br>
Jogo em 3D para aprender e praticar <b>Linux, redes, Kubernetes e DevOps</b> num terminal de verdade.<br>
Roda no navegador do PC · 100% offline · em português</p>

<p align="center">
<img src="img/01-datacenter-3d.jpg" width="49%"> <img src="img/02-terminal.jpg" width="49%">
</p>

> 🎥 **Vídeo mostrando o jogo:** _em breve no canal [@litux_henrique](https://www.youtube.com/@litux_henrique)_

## O que tem no jogo

- **Modo Plantão:** turnos com chamados sorteados, prazo (SLA) e a saúde do datacenter caindo enquanto eles estão abertos. Você anda pela sala, troca peças nos racks e resolve tudo no terminal: `ssh`, `systemctl`, `journalctl`, switch estilo Cisco, `kubectl`, `git`, Argo CD, Ansible, `podman`…
- **47 tipos de chamado:** nginx fora, disco cheio, RAID degradado, cabo solto, VLAN errada, loop de switch derrubando uma fileira inteira, SELinux, fstab no console remoto, MTU, firewall provado com `tcpdump`, HPA parado, NetworkPolicy, deploy canário, vazamento de água, alarme de fumaça, failover para o site de DR…
- **Telão do NOC:** Zabbix, Argo CD, Grafana e mapa de dependências mostrando o que cada falha derruba.
- **Trilhas e provas:** simulados no terminal de **CKA, LPIC-1, LPIC-2 e LPIC-3**, com 85 tarefas, prática com dicas, simulado com tempo e gabarito explicado.
- **Carreira:** de Estagiário do NOC a Arquiteto de Infra, com XP, conquistas, desafio do dia, tutorial e até um estagiário para delegar chamados.

<p align="center">
<img src="img/04-mapa-incidente.jpg" width="49%"> <img src="img/06-simulado-cka.jpg" width="49%">
</p>

## Como jogar

Você precisa de um **PC com navegador** (Chrome, Edge ou Firefox), teclado e mouse. Escolha um jeito:

### 1. Com container (Podman ou Docker), o mais fácil

```bash
podman run -d --name plantao -p 8080:80 ghcr.io/henriquelorente/plantao-datacenter:latest
```
Abra **http://localhost:8080** e pronto. (Com Docker, troque `podman` por `docker`.)

Atualizar para a versão mais nova:
```bash
podman pull ghcr.io/henriquelorente/plantao-datacenter:latest
podman rm -f plantao
podman run -d --name plantao -p 8080:80 ghcr.io/henriquelorente/plantao-datacenter:latest
```
Parar: `podman stop plantao` · Voltar a jogar: `podman start plantao`

### 2. Com Docker Compose

Baixe o [`docker-compose.yml`](docker-compose.yml) deste repositório e rode:
```bash
docker compose up -d        # ou: podman compose up -d
```

### 3. Sem container (só Python)

1. Em **[Releases](../../releases/latest)**, baixe o **`plantao-datacenter-web-vXX.zip`**
2. Extraia e rode, dentro da pasta extraída:
```bash
cd web
python3 -m http.server 8080      # no Windows: python -m http.server 8080
```
3. Abra **http://localhost:8080**

> Abrir o `index.html` com dois cliques também costuma funcionar, mas alguns navegadores bloqueiam arquivos locais. Com o servidor acima não tem erro.

## Controles

| Tecla | Ação |
|---|---|
| **W A S D** | andar |
| arrastar o mouse | olhar em volta |
| **E** ou clique | interagir (mesa do NOC, racks, carrinho de peças) |
| **M** | liga/desliga o som |
| ↑ / ↓ no terminal | histórico de comandos |
| **Tab** no terminal | completar |

Primeira vez? Na Central de chamados, clique em **🎓 Tutorial**.

## Dúvidas e sugestões

Achou um bug ou tem ideia de chamado novo? Abra uma **[Issue](../../issues)** com print ou vídeo.
Novidades de cada versão: **[Releases](../../releases)**.

## Licença

Jogo gratuito para **uso pessoal e educacional** (pode gravar vídeo e fazer live jogando!). Veja [LICENSE.md](LICENSE.md).
O código-fonte não é público.

Feito por **Henrique Lorente** · [@litux_henrique](https://www.youtube.com/@litux_henrique)
