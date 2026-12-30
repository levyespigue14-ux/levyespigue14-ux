<p align="center">
  <img src="assets/banner.gif" width="100%" alt="João Levy, desenvolvedor full stack. Pixel art de um samurai diante do pôr do sol." />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/joao-levy-4008521b2"><img src="https://img.shields.io/badge/LinkedIn-c9472c?style=for-the-badge&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:levy.espigue14@gmail.com"><img src="https://img.shields.io/badge/E--mail-c9472c?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail" /></a>
  <a href="https://levylly.netlify.app"><img src="https://img.shields.io/badge/Portf%C3%B3lio-c9472c?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfólio" /></a>
  <a href="https://instagram.com/levy.lly"><img src="https://img.shields.io/badge/Instagram-c9472c?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
</p>

## Sobre mim

Sou o **João Levy**, desenvolvedor full stack em Teresina, no Piauí. Trabalho com **Java e Python** no back-end e gosto da parte que ninguém vê: o que acontece quando o pagamento cai, quando duas pessoas compram a mesma peça ou quando a mensagem chega duas vezes.

Desde abril de 2026 atendo clientes como freelancer, com sites, sistemas e robôs de atendimento com IA. Curso Análise e Desenvolvimento de Sistemas na UNIASSELVI e sou técnico em enfermagem.

**Estou aberto a vagas remotas de desenvolvedor júnior.**

> **In English:** Full stack developer from Brazil working with Java, Spring Boot, Python and FastAPI. Freelancer since 2026, building systems and AI assistants for real clients. Open to remote junior roles.

## Projetos

<p align="center">
  <a href="https://github.com/levyespigue14-ux/levylly-pedidos"><img src="assets/card-pedidos.svg" width="410" alt="Levylly Pedidos: back-end de pedidos em Java e Spring Boot que não vende a mesma peça duas vezes" /></a>
  <a href="https://mrbotbrasil.com.br"><img src="assets/card-mrbot.svg" width="410" alt="Robô da Mr Bot: atendimento com IA no WhatsApp, com áudio e agendamento" /></a>
  <a href="https://github.com/levyespigue14-ux/levylly-leads"><img src="assets/card-leads.svg" width="410" alt="Levylly Leads: API em Python e FastAPI que dá nota para cada lead" /></a>
  <a href="https://nutrirafaelcarvalho.com.br"><img src="assets/card-nutri.svg" width="410" alt="Sistema para nutricionista: site, painel e área do paciente" /></a>
  <a href="https://github.com/levyespigue14-ux/api-leads"><img src="assets/card-api-leads.svg" width="410" alt="API de Leads: funil de clientes em Java 21 e Spring Boot 3" /></a>
  <a href="https://github.com/levyespigue14-ux/marin"><img src="assets/card-marin.svg" width="410" alt="Marin: assistente de voz com IA local, em Python" /></a>
  <a href="https://github.com/levyespigue14-ux/shopee-deals-bot"><img src="assets/card-ofertas.svg" width="410" alt="Bot de ofertas da Shopee no Telegram" /></a>
  <a href="https://github.com/levyespigue14-ux/robo-videos"><img src="assets/card-videos.svg" width="410" alt="Robô que monta vídeos curtos com roteiro de IA" /></a>
</p>

<details>
<summary><b>Levylly Pedidos: como ele evita vender e cobrar duas vezes</b></summary>
<br>

- **Estoque:** um único `UPDATE` confere e baixa a quantidade. O teste repete 50 vezes a disputa pela última peça.
- **Outbox:** o pedido e o aviso são gravados na mesma transação, então nenhum pedido se perde se a fila cair.
- **Pagamento:** o pedido é travado antes da cobrança, e repetir a mensagem não cobra de novo.
- **Falha:** depois de 3 tentativas, o sistema consulta se já houve cobrança antes de cancelar.
- **Prova:** quebrei cada proteção de propósito e registrei no README qual teste reprovou.

O pagamento é simulado. [Ver o projeto](https://github.com/levyespigue14-ux/levylly-pedidos)
</details>

<details>
<summary><b>Robô da Mr Bot: atendimento com IA para clientes reais</b></summary>
<br>

- Entende texto e áudio, inclusive de quem escreve abreviado.
- Agenda, remarca e cancela, e confirma com a pessoa antes de marcar.
- Manda lembrete com os botões Confirmar, Remarcar e Cancelar.
- Passa a conversa para uma pessoa da equipe quando precisa.

Feito com n8n, PostgreSQL e a API oficial do WhatsApp. Código privado. [Ver o site](https://mrbotbrasil.com.br)
</details>

<details>
<summary><b>Sistema para nutricionista: site, painel e área do paciente</b></summary>
<br>

- O paciente acompanha o plano alimentar e troca alimentos dentro das opções aprovadas.
- Cada profissional vê só os próprios pacientes, e a secretária não vê dados clínicos.
- As regras de acesso ficam no banco (Row Level Security) e têm testes próprios.

Código privado. [Ver no ar](https://nutrirafaelcarvalho.com.br)
</details>

<details>
<summary><b>Levylly Leads: como a nota é calculada</b></summary>
<br>

| Critério | Pontos |
|---|---|
| Avaliação no Google | até 30 |
| Popularidade | até 25 |
| Ainda não tem site | 20 |
| Tem WhatsApp | 15 |
| Tem Instagram | 10 |

A API devolve os pontos separados, para dar para explicar cada nota. [Ver o projeto](https://github.com/levyespigue14-ux/levylly-leads)
</details>

<details>
<summary><b>Marin: veja funcionando</b></summary>
<br>
<p align="center"><a href="https://github.com/levyespigue14-ux/marin"><img src="https://raw.githubusercontent.com/levyespigue14-ux/marin/main/docs/demo.gif" width="600" alt="Marin ouvindo um comando e respondendo" /></a></p>
</details>

## Tecnologias

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,python,fastapi,flask,django,postgres,mysql,sqlite&theme=dark" alt="Java, Spring, Python, FastAPI, Flask, Django, PostgreSQL, MySQL e SQLite" /><br>
  <img src="https://skillicons.dev/icons?i=rabbitmq,docker,git,githubactions,linux,supabase,html,css,js&theme=dark" alt="RabbitMQ, Docker, Git, GitHub Actions, Linux, Supabase, HTML, CSS e JavaScript" />
</p>

<p align="center">
  <img src="assets/painel-radar.svg" width="410" alt="Radar de linguagens: Python e Java na frente" />
  <img src="assets/painel-linguagens.svg" width="410" alt="Python 74,1%, Java 19,7%, HTML 3,9%, Batch 2,0% e SQL 0,4%" />
  <img src="assets/numeros-1.svg" width="410" alt="56 testes automatizados e 3 projetos com CI" />
  <img src="assets/numeros-2.svg" width="410" alt="6 projetos públicos e 2 sistemas de clientes" />
</p>

## Vamos conversar

Procura alguém para o time ou quer tirar um sistema do papel? Me chame no [LinkedIn](https://www.linkedin.com/in/joao-levy-4008521b2) ou em [levy.espigue14@gmail.com](mailto:levy.espigue14@gmail.com).

<p align="center">
  <img src="assets/caminho.gif" width="100%" alt="O kanji 道, que significa caminho, cortado por uma katana em pixel art" />
</p>
<p align="center"><sub>道 (michi): caminho</sub></p>
