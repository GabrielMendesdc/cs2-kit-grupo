# cs2-kit-grupo

Config compartilhada do grupo para o Counter-Strike 2: autoexec com binds liberadas, config de treino de granada e as lineups que a gente usa.

Tudo aqui é comando de console. Nada altera arquivo do jogo e nenhuma bind faz mais de uma ação de movimento ou tiro, então vale no Premier e na GamersClub.

## O que tem

| Arquivo | Para que serve |
|---|---|
| `cfg/autoexec.cfg` | base do grupo: som, radar, binds de compra e utilidade |
| `cfg/pessoal.exemplo.cfg` | modelo para a sua sensibilidade e mira |
| `cfg/treino.cfg` | treino de granada em servidor próprio (munição infinita, trajetória, repetir granada) |
| `lineups/` | uma tabela por mapa com as granadas do grupo |

## Instalação (Windows)

1. Abra a pasta de configs do CS2. Na instalação padrão da Steam é:
   ```
   C:\Program Files (x86)\Steam\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg
   ```
   Se o jogo estiver em outro disco: Steam > botão direito no CS2 > Gerenciar > Ver arquivos locais, depois `game\csgo\cfg`.
2. Copie para lá os três arquivos de `cfg/`. Se você já tem um `autoexec.cfg`, renomeie o seu antes (por exemplo `autoexec_antigo.cfg`).
3. Renomeie `pessoal.exemplo.cfg` para `pessoal.cfg` e coloque a sua sensibilidade.
4. Na Steam: botão direito no CS2 > Propriedades > Opções de inicialização, adicione:
   ```
   +exec autoexec.cfg
   ```
5. Abra o jogo e olhe o console: deve aparecer `autoexec do grupo carregado`.

Para atualizar quando alguém mudar algo: baixe de novo e copie o `autoexec.cfg` e o `treino.cfg` por cima. O seu `pessoal.cfg` não muda.

## Binds

| Tecla | O que faz |
|---|---|
| rodinha para baixo | pula (o espaço continua pulando) |
| numpad 1 | smoke |
| numpad 2 | flash |
| numpad 3 | HE |
| numpad 4 | molotov (TR) ou incendiária (CT) |
| numpad 5 | colete + capacete |
| numpad 6 | kit de desarme |
| N | radar perto/longe |
| K | volume baixo/normal |

Jump throw não precisa de bind: o CS2 já acerta pulando e soltando a granada na mesma hora.

No treino (`exec treino`): **F5** repete a última granada, **F6** liga o noclip e **F7** limpa smoke e fogo.

## O que NÃO colocar aqui

Para ninguém tomar kick ou ban:

- bind que faz várias ações de movimento ou tiro de uma vez (a Valve tira da partida)
- Snap Tap ou função parecida do teclado
- script, macro ou programa externo que aperta tecla por você
- qualquer arquivo que substitua textura, som ou modelo do jogo

## Como contribuir

Mudou alguma bind ou achou uma lineup boa? Abra um pull request ou mande para quem cuida do repositório. Lineups novas entram na tabela do mapa em `lineups/`.

## Licença

MIT. Veja [LICENSE](LICENSE).
