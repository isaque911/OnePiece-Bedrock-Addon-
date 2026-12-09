# One Piece Bedrock Addon

Projeto de addon inspirado no universo de **One Piece** para Minecraft Bedrock Edition. É um projeto de fã, não oficial e sem afiliação com os detentores da franquia.

> **Estado da publicação:** este primeiro commit contém a documentação e o planejamento. A pasta completa BP/RP e o arquivo instalável `.mcaddon` da V3.3 ainda não foram anexados ao repositório.

## Visão geral

A proposta é transformar o addon em uma experiência RPG de exploração e combate, respeitando a identidade das habilidades da obra e mantendo atenção ao desempenho em dispositivos móveis.

### Sistemas já previstos na base V3.3

- **Akuma no Mi:** Gomu Gomu, Mera Mera, Hie Hie e Ope Ope.
- **Haki:** Observação, Armamento e do Rei.
- **Controles:** habilidades da fruta nos slots 1–5, Haki nos slots 6–8 e Log Pose no slot 9.
- **Progressão:** experiência de fruta e habilidades de despertar.
- **Marinha:** perseguição relacionada à recompensa do jogador.
- **Exploração:** pequenas ilhas procedurais próximas de costas e águas rasas.
- **Tesouros:** espadas raras como Wado Ichimonji, Enma e Yoru podem aparecer em tesouros de naufrágios; não são fabricáveis.

## Direção de desenvolvimento

O próximo ciclo prioriza ícones e controles que identifiquem a técnica e a fruta equipadas, em vez de ícones genéricos numerados. Também serão revisados feedback visual, efeitos de impacto, custos, recargas e desempenho mobile.

Raças jogáveis (humanos, homens-peixe, minks, lunarianos e gigantes) estão no planejamento; **não devem ser consideradas implementadas** até aparecerem em uma versão funcional.

Consulte [DESIGN_DIRECTION.md](DESIGN_DIRECTION.md) e [NEXT_STEPS.md](NEXT_STEPS.md).

## Validação conhecida da V3.3

Na preparação local anterior, foram registrados:
- sintaxe dos scripts JavaScript verificada;
- arquivos JSON validados;
- referências de texturas verificadas;
- integridade dos arquivos compactados verificada.

**Não houve teste dentro do Minecraft Bedrock.** Portanto, compatibilidade em jogo, balanceamento real e desempenho em celulares ainda precisam ser confirmados.

## Estrutura esperada

Quando a fonte for anexada, a organização esperada é:

```
OnePieceLite_BP/   # Behavior Pack
OnePieceLite_RP/   # Resource Pack
README.md
CHANGELOG.md
DESIGN_DIRECTION.md
NEXT_STEPS.md
```

## Contribuições

Antes de implementar uma habilidade, preserve sua identidade na obra: conceito, passiva, técnicas, interação com cenário, fraquezas, despertar, custos e recargas devem ser definidos. Prefira efeitos curtos e leves a animações pesadas.

Veja [CONTRIBUTING.md](CONTRIBUTING.md) quando as regras de contribuição forem publicadas.
