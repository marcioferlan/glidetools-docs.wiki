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
| [nav-bars](applayout-navbars) | Permite ocultar o menu lateral e a barra de abas na parte inferior do app. |
| [add-screen](applayout-addscreen) | Permite ocultar ou renomear botões, centralizar e mudar o título da tela, etc. |
| [edit-screen](AppLayout-EditScreen) | Permite ocultar ou renomear botões, centralizar e mudar o título da tela, etc. |
| [delete-button](app-layout/delete-button) | Permite alterar o texto do botão, bem como o título mensagem e botões da mensagem de confirmação, etc. |

| App Widgets | Descrição |
| - | - |
| [slideshow](appwidgets-slideshow) | Cria um slideshow com transição automática para o carrossel imagens do Glide. |
