### app-widgets/slideshow

Cria um slideshow com transição automática a partir de um carrossel de imagens do Glide.

**URL base**
```css
@import '//glidetools.ml/app-widgets/slideshow/:index'
```

| Propriedade | Valor | Descrição |
| - | :-: | - |
| `index` | Número | (Obrigatório) Índice da posição na tela do carrossel de imagens a ser utilizado como slideshow |
| `slides` | Número | (Obrigatório) Quantidade de imagens existentes no carrossel |
| `interval` | Número | (Obrigatório) Intervalo em segundos para a transição dos slides |

**Exemplos:**

- Criar slideshow a partir do 1º carrossel existente na tela, com 3 slides e intervalo de 5 segundos para transição
```css
@import '//glidetools.ml/app-widgets/slideshow/1?slides=3&interval=5'
```

- Criar slideshow a partir do 3º carrossel existente na tela, com 7 slides e intervalo de 4 segundos para transição
```css
@import '//glidetools.ml/app-widgets/slideshow/3?slides=3&interval=4'
```

**Preview**

[[https://github.com/marcioferlan/glidetools-docs/blob/master/assets/AppWidgets-Slideshow.gif|alt=slideshow]]
