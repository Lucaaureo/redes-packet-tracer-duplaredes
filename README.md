# Projeto de Rede no Cisco Packet Tracer — Dupla Redes

Trabalho da disciplina **Redes de Computadores** (5º período) do curso de **Bacharelado em Ciência da Computação** da **UESPI**, Floriano – PI, 2026.

**Integrantes:** Luca e Hilário

Rede com **três sub-redes** interligadas por **dois roteadores**. Uma das sub-redes tem os servidores **DHCP, DNS e Web**, que atendem os clientes das três sub-redes. A página Web é acessada pelo nome **`www.duplaredes.local`**.

![Topologia](img/topologia.png)

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| [`duplaredes.pkt`](duplaredes.pkt) | Projeto do Cisco Packet Tracer (versão 9.0.1) |
| [`docs/relatorio-duplaredes.docx`](docs/relatorio-duplaredes.docx) | Relatório completo, com plano de endereçamento, configurações e testes |
| [`configs/R1.txt`](configs/R1.txt), [`configs/R2.txt`](configs/R2.txt) | Comandos de configuração dos roteadores |
| [`img/`](img/) | Prints da topologia e dos testes |

## Equipamentos

| Equipamento | Modelo | Qtd. |
|---|---|---|
| Roteadores (R1, R2) | Cisco 2911 | 2 |
| Switches (SW-A, SW-B, SW-C) | Cisco 2960-24TT | 3 |
| Servidores (DHCP, DNS, WEB) | Server-PT | 3 |
| Clientes | PC-PT | 6 (2 por sub-rede) |

## Plano de endereçamento

| Sub-rede | Rede | Máscara | Gateway |
|---|---|---|---|
| Rede A (servidores) | 192.168.10.0 | 255.255.255.0 (/24) | 192.168.10.1 (R1 Gi0/0) |
| Rede B | 192.168.20.0 | 255.255.255.0 (/24) | 192.168.20.1 (R1 Gi0/1) |
| Rede C | 192.168.30.0 | 255.255.255.0 (/24) | 192.168.30.1 (R2 Gi0/0) |
| Ligação R1–R2 | 10.0.0.0 | 255.255.255.252 (/30) | R1 Gi0/2 = 10.0.0.1 / R2 Gi0/1 = 10.0.0.2 |

| Equipamento | IP | Atribuição |
|---|---|---|
| Servidor DHCP | 192.168.10.2 | Estática |
| Servidor DNS | 192.168.10.3 | Estática |
| Servidor Web | 192.168.10.4 | Estática |
| PCs de cada rede | a partir do .10 da rede | DHCP |

## Configuração

- **Roteamento:** rotas estáticas. O R1 tem uma rota para a Rede C, e o R2 tem rotas para as Redes A e B.
- **DHCP relay:** `ip helper-address 192.168.10.2` nas interfaces das Redes B e C, para que os clientes dessas redes recebam IP do servidor DHCP da Rede A.
- **DHCP:** um pool por sub-rede (`serverPool`, `RedeB`, `RedeC`), com início no endereço .10, o gateway da rede e o DNS 192.168.10.3.
- **DNS:** registro do tipo A `www.duplaredes.local` → `192.168.10.4`.
- **Web:** serviço HTTP com página própria (`index.html`).

## Testes realizados

- Ping entre PCs das três sub-redes ✅
- `ping www.duplaredes.local` a partir de um PC de cada sub-rede ✅
- Página aberta pelo nome no navegador de um cliente da Rede C ✅

![Página Web acessada pelo nome](img/pagina-web-pc-c1.png)

## Como abrir

1. Instale o [Cisco Packet Tracer](https://www.netacad.com/resources/lab-downloads) (versão 9.0.1 ou superior).
2. Abra o arquivo `duplaredes.pkt`.
3. Espere as portas dos switches ficarem verdes (cerca de 30 s) ou use o botão *Fast Forward Time*.
4. Em qualquer PC, abra **Desktop → Web Browser** e acesse `http://www.duplaredes.local`.
