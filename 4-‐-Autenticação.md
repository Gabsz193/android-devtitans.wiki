## Integrantes
Luiz Gabriel

## Funcionamento
Com a `LoginViewModel` e a `PreferencesViewModel`, conseguimos autenticar o usuário de acordo com o Login e Senha setadas nas configurações.

### PreferencesViewModel
```
fun checkCredentials(login: String, password: String): Boolean{
        return login == preferencesState.login && password == preferencesState.password
}
```

Essa é a função que verifica se o login e senha passados são iguais aos que estão estados nas configurações.

### LoginView

```
Button(onClick = {
                    val login = loginViewModel.loginViewState.login
                    val senha = loginViewModel.loginViewState.senha
                    if(preferencesViewModel.checkCredentials(login, senha)) {
                        navigateToList()
                    } else {
                        Toast.makeText(
                            context,
                            "Login ou senha errados",
                            Toast.LENGTH_SHORT
                        ).show()
                    }
                    loginViewModel.setLogin("")
                    loginViewModel.setSenha("")
                }) {
                    Text("Enviar")
                }
```

Esse é o componente do botão de logar, se a `preferencesViewModel.checkCredentials` for verdadeira, o usuário prossegue para a `ListView`, caso contrário, o Toast é disparado com a mensagem "Login ou senha errados"

## Dificuldades
Uma dificuldade que tivemos foi a respeito da configuração "Preencher login na tela de início", pois, se setado, o estado do TextField login em `LoginView` deve ser o login setado em configurações, então, tivemos que usar uma função que é disparado somente uma vez, ou a cada alteração de uma chave, a `LaunchedEffect`

```
LaunchedEffect(
        preferencesViewModel.preferencesState.login,
        preferencesViewModel.preferencesState.preencher
    ) {
        if (preferencesViewModel.preferencesState.preencher) {
            loginViewModel.setLogin(preferencesViewModel.preferencesState.login)
            loginViewModel.setSenha("")
        } else {
            loginViewModel.setLogin("")
            loginViewModel.setSenha("")
        }
    }
```

Toda vez que `preferencesViewModel.preferencesState.login` ou `preferencesViewModel.preferencesState.preencher` é mudado, o login é setado para o login em `preferencesViewModel` se o estado de "preencher" é verdadeiro, caso ao contrário, o estado do login e senha são resetados.