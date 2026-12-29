<div align="center">

# Edson Belchior

**Desenvolvimento web e marketing digital**

Natal/RN, Brasil

[WhatsApp](https://wa.me/5584921700587) · [E-mail](mailto:contato@edsonbelchior.com.br) · [GitHub](https://github.com/edsonbelchior)

</div>

## Sobre mim

Sou desenvolvedor web e profissional de marketing freelancer em Natal/RN e também atuo na área de TI. Hoje estou estudando Python, Django ORM e SQL e me aprofundando em defesa cibernética e em inteligência artificial (IA). No dia a dia, crio sites institucionais, catálogos integrados a sistemas de gestão, aplicações web e campanhas de e-mail marketing.

Nos meus projetos, combino desenvolvimento com uma visão de marketing: a interface precisa apresentar bem o negócio, facilitar o contato com a empresa e ser encontrada nos buscadores. Também dedico atenção à segurança, ao desempenho e à experiência no celular.

Este repositório é uma vitrine do meu trabalho. Por respeito à confidencialidade dos clientes, o código-fonte dos projetos não é publicado aqui.

## Estudando agora

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django">
  <img src="https://img.shields.io/badge/SQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL">
</p>

As tecnologias usadas em cada trabalho estão na stack de cada projeto, logo abaixo.

## Habilidades

- **Web:** interfaces responsivas, geração de páginas estáticas e renderização no servidor, acessibilidade e SEO técnico.
- **Segurança e qualidade:** controle de acesso, Row Level Security, cabeçalhos de segurança e testes automatizados.
- **Marketing:** e-mail marketing, WordPress com Elementor Pro, SEO local e fluxos de atendimento pelo WhatsApp.

## Projetos

| Projeto | Tipo | Status |
| --- | --- | --- |
| [Pioneira Brasil](#pioneira-brasil) | Site institucional | [No ar](https://www.pioneirabrasil.com.br) |
| [WPF Vinhos](#wpf-vinhos) | Site vitrine com catálogo integrado | Em desenvolvimento |
| [Sistema Financeiro](#sistema-financeiro) | Aplicação web · projeto próprio | Publicado, com acesso restrito |
| [E-mail marketing para WPF Vinhos](#e-mail-marketing-para-wpf-vinhos) | Campanhas semanais | Recorrente |

---

## Pioneira Brasil

**Site institucional · [Acessar o site](https://www.pioneirabrasil.com.br)**

Site da Pioneira Brasil, empresa de Curitiba/PR especializada em limpeza de vidros e vitrines, limpeza de fachadas de lojas e remoção de adesivos, películas e cola.

![Página inicial do site da Pioneira Brasil no desktop](images/pioneira/home-desktop.webp)

**O desafio:** apresentar três serviços distintos a quem procura a empresa em Curitiba e região metropolitana, mantendo um caminho simples para pedir orçamento.

**A solução:** um site responsivo com uma página dedicada a cada serviço, informações sobre a área de atendimento e solicitações de orçamento direcionadas ao WhatsApp.

**Stack:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, ESLint e Vercel.

**Destaques técnicos**

- **SEO técnico e local:** títulos, descrições, URLs canônicas e Open Graph por página; sitemap, robots.txt e dados estruturados Schema.org para negócio local, serviços e perguntas frequentes.
- **Migração de URLs:** redirecionamentos permanentes das rotas antigas para as páginas correspondentes.
- **Desempenho:** páginas públicas pré-renderizadas estaticamente (SSG), imagens responsivas em AVIF e WebP com `next/image` e fontes hospedadas no próprio site.
- **Segurança:** Content-Security-Policy, HSTS e outros cabeçalhos de proteção, além de validação e sanitização dos campos do formulário.
- **Privacidade e acessibilidade:** o formulário monta a mensagem no navegador e não armazena os dados do visitante no site. Os erros de preenchimento usam atributos ARIA e levam o foco ao primeiro campo inválido.
- **Qualidade:** verificação de tipos, lint e uma suíte automatizada para conferir rotas, SEO, segurança e o fluxo de orçamento.

<table>
  <tr>
    <td width="72%" align="center" valign="top">
      <img src="images/pioneira/servicos-desktop.webp" alt="Seção de serviços da Pioneira Brasil no desktop" width="100%"><br>
      <sub>Seção de serviços no desktop</sub>
    </td>
    <td width="28%" align="center" valign="top">
      <img src="images/pioneira/home-mobile.webp" alt="Página inicial da Pioneira Brasil no celular" width="230"><br>
      <sub>Página inicial no celular</sub>
    </td>
  </tr>
</table>

---

## WPF Vinhos

**Site vitrine · Em desenvolvimento**

Novo site da WPF Vinhos, revendedora de vinhos em Natal/RN. O projeto apresenta os produtos da loja e permite que o cliente monte o pedido e finalize o pedido pelo WhatsApp.

> As imagens abaixo são mockups do novo site. Podem apresentar diferenças em relação à versão final.

![Mockup da página inicial da WPF Vinhos no desktop](images/wpf-vinhos/mockup-home-desktop.webp)

**O desafio:** organizar um catálogo de vinhos com preços e estoque que mudam com frequência, ajudando o cliente a escolher um rótulo e fazer o pedido sem depender de atendimento para consultar cada item.

**A solução:** um catálogo integrado ao Bling, com busca e filtros por tipo de vinho, país, uva e faixa de preço, uma seção de mais vendidos e um carrinho que envia o pedido ao WhatsApp.

**Stack do projeto:** Next.js 16 (App Router), React, TypeScript, Tailwind CSS 4, Bling API v3 e Vercel.

**Destaques técnicos**

- **Integração no servidor:** consulta do catálogo, dos preços e do estoque pela Bling API v3 somente no lado do servidor, sem expor credenciais ao navegador.
- **Mais Vendidos da Semana:** ranking baseado nas vendas reais registradas no Bling.
- **Carrinho com finalização pelo WhatsApp:** seleção de produtos e quantidades, cálculo do total e envio do resumo do pedido para a loja.
- **Design responsivo:** navegação adaptada para desktop e celular, seguindo a identidade visual da marca.

<table>
  <tr>
    <td width="72%" align="center" valign="top">
      <img src="images/wpf-vinhos/mockup-catalogo-desktop.webp" alt="Mockup do catálogo da WPF Vinhos com filtros" width="100%"><br>
      <sub>Mockup do catálogo</sub>
    </td>
    <td width="28%" align="center" valign="top">
      <img src="images/wpf-vinhos/mockup-home-mobile.webp" alt="Mockup da página inicial da WPF Vinhos no celular" width="230"><br>
      <sub>Mockup da versão mobile</sub>
    </td>
  </tr>
</table>

<br>

![Mockup da página de produto e do carrinho da WPF Vinhos](images/wpf-vinhos/mockup-produto-carrinho.webp)

<p align="center"><sub>Mockup da página de produto e do carrinho</sub></p>

---

## Sistema Financeiro

**Projeto próprio · Acesso restrito**

Aplicação web para organizar finanças pessoais (PF) e empresariais (PJ), com a opção de compartilhar despesas e acertos entre um casal. O projeto começou como uma ferramenta local e evoluiu para uma aplicação multiusuário na nuvem.

**O desafio:** reunir contas, recebimentos, carteiras e cartões de crédito em um só lugar, separando as finanças pessoais das empresariais e mantendo privados os dados que não devem ser compartilhados.

**A solução:** perfis PF e PJ separados, transferências entre eles e um módulo de casal que funciona por convite. Cada participante acompanha as despesas compartilhadas e os acertos, enquanto suas finanças individuais continuam privadas.

**Stack:** JavaScript, HTML5, CSS3, Vite, Supabase (Auth e PostgreSQL), Puppeteer e Vercel.

**Destaques técnicos**

- **Isolamento de dados no banco:** Row Level Security em todas as tabelas, incluindo políticas restritivas, e chaves estrangeiras compostas para preservar a relação entre registros do mesmo usuário.
- **Aprovação de contas:** novas contas só acessam a aplicação depois da aprovação de um administrador. O bloqueio é aplicado no banco de dados.
- **Controle de sessão:** encerramento após 30 minutos de inatividade ou 12 horas desde o login, com sincronização da saída entre abas e limpeza dos dados locais.
- **Proteção no navegador:** Content-Security-Policy restritiva, bloqueio de exibição em iframes e cabeçalhos que impedem o armazenamento em cache de páginas protegidas.
- **Consistência financeira:** valores armazenados em centavos inteiros, controle de parcelas e faturas, migrações versionadas e exportação e importação de backups em JSON.
- **Uso sem conexão:** as alterações feitas durante uma queda de internet ficam armazenadas e são reenviadas quando a conexão volta.
- **Testes:** testes de isolamento entre usuários, testes de ponta a ponta no navegador e testes de segurança. Na verificação de dezembro de 2026, 51 testes foram aprovados e o `npm audit` não encontrou vulnerabilidades.

![Painel do Sistema Financeiro com saldo total, contas a pagar, recebimentos, cartões, resumo do mês e despesas por categoria](images/financeiro/painel-desktop.webp)

<p align="center"><sub>Painel principal (perfil pessoal): saldo total, contas a pagar e a receber, uso dos cartões, resumo do mês, despesas por categoria e saldo de cada carteira.</sub></p>

<table>
  <tr>
    <td width="72%" align="center" valign="top">
      <img src="images/financeiro/contas-a-pagar-desktop.webp" alt="Lista de contas a pagar do mês com status, vencimento e valor" width="100%"><br>
      <sub>Contas a pagar: lançamentos do mês com vencimento, categoria, forma de pagamento e status (paga, a vencer, vencida), incluindo faturas de cartão.</sub>
    </td>
    <td width="28%" align="center" valign="top">
      <img src="images/financeiro/painel-mobile.webp" alt="Painel do Sistema Financeiro no celular" width="230"><br>
      <sub>Painel no celular</sub>
    </td>
  </tr>
</table>

<br>

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="images/financeiro/perfis-pf-pj-desktop.webp" alt="Seletor de perfis com Pessoa física e Empresa Demo ME" width="100%"><br>
      <sub>Perfis PF e PJ: troca rápida entre as finanças pessoais e as da empresa, cada uma com seus próprios dados.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="images/financeiro/painel-pj-desktop.webp" alt="Painel do perfil PJ com recebimentos de clientes" width="100%"><br>
      <sub>Painel do perfil PJ: recebimentos de clientes, impostos, fornecedores e despesas da empresa, separados do perfil pessoal.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="images/financeiro/casal-desktop.webp" alt="Módulo Casal com saldo líquido e divisão de despesas" width="100%"><br>
      <sub>Módulo Casal: despesas compartilhadas, divisão entre os dois e saldo de acerto de quem deve para quem.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="images/financeiro/ajustes-admin-desktop.webp" alt="Ajustes com painel de administração e aprovação de contas" width="100%"><br>
      <sub>Ajustes: dados da conta, backup em JSON, perfis PF e PJ e o painel do administrador para aprovar, recusar ou revogar o acesso de novas contas.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="images/financeiro/login.webp" alt="Tela de login do Sistema Financeiro" width="60%"><br>
  <sub>Tela de login, com acesso liberado somente após aprovação do administrador.</sub>
</p>

<p align="center"><sub>Prints com dados fictícios.</sub></p>

---

## E-mail marketing para WPF Vinhos

**Campanhas semanais · Recorrente**

Criação e desenvolvimento de campanhas semanais de e-mail para a WPF Vinhos, incluindo ofertas e newsletters com a identidade visual da marca.

**O desafio:** produzir e-mails visualmente consistentes, com produtos e preços conferidos, que funcionem em diferentes clientes de e-mail e em telas de tamanhos variados.

**A solução:** templates HTML responsivos, imagens hospedadas no Cloudinary e conferência dos produtos e preços no Bling antes do envio. Depois da aprovação de cada campanha, o disparo é agendado pela API da Locaweb.

**Stack:** HTML5, CSS inline, Cloudinary, Bling API v3 e API da Locaweb.

**Destaques técnicos**

- Layout em tabelas, com estilos inline e media queries, para manter a compatibilidade entre clientes de e-mail.
- Ajustes específicos para Outlook e para o modo escuro.
- Imagens de produtos padronizadas e entregues pelo Cloudinary.
- Agendamento dos disparos via API, condicionado à aprovação prévia da campanha.

<p align="center">
  <img src="images/wpf-email-marketing/campanha-natal.webp" alt="Prévia da campanha de Natal da WPF Vinhos" width="400">
  &nbsp;
  <img src="images/wpf-email-marketing/campanha-dezembro.webp" alt="Prévia da campanha de fim de ano da WPF Vinhos" width="400">
</p>

<p align="center"><sub>Trechos de duas campanhas semanais</sub></p>

---

## Contato

Para conversar sobre oportunidades de trabalho ou projetos de desenvolvimento web e marketing:

- **WhatsApp:** [Conversar pelo WhatsApp](https://wa.me/5584921700587)
- **E-mail:** [contato@edsonbelchior.com.br](mailto:contato@edsonbelchior.com.br)
- **GitHub:** [@edsonbelchior](https://github.com/edsonbelchior)
