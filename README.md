# SafyPay para servidores de jogo

Plugin, mods e resource oficiais da [SafyPay](https://safypay.store). Eles entregam no servidor o que o jogador comprou na loja, logo depois que o pagamento é confirmado.

- [Minecraft](#minecraft): plugin Paper e mods Fabric, Forge e NeoForge.
- [FiveM (GTA RP)](#fivem-gta-rp): resource em Lua para QBCore, QBox, ESX e vRP.

## Minecraft

O jeito mais fácil de baixar é pelo painel da SafyPay, em **Configurações > Integrações > Minecraft > Baixar plugin ou mod**. Lá você escolhe a plataforma e a versão do jogo, e o painel indica o arquivo certo.

### Versão atual: 1.3.0

| Arquivo | Plataforma | Minecraft |
| --- | --- | --- |
| [`SafyPay-1.3.0.jar`](v1.3.0/SafyPay-1.3.0.jar) | Paper e Purpur (plugin, com loja no jogo via `/loja`) | 1.20 a 26.3 |
| [`SafyPay-1.3.0-fabric.jar`](v1.3.0/SafyPay-1.3.0-fabric.jar) | Fabric (mod, precisa do Fabric API) | 1.20 a 26.3 |
| [`SafyPay-1.3.0-forge.jar`](v1.3.0/SafyPay-1.3.0-forge.jar) | Forge (mod) | 1.20 a 26.3, menos 1.20.5 e 1.21.2 |
| [`SafyPay-1.3.0-neoforge.jar`](v1.3.0/SafyPay-1.3.0-neoforge.jar) | NeoForge (mod) | 1.20.2 a 26.3 |

### Instalação

1. Coloque o arquivo na pasta `plugins` (Paper) ou `mods` (Fabric, Forge, NeoForge) do servidor e ligue o servidor uma vez.
2. Copie a SafyKey que aparece em `plugins/SafyPay/config.yml` (plugin) ou em `config/safypay.properties` (mod).
3. Cole a SafyKey no painel da SafyPay, em Integrações > Minecraft.

Os mods só precisam estar no servidor. Quem joga entra sem instalar nada.

## FiveM (GTA RP)

O jeito mais fácil de baixar é pelo painel da SafyPay, em **Configurações > Integrações > FiveM > Baixar resource (.zip)**.

### Versão atual: 1.0.0

| Arquivo | Frameworks |
| --- | --- |
| [`safypay-fivem-1.0.0.zip`](fivem/v1.0.0/safypay-fivem-1.0.0.zip) | QBCore, QBox, ESX e vRP (detecta sozinho), ou só comandos no console |

### Instalação

1. Descompacte e coloque a pasta `safypay` em `resources` do servidor.
2. No painel da SafyPay, em Integrações > FiveM, clique em **Gerar chave**.
3. Cole as duas linhas no `server.cfg`, depois do framework e do `oxmysql`:

   ```cfg
   set safypay_key "sfv_..."
   ensure safypay
   ```

4. Reinicie o servidor. O jogador vê o ID dele com `/meuid` e recebe as compras ao entrar ou com `/resgatar`.

O passo a passo completo está na [documentação](https://safypay.store/documentacao/#fivem).

## Conferir o arquivo

Os hashes SHA-256 de cada versão ficam em `v<versão>/SHA256SUMS.txt` (Minecraft) e `fivem/v<versão>/SHA256SUMS.txt` (FiveM):

```
sha256sum -c SHA256SUMS.txt
```

## Suporte

safypaysuporte@gmail.com
