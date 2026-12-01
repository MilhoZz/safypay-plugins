# SafyPay para servidores Minecraft

Plugin e mods oficiais da [SafyPay](https://safypay.store). Eles entregam no servidor o que o jogador comprou na loja: comandos, cargos e itens, logo depois que o pagamento é confirmado.

O jeito mais fácil de baixar é pelo painel da SafyPay, em **Configurações > Integrações > Minecraft > Baixar plugin ou mod**. Lá você escolhe a plataforma e a versão do jogo, e o painel indica o arquivo certo.

## Versão atual: 1.3.0

| Arquivo | Plataforma | Minecraft |
| --- | --- | --- |
| [`SafyPay-1.3.0.jar`](v1.3.0/SafyPay-1.3.0.jar) | Paper e Purpur (plugin, com loja no jogo via `/loja`) | 1.20 a 26.3 |
| [`SafyPay-1.3.0-fabric.jar`](v1.3.0/SafyPay-1.3.0-fabric.jar) | Fabric (mod, precisa do Fabric API) | 1.20 a 26.3 |
| [`SafyPay-1.3.0-forge.jar`](v1.3.0/SafyPay-1.3.0-forge.jar) | Forge (mod) | 1.20 a 26.3, menos 1.20.5 e 1.21.2 |
| [`SafyPay-1.3.0-neoforge.jar`](v1.3.0/SafyPay-1.3.0-neoforge.jar) | NeoForge (mod) | 1.20.2 a 26.3 |

## Instalação

1. Coloque o arquivo na pasta `plugins` (Paper) ou `mods` (Fabric, Forge, NeoForge) do servidor e ligue o servidor uma vez.
2. Copie a SafyKey que aparece em `plugins/SafyPay/config.yml` (plugin) ou em `config/safypay.properties` (mod).
3. Cole a SafyKey no painel da SafyPay, em Integrações > Minecraft.

Os mods só precisam estar no servidor. Quem joga entra sem instalar nada.

## Conferir o arquivo

Os hashes SHA-256 de cada versão ficam em `v<versão>/SHA256SUMS.txt`:

```
sha256sum -c SHA256SUMS.txt
```

## Suporte

safypaysuporte@gmail.com
