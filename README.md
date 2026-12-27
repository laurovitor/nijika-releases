# Nijika

Assistente gratuito em português para **League of Legends** no Windows. A Nijika acompanha a seleção de campeões, avisa sobre os objetivos por voz e reúne os resultados das partidas em que esteve com você.

## Baixar o Nijika v0.6.5

Para Windows 10 ou 11 de 64 bits com League of Legends instalado. Escolha uma opção.

| Download | Como instalar |
| --- | --- |
| **[Instalador para Windows](https://github.com/laurovitor/nijika-releases/releases/download/v0.6.5/Nijika-v0.6.5-Setup.exe)** | Abra o instalador e escolha a pasta e os atalhos. |
| **[ZIP portátil](https://github.com/laurovitor/nijika-releases/releases/download/v0.6.5/Nijika-v0.6.5-win64.zip)** | Extraia o ZIP e abra `Nijika.exe`. |

Na primeira abertura, o Nijika baixa a voz automaticamente. São cerca de 367 MB. Depois, ela funciona sem internet.

A partir da **v0.6.2**, o Nijika verifica as atualizações ao abrir. Se houver uma nova versão, escolha **Atualizar agora** ou **Usar versão atual**. Se preferir esperar, ele perguntará de novo na próxima abertura. Quem usa a v0.6.1 precisa baixar esta atualização manualmente uma vez.

![Tela de Jogadores aguardando a partida](imagens/partida-ao-vivo.png)

## Da seleção ao fim da partida

- **Escolhas e Banimentos** usam primeiro a lista da rota e depois a geral. Sem campeões nas duas listas, você decide no jogo.
- **Runas** permite preparar páginas para os campeões das suas listas. Você pode bloquear runas nas sugestões da IA e conferir a proposta antes de aplicar.
- Em **Runas → Feitiços**, escolha D e F por campeão e rota. Uma rota sem dupla própria usa a de Geral. Para aplicar ao confirmar o campeão, ative **Aplicar meus feitiços** em **Configurações → Geral**.
- **Configurações → Geral** reúne a escolha automática, o banimento, a aplicação das runas e dos feitiços e o aceite de partida. Ajuste os tempos ao lado de cada ação.
- **Jogadores** busca o histórico dos cinco adversários e mostra as sequências disponíveis durante o carregamento.
- **Partida ao vivo** exibe o placar e compara as rotas automaticamente quando o jogo começa.
- Em **Configurações → IA**, ative **Lista de compras** para ver as sugestões na tela. Quando a Nijika reconhece uma peça comprada, mantém o item **Em construção** no topo e recalcula quanto falta.
- **Configurações → Voz** permite ajustar o áudio e escolher se você quer ouvir o resumo dos adversários, os objetivos e os abates em sequência. As brincadeiras ficam para os momentos de vantagem. Se você tiver cinco mortes a mais que abates ou o time ficar 12 abates atrás, as falas automáticas param até o fim da partida.
- **Estatísticas** abre o relatório da última partida acompanhada. A análise é local e dispensa consultas de IA.

![Editor de runas por campeão e rota](imagens/runas.png)

## Como usar no OBS

1. Em **Configurações → OBS**, ative **Mostrar a Nijika no OBS** e clique em **Copiar link**. Guarde o endereço só para você.
2. No OBS, adicione uma fonte **Navegador**, cole o link e defina **416 × 491**. A personagem aparece com fundo transparente.
3. Se o OBS já captura a voz pelo áudio do computador, desative **Enviar a voz pela fonte** para evitar eco. Confira o resultado em **Testar voz e animação**.

## Antes de usar

As automações e a IA começam desligadas. Você escolhe o que ativar. A compatibilidade com o cliente e com o Vanguard pode mudar. Consulte as [regras da Riot](https://developer.riotgames.com/docs/lol) e os [termos de uso do Nijika](TERMOS.md).

O uso é pessoal e não comercial. Este repositório distribui o aplicativo pronto. O código-fonte é privado.

## Créditos

Projeto independente de fãs que utiliza recursos da Riot Games sob a política [Legal Jibber Jabber](https://www.riotgames.com/en/legal). A Riot Games não patrocina nem endossa o Nijika. O aplicativo não representa as opiniões da Riot Games ou das equipes responsáveis por suas propriedades. Riot Games, League of Legends e as marcas associadas pertencem à Riot Games, Inc.

[Nijika Ijichi](https://bocchi.rocks/omnibus/character/nijika.html), de *Bocchi the Rock!*, obra original de Aki Hamazi, é uma referência visual. Os direitos permanecem com seus titulares. O projeto não tem vínculo com a autora, a editora ou a produção.
