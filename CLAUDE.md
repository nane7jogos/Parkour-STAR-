# Regras dos jogos da Nane7jogos (ler antes de mexer)

Todos os jogos ficam no mesmo endereço (nane7jogos.github.io). Por isso eles dividem o
mesmo armazenamento no celular. Para um jogo nunca atrapalhar o outro:

1. **Cada jogo na sua pasta ou no seu repositório.** O manifesto do jogo usa
   `start_url` e `scope` = `"./"`. O jogo da raiz (Quick Duel) usa `scope` = `"./index.html"`.
2. **Service worker só do próprio jogo.**
   - O nome do cache começa com o prefixo do jogo.
   - No `activate`, apagar **só** os caches com o próprio prefixo.
   - O service worker da raiz só cuida dos arquivos da raiz, nunca das subpastas.
3. **Saves com nome próprio.**
   - Toda chave do localStorage começa com o prefixo do jogo.
   - Nunca usar `localStorage.clear()`.
   - Nunca apagar chaves nem caches de outro jogo.
4. **Atualizar nunca pode exigir desinstalar.**
   - Os arquivos do jogo são buscados na rede primeiro.
   - Um save antigo é sempre convertido para o formato novo, nunca apagado.
   - O progresso das jogadoras não pode se perder.
5. **Prefixos em uso:**

   | Jogo | Saves | Cache |
   |---|---|---|
   | Quick Duel (raiz) | `qgd-` (perfis Jogo/Teste: `qgd-prof-`; a chave antiga `qgp-` só é convertida) | `qgd-` |
   | SeteCraft | `setecraft`, `ilhaCfg`, `ilhaLenhador3d` | `setecraft-` |
   | Parkour STAR | `pulapula3d` | `parkourstar-` (cópia antiga em /parkour: `pulapula-`) |
   | Vida na Cidade RP (repositório próprio) | `vidaCidadeRP`, `vidaCidadeRPon`, `vidaCidadeRPId`, `vidaCidadeRPSala`, `vidaCidadeRPBk`, `vidaCidadeRPBkT`, `vcrpCfg` | `vidacidaderp-` |
   | Racha Nitro (pasta /rachanitro/) | `rachanitro-` (`rachanitro-save`, `rachanitro-bk`, `rachanitro-bkT`; o save antigo `rachaNitro` é só lido) | `rachanitro-` |
   | Parkour Geométrico (pasta /parkourgeometrico/ do site) | `parkourgeometrico-` (`parkourgeometrico-save`, `parkourgeometrico-bk`, `parkourgeometrico-bkT`; IndexedDB `parkourgeometrico-musica`) | `parkourgeometrico-` |

   Um jogo novo ganha um prefixo novo, que entra nesta tabela.
6. **Ao desinstalar um app do celular, nunca marcar "apagar dados".** Isso apagaria o
   progresso de todos os jogos ao mesmo tempo.
7. **O `id` do manifesto é único por jogo e começa com `/`.** O `id` é lido a partir da raiz
   do site, então `"./"` vira `https://nane7jogos.github.io/` em TODOS os jogos e o Chrome
   confunde os apps. Use o caminho do jogo, como `"/setecraft/"` ou `"/rachanitro/"`. (Quick Duel: `./index.html`
   = `/index.html`; a cópia antiga em /parkour e o Parkour STAR ainda usam `"./"`.)
8. **Antes de mexer em qualquer jogo, ler o CLAUDE.md do repositório dele e seguir as regras.**
   Parkour STAR e Vida na Cidade RP têm repositório próprio, cada um com o seu CLAUDE.md.
9. **Para criar jogo novo ou resolver problema de instalação, ler o `NOVO-JOGO.md`** (https://github.com/nane7jogos/nane7jogos.github.io/blob/main/NOVO-JOGO.md). Ele traz o passo a passo, o diagnóstico na ordem certa e o registro de erros já resolvidos.

10. **Skills dos jogos:** ficam em `.claude/skills/` do repositório do site (https://github.com/nane7jogos/nane7jogos.github.io/tree/main/.claude/skills): `nane7jogos-jogos` (cuidar dos jogos) e `fabrica-de-jogos` (criar jogo novo). Ler antes de criar ou mudar um jogo.

## Específico do Parkour STAR (este repositório)

- Site: https://nane7jogos.github.io/Parkour-STAR-/
- O manifesto (`manifest.json`) ainda usa `"id": "./"` (igual ao que o Vida na Cidade RP usava antes). Funciona e não mistura saves nem caches, mas o ideal é trocar para `"/Parkour-STAR-/"`. Só trocar com a combinação da Marilane: quem já tem o app instalado continua com o id antigo e só pega o novo ao desinstalar (sem marcar "apagar dados") e instalar de novo.
- Save: `pulapula3d`; cópia na nuvem: `pulapula3dBk` e `pulapula3dBkT`, caminho `rooms/salvo-pk-<código>/b.json`. Cache: `parkourstar-` (hoje `parkourstar-v10`; subir o número ao mudar o `sw.js`).
