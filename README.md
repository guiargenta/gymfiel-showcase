# GymFiel

Sistema de gestão para academias de pequeno porte e personal trainers, que avisa quais alunos estão se afastando antes de cancelarem.

🔗 **No ar:** https://gymfiel.com.br (teste grátis de 14 dias)
📌 O código é privado. Este repositório documenta o produto e as decisões técnicas.

![Página do GymFiel para academias, com um exemplo de aluno em risco alto e os motivos](docs/pagina-academia.jpg)

## Do TCC ao produto

Nasceu como meu Projeto Final em Análise e Desenvolvimento de Sistemas na Unisinos (com o nome Gestão Academia), entregue em novembro de 2026. Projetei e desenvolvi sozinho, do banco de dados ao deploy.

- **Usabilidade:** quatro profissionais da área (gestores e instrutores) concluíram as cinco tarefas propostas sem ajuda, e a nota média no questionário SUS foi **97,5 de 100**. A amostra é pequena e eu mesmo conduzi as sessões, então leio o número como um bom indício, não como prova.
- **Risco de abandono:** numa simulação com 30 alunos fictícios, o sistema classificou 29 no nível esperado, incluindo todos os de risco alto.

Depois da entrega, virou produto: vários clientes no mesmo sistema, edição para personal trainer, agenda, cobrança mensal, fichas de treino e área do aluno.

## O que faz

- **Risco de abandono** de 0 a 100, com os motivos de cada aluno e mensagem pronta para o WhatsApp
- **Duas edições:** academia (check-in e equipe) e personal trainer (agenda e mensalidade)
- **Planos, matrículas e cobranças**, com lista de inadimplentes e relatório financeiro
- **Agenda** com horários fixos que viram sessões, sem conflito de horário
- **Fichas de treino**, anamnese com PAR-Q e avaliação física com fotos de antes e depois
- **Área do aluno no celular:** treino, evolução, pagamentos, medalhas, ranking e check-in por QR Code
- **Perfis de acesso** montados pelo dono da academia

## Arquitetura

```mermaid
flowchart LR
  U[Navegador / celular] -->|HTTPS| C
  subgraph VM[Oracle Cloud · Docker Compose]
    C[Caddy<br/>HTTPS e front React] -->|/api| A[API Spring Boot]
    A --> D[(PostgreSQL)]
    A --> F[(Fotos em volume)]
  end
```

O Caddy entrega o front já compilado e repassa `/api` para a API, que não fica exposta na internet. Cada pull request passa pelo GitHub Actions (busca de segredos, testes da API, checagem de tipos e build do front) antes de entrar na `main`.

## Stack

| Camada | Tecnologias |
|---|---|
| API | Java 25, Spring Boot 4, Spring Security (JWT), Spring Data JPA, MapStruct |
| Banco | PostgreSQL 18, Flyway |
| Front | React 19, TypeScript, Vite, Mantine |
| Testes | JUnit 5, Mockito, Testcontainers, JaCoCo |
| Infra | Docker, Caddy, Oracle Cloud, GitHub Actions |

## Qualidade

A API tem mais de mil testes automatizados, que cobrem cerca de 96% das linhas. As regras de negócio são testadas com JUnit e Mockito. O que só um banco real comprova, como as migrations e o isolamento entre clientes, roda num PostgreSQL de verdade com Testcontainers. O front ainda não tem testes automatizados: passa por checagem de tipos, lint e conferência no navegador.

## Decisões técnicas

### 1. Risco de abandono por regras, não por aprendizado de máquina
Não havia histórico de cancelamentos para treinar um modelo, e o instrutor precisa saber o motivo do alerta. Na academia, a pontuação soma quatro fatores: dias sem treinar (40), queda de frequência (30), piora nas medidas (20) e pagamento em atraso (10). Os pesos foram escolhidos para que nenhum fator sozinho leve alguém ao risco alto. Para o personal trainer, que não tem check-in, o cálculo usa as sessões da agenda.

### 2. A situação da matrícula é calculada, não gravada
O banco guarda as datas, e o sistema calcula na consulta se a matrícula está agendada, ativa ou vencida. Se a situação fosse gravada, uma rotina teria que atualizar tudo todos os dias, e uma falha nela mostraria informação errada na tela.

### 3. O preço contratado fica guardado na matrícula
Ao matricular, o valor do plano é copiado para a matrícula. Se o plano mudar de preço depois, quem já contratou mantém o valor combinado, e o histórico financeiro continua certo.

### 4. Cada academia só vê os próprios dados
Todos os clientes usam o mesmo banco, e cada registro guarda a conta a que pertence. O Hibernate acrescenta esse filtro às consultas automaticamente, com base em quem está logado, então o isolamento não depende de eu lembrar dele em cada consulta. A exceção é o SQL escrito à mão, que não passa pelo filtro automático e precisa de cuidado próprio. Um banco por cliente isolaria mais, mas custaria mais e daria mais trabalho para atualizar.

## Telas

Todos os alunos e valores são fictícios.

**Risco de abandono:** quem pode estar saindo, por quê, e o contato pelo WhatsApp

![Tela de risco de abandono, com a pontuação e os motivos de cada aluno](docs/risco-abandono.jpg)

**Painel:** o que precisa de atenção no dia

![Painel com vencimentos, atrasos e alunos em risco alto](docs/painel.jpg)

**Relatório financeiro:** o que entrou e o que falta receber

![Relatório financeiro com o recebido por mês](docs/relatorio-financeiro.jpg)

**Área do aluno no celular:** sequência de semanas e medalhas

<img src="docs/aluno-conquistas.jpg" alt="Tela de conquistas do aluno no celular" width="280">

## Contato

[LinkedIn](https://www.linkedin.com/in/guilhermeargenta/) · [Portfólio](https://guiargenta.github.io)
