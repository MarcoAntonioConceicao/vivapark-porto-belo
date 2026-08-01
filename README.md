# Viva Park Porto Belo — Site institucional e painel administrativo

Site institucional do **Viva Park Porto Belo**, o bairro planejado da Vokkan no litoral de Santa Catarina, desenvolvido durante minha atuação na **Quax Websites**.

🔗 **Site no ar:** [vivaparkportobelo.com.br](https://vivaparkportobelo.com.br)

![Home do Viva Park Porto Belo](docs/home.png)

---

## Sobre o projeto

O Viva Park é um bairro planejado em Porto Belo/SC, com empreendimentos residenciais, loteamentos, área comercial e mais de 70 mil m² de área verde. O site é a porta de entrada comercial do projeto: apresenta os empreendimentos, a região e o conceito do bairro, e converte o visitante em lead qualificado para o time de vendas.

O desafio não era só construir o site público. Era entregar um sistema que a equipe de marketing conseguisse operar sozinha — publicando lançamentos, acompanhando os contatos recebidos e medindo o resultado sem depender de desenvolvedor a cada ajuste.

## O que foi entregue

**Site público**
- Home com banners, vídeo institucional e seções de características do bairro
- Catálogo de empreendimentos com página individual, galeria e ficha técnica
- Página da região, institucional, blog e oportunidades
- Área de trabalhe conosco com listagem de vagas e cadastro de candidatos
- Formulários de contato e de interesse por empreendimento
- Link de WhatsApp contextual: a mensagem é montada conforme a página e o empreendimento que o visitante está vendo

**Painel administrativo**
- Gestão de empreendimentos, características, galeria, depoimentos e consultores
- Blog com categorias, banners e popup promocional
- Módulo de **leads**, com origem identificada por formulário e exportação
- Newsletter, vagas e candidatos
- Controle de páginas e metadados de SEO — a equipe cria rotas novas e ajusta título e descrição sem deploy
- Usuários com permissão por módulo
- **Dashboard integrado ao Google Analytics**, exibindo as métricas do site dentro do próprio painel

## Arquitetura

Arquitetura MVC em PHP construída sob medida:

```
Requisição
   → Front controller (URL amigável + sanitização de entrada)
      → Roteamento orientado a dados (permalink → controller)
         → Controller (regras + consulta)
            → Model (camada de dados)
               → View (template + seções reutilizáveis)
```

O roteamento é resolvido em banco: cada página cadastrada carrega seu permalink, seu controller e seus metadados de SEO. Criar uma página nova é uma operação de painel, não de deploy.

## Destaques técnicos

| Área | Implementação |
|---|---|
| **Analytics** | Integração com a Google Analytics Data API, com property e janela de dias configuráveis pelo painel |
| **Leads** | Captura unificada dos formulários do site, com origem, listagem e exportação |
| **E-mails** | Template HTML próprio com identidade da marca e logo embutida na mensagem, garantindo exibição mesmo em clientes que bloqueiam imagem externa; versão em texto puro para acessibilidade |
| **Performance** | Imagens em WebP com fallback, carregamento sob demanda, minificação e enfileiramento controlado de CSS/JS |
| **SEO** | Sitemap e robots dinâmicos, metadados por página gerenciados pelo painel, marcação semântica |
| **Segurança** | Sanitização de entrada e saída, proteção CSRF, rate limiting nos formulários e headers HTTP de segurança |
| **Infra** | Migração de hospedagem e implantação de domínio próprio, incluindo migração do banco de produção |

## Stack

`PHP` · `MySQL` · `JavaScript` · `jQuery` · `Sass/SCSS` · `Apache` · `Composer` · `Google Analytics Data API` · `Git`

---

## Sobre o código-fonte

Este repositório é um **case study**. O código não é público porque o projeto pertence ao cliente e o sistema está em produção — publicar o fonte de um site ativo, incluindo seu painel administrativo, exporia a aplicação sem benefício para ninguém.

Se você é recrutador ou tech lead e quiser conversar sobre as decisões técnicas, detalhes de implementação ou ver trechos específicos, é só me chamar.

---

## English summary

Corporate website and admin panel for **Viva Park Porto Belo**, Vokkan's master-planned neighborhood on the coast of Santa Catarina, Brazil. Built with a custom PHP MVC architecture and MySQL, the project delivers a public marketing site plus an admin panel where the client's team manages developments, galleries, blog and job openings, tracks incoming leads with source attribution, and views Google Analytics metrics without leaving the system. Routing is data-driven, so new pages and SEO metadata are created from the panel with no deployment. Source code remains private: the project belongs to the client and the system is live in production.

---

**Marco Antônio da Conceição**
[LinkedIn](https://www.linkedin.com/in/marcoantonioconceicao/) · [GitHub](https://github.com/MarcoAntonioConceicao)
