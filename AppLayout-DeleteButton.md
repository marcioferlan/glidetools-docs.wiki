### app-layout/delete-button

Permite alterar o texto do botão, bem como o título mensagem e botões da mensagem de confirmação, etc.

**URL base**
```css
@import '//glidetools.ml/app-layout/delete-button'
```

| Propriedade | Valor | Descrição |
| - | :-: | - |
| `buttonLabel` | Texto | Texto do botão Excluir |
| `cancelButtonLabel` | Texto | Texto do botão Cancelar da mensagem de confirmação |
| `confirmButtonLabel` | Texto | Texto do botão Confirmar da mensagem de confirmação |
| `dialogMessage` | Texto | Mensagem de confirmação |
| `dialogTitle` | Texto | Título da mensagem de confirmação |

**Exemplos:**

- Alterar o texto do botão Excluir
```css
@import '//glidetools.ml/app-layout/delete-button?buttonLabel=Excluir Produto'
```

- Alterar mensagem de confirmação
```css
@import '//glidetools.ml/app-layout/delete-button?dialogTitle=Atenção!&dialogMessage=Confirma a exclusão?&cancelButtonLabel=Não&confirmButtonLabel=Sim'
```

**Preview**

<img src="https://storage.googleapis.com/glide-prod.appspot.com/uploads-v2/UlkpyRBF4ALvs9EsY0tY/pub/Sc7S4SE2whc611b1w5uD.gif">
