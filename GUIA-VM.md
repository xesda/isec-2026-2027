# Guia: repetir as experiências na VM Ubuntu do Proxmox

Grupo 06 · DD 2026/27 · QUIC e HTTP/3

A VM com 2 vCPU, 2 GB de RAM e 10 GB de disco chega para isto. Tudo corre **dentro de uma só VM**: o `lab.sh` cria dois *network namespaces* (cliente e servidor) ligados por dois cabos virtuais, por isso a placa `vmbr10` e a firewall do Proxmox não entram nas medições. A VM só precisa de Internet para instalar pacotes e o Go.

Tempo total estimado: cerca de 45 minutos, dos quais cerca de 25 são de medições.

---

## 0. Antes de começar

Na consola da VM (no Proxmox, *Console*), entra com o teu utilizador e verifica:

```bash
ip -4 addr show            # anota o IP da VM (para copiar ficheiros por scp)
curl -sI https://go.dev | head -1   # se aparecer uma linha "HTTP/...", a VM tem Internet
df -h /                    # precisas de pelo menos 2 GB livres
```

## 1. Copiar o zip para a VM

No **teu PC** (PowerShell no Windows ou terminal no Linux/macOS), na pasta onde está o zip:

```bash
scp DD-2627-Proj-Grp06.zip <utilizador>@<IP_DA_VM>:~
```

Se o `scp` disser *Connection refused*, instala o servidor SSH na VM e tenta de novo:

```bash
sudo apt update && sudo apt install -y openssh-server
```

(No Windows também podes usar o WinSCP com o mesmo utilizador e IP.)

## 2. Instalar os pacotes

Na VM:

```bash
sudo apt update
sudo DEBIAN_FRONTEND=noninteractive apt install -y \
  unzip curl iproute2 iptables nftables ethtool conntrack \
  tcpdump tshark python3 python3-matplotlib
```

Ativar o `netem` (emulador de atraso do núcleo):

```bash
sudo modprobe sch_netem || { sudo apt install -y linux-modules-extra-$(uname -r) && sudo modprobe sch_netem; }
lsmod | grep netem
```

Se aparecer `sch_netem`, ótimo. Se não houver forma de o carregar (alguns núcleos "kvm" não o têm), não faz mal: o `lab.sh` passa automaticamente a usar o emulador próprio por NFQUEUE, que foi o usado no relatório.

## 3. Instalar o Go 1.26

O `go.mod` exige Go 1.26; o Go do `apt` é mais antigo, por isso instala-se o oficial:

```bash
cd ~
curl -LO https://go.dev/dl/go1.26.0.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.26.0.linux-amd64.tar.gz
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc
go version          # deve mostrar go1.26.0
```

## 4. Descompactar e compilar

```bash
cd ~
unzip DD-2627-Proj-Grp06.zip
cd ~/DD-2627-Proj-Grp06/codigo
chmod +x *.sh
go build -o qlab .      # descarrega quic-go e compila (1 a 2 minutos)
ls -l qlab
```

**A partir daqui, fica sempre na pasta `~/DD-2627-Proj-Grp06/codigo`.**

## 5. Montar o laboratório e validar

```bash
sudo ./lab.sh up        # cria namespaces cli/srv e os caminhos A e B
sudo ./lab.sh server    # arranca o servidor HTTP/2 (TCP 443) + HTTP/3 (UDP 443)
sudo ./lab.sh emu       # diz "netem" ou "nfqueue"
```

Teste rápido com RTT de 50 ms:

```bash
sudo ./lab.sh cond 50 0 20
sudo ip netns exec cli ./qlab handshake -proto h3 -n 3
sudo ip netns exec cli ./qlab handshake -proto h2 -n 3
```

Deves ver `ttfb_mean` perto de **105 ms** no HTTP/3 e **155 ms** no HTTP/2 (2 e 3 RTT). Se os valores forem estes, o laboratório está bem montado.

> Depois de reiniciar a VM os namespaces desaparecem: repete `sudo ./lab.sh up` e `sudo ./lab.sh server`.

## 6. Correr as experiências

Correm em segundo plano para não se perderem se a consola fechar.

**E1 (handshake), E2a (transferência com perdas) e E3 (migração)**, cerca de 15 a 20 minutos:

```bash
sudo nohup ./run_all.sh > /tmp/run_all.log 2>&1 &
tail -f /tmp/run_all.log      # Ctrl+C só sai do tail; o script continua
```

Termina quando aparecer `# FIM`. Depois, **E2b (head-of-line isolado)**, cerca de 5 minutos:

```bash
sudo nohup ./run_e2b.sh > /tmp/run_e2b.log 2>&1 &
tail -f /tmp/run_e2b.log
```

Os resultados ficam em `~/DD-2627-Proj-Grp06/resultados/` (`results.txt`, `results_e2b.txt`, `trace_*.csv`, `e2b/*.csv`). **Atenção:** estes scripts substituem os resultados que vinham no zip.

Se quiseres correr uma experiência à mão, os comandos estão no capítulo 5 do relatório. Por exemplo:

```bash
sudo ./lab.sh cond 50 2 20
sudo ip netns exec cli ./qlab hol -proto h2 -streams 8 -size 131072 -n 15
sudo ip netns exec cli ./qlab hol -proto h3 -streams 8 -size 131072 -n 15
```

## 7. Gerar as capturas

```bash
sudo ./captures.sh        # cerca de 2 minutos
ls -l ../capturas
```

Ficam as nove capturas `DD-2627-Proj-Grp06-Cap05-01.pcapng` a `…-09.pcapng`, com as chaves TLS **embutidas** no ficheiro (`editcap --inject-secrets`). Substituem as que vinham no zip.

| Captura | Conteúdo |
|---|---|
| 01 | HTTP/2, ligação nova (RTT 50 ms) |
| 02 | HTTP/3, ligação nova |
| 03 | HTTP/3, ticket + ligação 0-RTT |
| 04 / 05 | HTTP/2 / HTTP/3, 8 pedidos com 2 % de perda |
| 06 / 07 | HTTP/3 / HTTP/2, queda da interface a0 |
| 08 / 09 | HTTP/3 / HTTP/2, religação de NAT (porto 40000) |

## 8. Gerar os gráficos

```bash
python3 plots.py          # grava em ../resultados/graficos/
```

São os mesmos ficheiros que o relatório usa (`e1_ttfb.pdf`, `e2a_bulk.pdf`, `e2b_cdf.pdf`, `e2b_late.pdf`, `e3_trace.pdf`). Para atualizar o relatório, substitui os da pasta `img/` do projeto Overleaf por estes.

## 9. Trazer tudo para o PC e abrir no Wireshark

Na VM, devolve os ficheiros ao teu utilizador (foram criados como root):

```bash
sudo chown -R $USER ~/DD-2627-Proj-Grp06
```

No **teu PC**:

```bash
scp -r <utilizador>@<IP_DA_VM>:~/DD-2627-Proj-Grp06/capturas .
scp -r <utilizador>@<IP_DA_VM>:~/DD-2627-Proj-Grp06/resultados .
```

Abre qualquer `.pcapng` no Wireshark (de preferência **4.4 ou mais recente**). Não é preciso configurar chaves: o tráfego aparece logo decifrado (pacotes `HTTP2` e `HTTP3`/`QUIC` com o conteúdo visível). Filtros úteis:

| O que ver | Filtro |
|---|---|
| Pacotes 0-RTT (captura 03) | `quic.long.packet_type == 1` |
| Retransmissões TCP (captura 04) | `tcp.analysis.retransmission` |
| PATH_CHALLENGE / PATH_RESPONSE (06, 08) | `quic.frame_type == 0x1a \|\| quic.frame_type == 0x1b` |
| RST do servidor na religação de NAT (09) | `tcp.flags.reset == 1` |
| Pedidos HTTP/3 | `http3` |

No Wireshark 4.2 alguns pacotes do servidor aparecem como *Unknown QUIC connection*: é uma limitação dessa versão (secção 6.4 do relatório).

## 10. Atualizar o relatório com os novos números

1. Abre `resultados/results.txt` e `results_e2b.txt` e copia os valores para as tabelas 6.1 a 6.4 do capítulo 6 (`cap6-resultados.tex`).
2. Se a captura nova tiver números de pacote diferentes dos citados no texto (por exemplo "pacote 2890"), corrige-os no capítulo 6 depois de abrires a captura.
3. Se o `lab.sh emu` disse **netem**, atualiza a secção 5.1.3 (`cap5-guiao.tex`): o atraso e o débito passaram a ser feitos com `tc netem` nas interfaces veth, e a perda continua com `iptables` à entrada do recetor. Atualiza também a secção 5.1.1 com os dados da VM (Proxmox, 2 vCPU, 2 GB).

## 11. Desmontar

```bash
sudo ./lab.sh down
```

## Problemas comuns

| Sintoma | Solução |
|---|---|
| `go: command not found` | `source ~/.bashrc` ou abre uma nova sessão |
| `go build` falha a descarregar módulos | a VM não tem Internet ou tem proxy: confirma com `curl -sI https://proxy.golang.org` |
| `RTNETLINK answers: File exists` no `up` | o laboratório já existe: `sudo ./lab.sh down` e repete |
| `handshake` dá erro de ligação | o servidor não está a correr: `sudo ./lab.sh server` e vê `/tmp/qlab/server.log` |
| Valores do handshake longe de 105/155 ms | corre `sudo ./lab.sh cond 50 0 20` antes do teste |
| `tshark` pergunta sobre utilizadores não-root | responde "No"; os scripts correm com `sudo` |
