# ATIVADOR AUTOMÁTICO — construir ≠ ativar

**O setor da Colmeia que garante que nada fique "pronto" mas parado:
ele varre os sistemas, reativa o que caiu por bug e completa o que
nasceu sem mecanismo de ativação — sem ninguém precisar cobrar.**

## O erro que criou o setor

Em 28/12/2026, um sistema novo da casa foi construído de manhã — e o
trabalho do mesmo dia saiu **sem aplicá-lo**. O dono teve que cobrar
pessoalmente: "toda vez eu tenho que ficar te pedindo pra ativar as
coisas". A lição virou lei na casa:

> **Sistema construído sem ativação = construção inacabada.**

E virou um setor: se a ativação depende de cobrança, ela vai falhar
de novo. Então ela virou máquina.

## Como funciona

Um job permanente (na Colmeia, a cada 6 horas) que, a cada rodada:

1. **Varre jobs e sistemas da casa** — o que devia estar ativo e não
   está, o que parou de rodar, o que nasceu sem cadência.
2. **Cruza com o registro de comandos e com as ordens expressas de
   desligamento** — é esse cruzamento que separa "caiu por bug" de
   "o dono mandou desligar".
3. **Reativa o que caiu por bug/erro** — job que morreu, sistema que
   parou, cadência que se perdeu: religa e registra a reativação com
   a causa provável.
4. **Detecta construção sem mecanismo de ativação** e **cria o
   mecanismo mínimo** — job, cadência ou fluxo no caminho real de
   uso — pra ela nascer ativa de verdade.
5. **Registra tudo num log** — rodada, achado, ação, prova.

## As travas do próprio Ativador (inquebráveis)

- **Nunca religa o que o dono desligou por ordem expressa.** Desligado
  por ele = fica desligado até ordem nova dele. O registro de
  desligamentos é consultado **antes** de qualquer reativação.
- **Nunca religa item congelado/protegido.**
- **Nunca executa gasto, exclusão ou envio externo.** Quando o item
  pendente exige uma dessas três coisas, o Ativador só **nomeia** o
  item e deixa registrado pra mão do dono.
- **Na dúvida, não religa.** Entre "caiu por bug" e "foi desligado",
  sem certeza ele registra a dúvida e nomeia. Religar por engano o
  que o dono desligou é pior do que deixar cair.
- **Só avisa em dois casos:** reativação importante (sistema grande
  que tinha caído) ou item nomeado que precisa da mão do dono.
  Rodada limpa = silêncio, só o log.

## Como montar o seu

1. Liste tudo que o seu sistema tem que devia estar rodando, com a
   cadência esperada de cada coisa.
2. Mantenha um **registro de desligamentos intencionais** — sem ele,
   nenhum ativador é seguro.
3. Rode a varredura numa cadência curta o bastante pra queda não
   virar prejuízo.
4. Dê ao ativador poder de religar o pequeno e só **nomear** o que
   envolve gasto, exclusão ou envio externo.
5. Log de tudo: ativador sem registro é só mais um sistema pra
   cobrar.

---

*Ativador Automático — Sistema Colmeia, criado em 28/12/2026. É o
braço executante da trava "construído sem ativação = inacabado".*
