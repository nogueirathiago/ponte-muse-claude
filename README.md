# Ponte Muse → Claude

Você faz um pedido só, no Muse. Ele pesquisa e grava um arquivo no seu Mac. A ponte percebe o arquivo e chama o Claude, que entrega pronto. O Claude não pesquisa nada, então gasta muito menos do seu limite.

## Precisa de

- Um Mac, com o aplicativo do [Muse](https://muse.ai) instalado.
- O [Claude Code](https://claude.com/claude-code) instalado e com a sua conta conectada.

## Como usar

1. Abra o Terminal, cole esta linha e aperte Enter. Deixe a janela aberta:

```bash
curl -fsSO https://raw.githubusercontent.com/nogueirathiago/ponte-muse-claude/main/ponte.sh && bash ponte.sh
```

2. Faça o pedido no Muse, com o arquivo e a linha "Pedido" no fim:

```text
Pesquisa 8 opções de air fryer de uns 5 litros à venda hoje em lojas brasileiras. Quero modelo, litros, potência, loja, preço e o endereço completo de cada link.

Grava tudo num arquivo chamado "Pesquisa air fryer.md", dentro da pasta Muse nos Documentos deste Mac. Na primeira linha do arquivo, escreve exatamente isto:
Pedido: monta uma planilha com modelo, litros, potência, loja, preço e link, do melhor custo-benefício pro pior, e me diz qual você compraria e por quê.
```

O resultado aparece em `Documentos/Muse/Prontos`, junto com um "Recado" do Claude: o que ele fez e o que achou de errado na pesquisa.

Para outra coisa, troque a pesquisa, o nome do arquivo e o que vem depois de `Pedido:`.

## Bom saber

- Arquivo sem a linha `Pedido:` é ignorado. Cada arquivo roda uma vez; se ele mudar, roda de novo.
- O Claude chamado pela ponte só consegue gravar arquivo na pasta `Prontos`. Ele não acessa a internet nem o terminal.
- O Mac pode perguntar se o Terminal e o Muse podem usar a pasta Documentos. A ponte não precisa de Acesso Total ao Disco.
- O Muse erra. Confira preço, conta e regra antes de usar.
- Para parar, aperte Control + C ou feche a janela. Para ligar de novo, abra o Terminal e escreva `bash ponte.sh`.

Projeto independente, sem ligação com a Meta nem com a Anthropic.
