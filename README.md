# Agenda da Praça do Bairro Peixoto

Protótipo de uma agenda comunitária para reunir e divulgar atividades realizadas na Praça do Bairro Peixoto, em Copacabana, Rio de Janeiro.

**Demonstração:** [abrir o site publicado](https://agenda-praca-bairro-peixoto.determinedborage1.chatgpt.site)

## Contexto

A proposta parte de uma necessidade local: moradores encontram atividades de esporte, cultura e convivência na praça, mas não têm um lugar único para consultar a programação. O projeto explora como uma página simples pode organizar essas informações e facilitar a comunicação com a comunidade.

Este é um projeto acadêmico de extensão e um protótipo inicial. A página não representa oficialmente a praça nem uma associação comunitária.

## O que a página apresenta

- Atividades comunitárias organizadas por categoria, com imagens ilustrativas.
- Agenda demonstrativa com horários entre 09h e 17h.
- Busca de atividades sem exigir acentos, combinada com os filtros por categoria.
- Formulário de proposta com verificação dos horários e prévia local, sem envio no modo demonstração.
- Prévia visual de uma área de comentários para usuários cadastrados.
- Layout responsivo para celular e computador.

## Tecnologias

- HTML5
- CSS3
- JavaScript
- Sem frameworks ou dependências externas

## Executar localmente

1. Baixe ou clone este repositório.
2. Abra `index.html` em um navegador.

A página é estática; não é necessário instalar pacotes nem iniciar um servidor.

### Verificação manual

1. Busque `criancas` sem cedilha: as atividades que mencionam crianças devem aparecer. Selecione **Esporte** para refinar os resultados.
2. Busque algo inexistente e confira o aviso de nenhum resultado. Limpe a busca para voltar a ver as atividades da categoria selecionada.
3. Preencha o formulário apenas com dados fictícios. Use início e fim iguais e confira o erro; depois corrija o horário. Em modo demonstração, a proposta aparece na página, sem iniciar nenhum envio.

## Escopo e limitações atuais

- A lista de atividades foi montada a partir de informações iniciais sobre a praça e precisa ser validada com as pessoas responsáveis.
- Os horários de futsal e pintura são propostas de organização, não horários oficialmente confirmados.
- A referência a Juliana Alencar como responsável pela pintura também precisa de confirmação antes de divulgação oficial.
- Por padrão, `administratorEmail` está vazio em `index.html`: é possível revisar uma prévia com dados fictícios, sem abrir o e-mail e sem salvar respostas.
- Se houver um endereço administrativo autorizado, preencha `administratorEmail`. Com isso, o formulário usa `mailto:` para abrir um rascunho no aplicativo de e-mail da pessoa, que ainda precisa revisar e enviar.
- Cadastro, autenticação e publicação de comentários ainda não estão integrados. A área de comentários é apenas uma prévia visual.

Essas limitações são mantidas explícitas para não apresentar informações propostas como se fossem confirmações da comunidade.

## Próximas etapas

1. Validar atividades, responsáveis e horários com a comunidade.
2. Revisar o conteúdo e as imagens com as pessoas responsáveis.
3. Se o projeto avançar, implementar envio e armazenamento de propostas com proteção de dados.
4. Integrar autenticação, moderação e comentários com controles de segurança.
5. Fazer testes de acessibilidade e usabilidade com moradores.

## Estrutura

```
.
├── README.md
└── index.html
```

## Finalidade acadêmica

O protótipo demonstra a aplicação de conceitos de levantamento de necessidades, organização de conteúdo, interface web e planejamento incremental em uma proposta de extensão voltada à divulgação de atividades comunitárias.

## Project summary (English)

A static community calendar prototype for activities at Praça do Bairro Peixoto in Copacabana, Rio de Janeiro. Built with plain HTML, CSS, and JavaScript. It demonstrates activity discovery, a proposed schedule, and a contact form concept. Activity details and proposed times still require validation; form submission, authentication, and comments are not backed by a server.

---

Projeto desenvolvido por Pedro Arantes para Projeto de Extensão I — Engenharia de Software.
