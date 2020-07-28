### app-layout/side-menu
Permite definir uma imagem de fundo para o cabeçalho do menu lateral e ocultar as opções do menu.

**URL base**
```css
@import '//glidetools.ml/app-layout/side-menu'
```

| Propriedade | Valor | Descrição |
| - | :-: | - |
| `headerImage` | URL | Endereço da imagem de fundo do cabeçalho do menu lateral |
| `headerHeight` | Número | Altura do cabeçalho do menu lateral |
| `hideItems` | Texto | Posição dos itens do menu que deseja ocultar (separados por vírgula) |
| `hideSignIn` | N/A | Esconde o botão de 'Logar' e o ícone do usuário anônimo |

**Exemplos:**

- Oculta o botão de 'Logar' e o item de menu na posição 2.
```css
@import '//glidetools.ml/app-layout/side-menu?hideSignIn&hideItems=2';
```

- Define a altura e uma imagem de fundo para o cabeçalho do menu lateral
```css
@import '//glidetools.ml/app-layout/side-menu?headerHeight=200&headerImage=https://lh5.googleusercontent.com/proxy/ra5lbkGB5wIOwqqe8V3IwCwN7yFX1hVeBOkTAoCfu3ovfV5qpRcBhEHTOJHSE_bO61xQ8A';
```

- Oculta o menu lateral e a barra de abas
```css
@import '//glidetools.ml/app-layout/nav-bars?hideMenu&hideTabs'
```

**Preview**

Não disponível ainda
