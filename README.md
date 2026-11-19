# PI-II-2S-ADS

# Mimo de Sofia

Site institucional e catálogo de produtos para o Ateliê Mimo de Sofia, desenvolvido para apresentar os produtos artesanais, organizar as categorias e facilitar o contato para encomendas.

O projeto conta com uma área administrativa que permite gerenciar os produtos, categorias, imagens e informações exibidas no site.

## Funcionalidades

### Área pública
- Página inicial com carrossel de imagens.
- Exibição dinâmica das categorias.
- Catálogo de produtos organizado por categoria.
- Visualização de imagens dos produtos.
- Seções Sobre Mim e Contato.
- Formulário de encomendas com encaminhamento para o WhatsApp.
- Links para redes sociais.

### Área administrativa
- Autenticação de administrador.
- Cadastro, consulta, edição e exclusão de produtos.
- Gerenciamento de categorias.
- Cadastro e gerenciamento de imagens.
- Configuração das informações gerais do site.
- Atualização do logotipo, carrossel e imagens da página inicial.

## Tecnologias utilizadas

- **HTML5** — estrutura das páginas.
- **CSS3** — estilização e layout responsivo.
- **JavaScript** — interações e visualização de imagens.
- **PHP** — processamento e funcionalidades do sistema.
- **MariaDB** — armazenamento dos dados.
- **PDO** — comunicação entre PHP e banco de dados.

## Instalação e configuração

Para executar o projeto localmente, é necessário ter PHP, Apache e MariaDB ou MySQL instalados. O XAMPP pode ser utilizado para configurar esse ambiente.

1. Clone ou baixe este repositório.
2. Coloque a pasta do projeto no diretório de publicação do servidor local, como `htdocs` no XAMPP.
3. Crie um banco de dados chamado `mimo_de_sofia`.
4. Importe o arquivo `database/mimo_de_sofia.sql` pelo phpMyAdmin.
5. Faça uma cópia de `database.local.alt.php` (se disponível), renomeie para `database.local.php` e informe os dados de conexão do seu ambiente.
6. Inicie o Apache e o MySQL/MariaDB.

Após a configuração, acesse:

- **Site:** `http://localhost/mimo-de-sofia/public/`
- **Painel administrativo:** `http://localhost/mimo-de-sofia/public/admin/`

O acesso administrativo requer uma conta ativa cadastrada na tabela `usuarios`.

## Configuração do banco de dados

O arquivo `database.local.php` contém os dados de conexão específicos de cada ambiente, logo não está publicado no repositório.

O arquivo `.gitignore` está configurado para impedir seu versionamento.

## Demonstração

[https://mimodesofia.great-site.net](https://mimodesofia.great-site.net)

---

Projeto desenvolvido para a Faculdade de Tecnologia de Americana - SP | FATEC.

## Equipe
 
| Integrante | Responsabilidades |
|---|---|
| Gabriel | Estilização das páginas da área administrativa |
| Mayne | Estilização das páginas públicas, atualização no site e textos do site |
| Paulo | Código HTML e PHP das páginas, banco de dados e publicação do site |
| Camila | Código HTML e PHP das páginas, em parceria com Paulo, até trancar a disciplina |
