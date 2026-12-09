# ARP desk: downloads

Os pacotes de instalação do ARP desk. O código-fonte não fica aqui.

## Linux (Debian, Ubuntu 22.04+ e derivados, x86_64)

Baixe a versão mais recente e instale com o apt, que traz as bibliotecas do sistema de que o pacote precisa:

```bash
wget https://github.com/arp-org/arp-desk-releases/releases/latest/download/arp-desk_amd64.deb
sudo apt install ./arp-desk_amd64.deb
```

O ARP desk aparece no menu de aplicativos; `arp` é a linha de comando. Para atualizar, instale o pacote novo por
cima; para remover, `sudo apt remove arp-desk`. Cada release traz também o `.sha256` de cada pacote.

## Windows

Pela [Microsoft Store](https://apps.microsoft.com/detail/9PMMZTGB28P3?hl=pt-br&gl=BR).
