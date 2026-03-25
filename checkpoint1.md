# Explicação das modificações na navegação com Jetpack Compose

## Objetivo geral
As alterações mostradas têm como foco **tornar a navegação entre telas mais dinâmica**, permitindo enviar informações pela rota e exibi-las diretamente nas telas de destino.

Com isso, o projeto passou a demonstrar três cenários importantes do `Navigation Compose`:

1. **envio de parâmetro pela rota**;
2. **envio de parâmetro opcional por query string**;
3. **uso de múltiplos argumentos tipados**.

---

## 1. Alteração da rota da tela de perfil para receber o nome

### Antes
A tela de perfil era acessada por uma rota fixa:

```kotlin
composable(route = "perfil") {
    PerfilScreen(modifier = Modifier.padding(innerPadding), navController)
}
```

Nesse formato, a tela sempre era aberta sem receber nenhum dado dinâmico.

### Depois
A rota passou a receber o nome como argumento:

```kotlin
composable(route = "perfil/{nome}") {
    val nome: String? = it.arguments?.getString("nome", "Usuário Genérico")
    PerfilScreen(modifier = Modifier.padding(innerPadding), navController, nome!!)
}
```

### O que mudou na prática
- a rota deixou de ser fixa;
- agora o valor de `nome` pode ser enviado no momento da navegação;
- a tela de perfil passou a ser reutilizável para diferentes usuários.

### Exemplo de navegação
No `MenuScreen`, o botão foi alterado de:

```kotlin
navController.navigate("perfil")
```

para:

```kotlin
navController.navigate("perfil/Fulano de Tal")
```

Assim, ao abrir a tela, o nome enviado na rota é recuperado e exibido.

---

## 2. Atualização do `PerfilScreen` para receber e mostrar o nome

### Antes
A função recebia apenas `modifier` e `navController`:

```kotlin
fun PerfilScreen(
    modifier: Modifier = Modifier,
    navController: NavController
)
```

E o texto exibido era fixo:

```kotlin
text = "PERFIL"
```

### Depois
A função passou a receber também o parâmetro `nome`:

```kotlin
fun PerfilScreen(
    modifier: Modifier = Modifier,
    navController: NavController,
    nome: String
)
```

E o texto passou a ser dinâmico:

```kotlin
text = "PERFIL $nome"
```

### Resultado
A tela passou a refletir o dado enviado pela navegação, mostrando o nome do usuário selecionado.

---

## 3. Alteração da rota de pedidos para receber um cliente opcional

Além da tela de perfil, a tela de pedidos também foi adaptada para receber informações pela navegação.

### Antes
A rota era fixa:

```kotlin
composable(route = "pedidos") {
    PedidosScreen(modifier = Modifier.padding(innerPadding), navController)
}
```

### Depois
A rota passou a aceitar um parâmetro opcional chamado `cliente`:

```kotlin
composable(
    route = "pedidos?cliente={cliente}",
    arguments = listOf(navArgument("cliente") {
        defaultValue = "Cliente Genérico"
    })
) {
    PedidosScreen(
        modifier = Modifier.padding(innerPadding),
        navController,
        it.arguments?.getString("cliente")
    )
}
```

### O que isso significa
- a tela de pedidos agora pode receber o nome do cliente;
- o parâmetro é opcional;
- caso nenhum valor seja enviado, será usado o valor padrão **"Cliente Genérico"**.

### Exemplo de navegação
No `MenuScreen`, o botão foi alterado de:

```kotlin
navController.navigate("pedidos")
```

para:

```kotlin
navController.navigate("pedidos?cliente=Cliente XPTO")
```

---

## 4. Atualização do `PedidosScreen` para receber e mostrar o cliente

### Antes
A função era assim:

```kotlin
fun PedidosScreen(modifier: Modifier = Modifier, navController: NavController)
```

E o texto era fixo:

```kotlin
text = "PEDIDOS"
```

### Depois
A função passou a receber o cliente:

```kotlin
fun PedidosScreen(
    modifier: Modifier = Modifier,
    navController: NavController,
    cliente: String
)
```

E o texto exibido passou a ser:

```kotlin
text = "PEDIDOS - $cliente"
```

### Resultado
Agora a tela informa para qual cliente os pedidos estão sendo exibidos.

---

## 5. Evolução da tela de perfil para receber também a idade

Depois do primeiro ajuste com o `nome`, a navegação da tela de perfil foi expandida para trabalhar com **dois argumentos**: `nome` e `idade`.

### Nova configuração da rota no `MainActivity`
A rota passou a ser:

```kotlin
composable(
    route = "perfil/{nome}/{idade}",
    arguments = listOf(
        navArgument("nome") { type = NavType.StringType },
        navArgument("idade") { type = NavType.IntType }
    )
) {
    val nome: String? = it.arguments?.getString("nome", "Usuário Genérico")
    val idade: Int? = it.arguments?.getInt("idade", 0)

    PerfilScreen(
        modifier = Modifier.padding(innerPadding),
        navController,
        nome!!,
        idade!!
    )
}
```

### O que foi adicionado
- a rota agora exige dois segmentos dinâmicos;
- foi incluído `NavType` para declarar explicitamente o tipo de cada argumento;
- `nome` é tratado como `String`;
- `idade` é tratada como `Int`.

### Por que isso é importante
Esse ajuste mostra uma navegação mais robusta, porque evita tratar tudo como texto e deixa claro quais tipos cada argumento deve ter.

---

## 6. Atualização do botão do menu para enviar nome e idade

No `MenuScreen`, a navegação passou a enviar os dois valores:

### Antes
```kotlin
navController.navigate("perfil/Fulano de Tal")
```

### Depois
```kotlin
navController.navigate("perfil/Fulano de Tal/27")
```

### Resultado
Ao clicar no botão, a aplicação abre a tela de perfil já preenchida com:
- nome: `Fulano de Tal`
- idade: `27`

---

## 7. Atualização final do `PerfilScreen` para mostrar nome e idade

### Antes
A tela exibia apenas o nome:

```kotlin
fun PerfilScreen(
    modifier: Modifier = Modifier,
    navController: NavController,
    nome: String,
)
```

```kotlin
text = "PERFIL - $nome"
```

### Depois
A função passou a receber também a idade:

```kotlin
fun PerfilScreen(
    modifier: Modifier = Modifier,
    navController: NavController,
    nome: String,
    idade: Int
)
```

E o texto foi atualizado para:

```kotlin
text = "PERFIL - $nome tem $idade anos"
```

### Resultado
A tela de perfil passou a exibir informações mais completas, deixando claro que consegue trabalhar com múltiplos argumentos recebidos pela rota.

---

## Resumo das principais modificações

### `MainActivity.kt`
- rota de `perfil` alterada para receber `nome`;
- depois, rota de `perfil` evoluída para receber `nome` e `idade`;
- rota de `pedidos` alterada para aceitar `cliente` por query string;
- uso de `navArgument` e `NavType` para definir argumentos e tipos.

### `MenuScreen.kt`
- ajuste dos `navigate(...)` para enviar dados pela rota;
- envio de nome para perfil;
- envio de cliente para pedidos;
- envio de nome e idade na versão final do perfil.

### `PerfilScreen.kt`
- inclusão do parâmetro `nome`;
- depois inclusão do parâmetro `idade`;
- atualização do texto exibido para refletir os dados recebidos.

### `PedidosScreen.kt`
- inclusão do parâmetro `cliente`;
- atualização do texto para mostrar o cliente recebido.

---

## Conclusão
As modificações implementadas servem para demonstrar, na prática, como o `Jetpack Compose Navigation` pode trabalhar com rotas dinâmicas.

O projeto evoluiu de uma navegação simples entre telas fixas para uma navegação com:
- **parâmetros obrigatórios na rota** (`perfil/{nome}` e `perfil/{nome}/{idade}`);
- **parâmetros opcionais por query string** (`pedidos?cliente={cliente}`);
- **argumentos tipados**, melhorando a clareza e a segurança da navegação.

Isso torna a aplicação mais flexível, mais reutilizável e mais próxima de cenários reais, em que as telas precisam receber dados específicos durante a navegação.
