# Formulário de cadastro simples - Newsletter e Eventos

Projeto pratico de **HTML5** e **CSS3** focado na criação de formulários semânticos, acessibilidade com rótulos  associados, validação básica nativa 
e estilização de campos de entrada e botão. 

# Sobre o projeto

Esse projeto foi desenvolvido como parte de percurso pratico de front-end para consolidar o uso de tags de formularios em HTML e propriedades essenciais de CSS.
A pagina apresenta um formulário de inscrição pra newsletter e eventos, com campos de texto, e-mail, escolha de turno e aceite de termos.

# Funcionalidades e destaques técnicos

- **Formulário semântico e acessível:** uso de `<form>`, `<label>` conectado via atributo `for`/`id`, `<input>` (`text`, `email`, `radio`, `checkbox`) e `<button>`.
- **Validação nativa:** uso do atributo `required` nos campos obrigatórios e `type="email"` para validar o formato do endereço de e-mail.
- **Agrupamento de opções:** botões de rádio com o mesmo atributo `name` (`turno`) garantindo apenas uma seleção por vez.
- **Estilização moderna de inputs:** aplicação de `box-sizing: border-box`, bordas arredondadas, espaçamento confortável e estados interativos (`:focus` nos campos e `:hover` no botão de envio).

## Estrutura de arquivos

```text
formulario-cadastro/
├── index.html
├── style.css
└── README.md

