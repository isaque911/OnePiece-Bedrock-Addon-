# Direção de design

## Princípios

1. Fidelidade à identidade das técnicas conhecidas de One Piece; não inventar frutas, espadas, raças ou transformações para preencher conteúdo.
2. Cada fruta deve ter identidade mecânica própria.
3. Interface legível no celular, sem depender de menus radiais ou animações pesadas.
4. Toda mecânica planejada deve ser identificada como planejada até existir e ser testada no addon.

## Frutas

### Gomu Gomu
- Fantasia: corpo elástico, ataques de alcance e sequências de golpes.
- Técnicas de referência: Pistol, Whip, Gatling, Bazooka e técnicas canônicas posteriores quando adequadas à progressão.
- Feedback: braço esticando, trilha curta de movimento e reação de impacto.

### Mera Mera
- Fantasia: manipulação de fogo.
- Técnicas devem comunicar chamas, projéteis, colunas de fogo e queimadura; não apenas dano genérico.
- Interação ambiental e Logia devem ter regras e contrajogo claros.

### Hie Hie
- Fantasia: criação e manipulação de gelo.
- Técnicas podem criar armas/lanças de gelo, congelar inimigos e água e erguer estruturas defensivas.
- Armas temporárias precisam de duração, custo e remoção definidos.

### Ope Ope
- Fantasia: manipulação espacial dentro do ROOM.
- Teleporte e cortes espaciais precisam de limites, custo, alcance e feedback visual próprios.

## Haki

Manter os três tipos conhecidos: Observação, Armamento e do Rei. A progressão de referência da V3.3 usa marcos de combate e pontos de treinamento; os três podem ser ativados juntos após domínio completo. Não criar subtipos sem decisão explícita.

## Interface e ícones

- Slots 1–5 representam técnicas da fruta; 6–8, Haki; 9, Log Pose.
- Evitar ícones numéricos genéricos como identidade visual final.
- O objetivo é que cada slot comunique a técnica: punho elástico, chicote de braço, espada de gelo, chama, ROOM etc.
- Ícones devem ser legíveis em tamanho pequeno, com silhueta clara e contraste.
- Preferir ícones dedicados por fruta e técnica. A arquitetura precisa garantir que trocar a fruta atualize os itens/ícones sem duplicação ou perda de itens do jogador.

## Desempenho mobile

- Efeitos curtos, partículas moderadas e sons objetivos.
- Evitar loops por tick desnecessários e entidades auxiliares persistentes.
- Testar em dispositivo móvel real antes de declarar desempenho aprovado.

## Raças planejadas (não implementadas)

- Humanos: sem vantagem extrema; versatilidade.
- Homens-peixe: mobilidade aquática e vantagem subaquática, com contrapesos.
- Minks: agilidade e eletricidade; Sulong exige condição e duração limitadas.
- Lunarianos: chama/defesa com custo ou condição clara.
- Gigantes: alcance e força com limitações de mobilidade/tamanho.

Nenhuma dessas raças deve ser anunciada como funcional antes da implementação e teste.

## Limites do mundo

O escopo de geração é de pequenas ilhas procedurais perto de costas/águas rasas, não um mapa completo de One Piece nem continentes inteiros.

## Testes obrigatórios

- Validar JSON e sintaxe JS.
- Conferir todos os identificadores e caminhos de textura.
- Testar troca de fruta, morte/respawn, entrada/saída do mundo e inventário cheio.
- Testar habilidades, custos, recargas, Haki, Log Pose e perseguição da Marinha dentro do Bedrock.
- Registrar versão do Bedrock e resultados de teste.
