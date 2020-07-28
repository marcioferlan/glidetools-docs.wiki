# Glide Tools
```html
</> Extend your Glide apps!
```

## Apresentação

O projeto GlideTools tem por objetivo estender as funcionalidades do Glide oferecendo recursos não disponíveis ainda na versão atual.

## Serviços

Os serviços podem ser adicionados ao app por meio de um componente Rich Text, selecionando a opção Custom e seguem uma mesma estrutura básica:

```html
<span style="display:none"/>
<style>
  @import '//glidetools.ml/nome-do-servico/nome-do-recurso?propriedade1=valor1&propriedade2=valor2';
</style>
```

## Serviços disponíveis

| App Layout | Descrição |
| - | - |
| [nav-bars](AppLayout-NavBars) | Permite ocultar o menu lateral e a barra de abas na parte inferior do app. |
| [side-menu](AppLayout-SideMenu) | Permite adicionar uma imagem de fundo no cabeçalho do menu lateral e ocultar itens do menu. |
| [add-screen](AppLayout-AddScreen) | Permite ocultar ou renomear botões, centralizar e mudar o título da tela, etc. |
| [edit-screen](AppLayout-EditScreen) | Permite ocultar ou renomear botões, centralizar e mudar o título da tela, etc. |
| [delete-button](AppLayout-DeleteButton) | Permite alterar o texto do botão, bem como o título mensagem e botões da mensagem de confirmação, etc. |

| App Widgets | Descrição |
| - | - |
| [slideshow](AppWidgets-Slideshow) | Cria um slideshow com transição automática de slides a partir de um carrossel de imagens do Glide. |
