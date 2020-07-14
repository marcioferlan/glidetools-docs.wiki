### app-widgets/slideshow

Cria um slideshow com transição automática a partir de um carrossel de imagens do Glide.

**URL base**
```css
@import '//glidetools.ml/app-widgets/slideshow/:index'
```

| Propriedade | Valor | Descrição |
| - | :-: | - |
| `index` | Número | (Opcional, valor padrão: 1) Índice do carrossel de imagens a ser utilizado como slideshow |
| `slides` | Número | (Obrigatório) Quantidade de imagens existentes no carrossel |
| `interval` | Número | (Obrigatório) Intervalo em segundos para a transição dos slides |

**Exemplos:**

- Criar slideshow a partir do 1º carrossel existente na tela, com 3 slides e intervalo de 5 segundos para transição
```css
@import '//glidetools.ml/app-widgets/slideshow?slides=3&interval=5'
```
**Observação**: Note que o parâmetro `index` foi omitido pois o seu valor padrão, que é `1`, já corresponde ao índice desejado.

- Criar slideshow a partir do 3º carrossel existente na tela, com 7 slides e intervalo de 4 segundos para transição
```css
@import '//glidetools.ml/app-widgets/slideshow/3?slides=3&interval=4'
```
**Observação**: Note que dessa vez o parâmetro `index` foi informado para corresponder ao índice desejado.

**Preview**

<img src="https://storage.googleapis.com/glide-prod.appspot.com/uploads-v2/UlkpyRBF4ALvs9EsY0tY/pub/Sc7S4SE2whc611b1w5uD.gif">
