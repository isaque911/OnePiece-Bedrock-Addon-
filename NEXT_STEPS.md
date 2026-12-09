# Próximas etapas

## Etapa 0 — concluir publicação da V3.3
- [ ] Anexar a fonte completa BP/RP.
- [ ] Anexar o instalador `.mcaddon`.
- [ ] Confirmar que os arquivos do GitHub correspondem ao pacote validado.
- [ ] Não declarar teste in-game: ainda não realizado.

## Etapa 1 — ícones contextuais por fruta
1. Inspecionar como `fruits.js` equipa os itens `op:skill_1` a `op:skill_5`.
2. Inspecionar `hotbar.js` e a preservação de itens no inventário.
3. Definir IDs de itens específicos por fruta e slot (ou alternativa compatível com Bedrock) sem quebrar a barra 1–9.
4. Mapear cada técnica a um ícone que represente a ação, não apenas o número da habilidade.
5. Testar troca de fruta, morte/respawn e inventário cheio para evitar perda/duplicação.
6. Revalidar manifests, JSON, texturas e scripts.

## Etapa 2 — feedback de combate
- Revisar cada técnica para wind-up curto, efeito e impacto.
- Diferenciar efeitos de fogo, gelo, elasticidade e ROOM.
- Conferir cooldowns, energia, alcance, hitbox e resistência a spam.
- Manter efeitos leves para celulares.

## Etapa 3 — balanceamento e consistência
- Revisar progressão de frutas e despertar.
- Conferir interação entre Haki e Logia.
- Conferir recompensas e perseguição da Marinha.
- Revisar frequência de tesouros raros e geração de ilhas.

## Etapa 4 — raças jogáveis
Só iniciar após os sistemas centrais estarem estáveis. Implementar uma raça por vez, com vantagens, fraquezas e testes próprios.

## Critério de conclusão por etapa
Uma etapa só passa para concluída quando:
- implementação existe no BP/RP;
- validações estáticas passam;
- comportamento foi testado dentro do Minecraft Bedrock;
- documentação e changelog foram atualizados.
