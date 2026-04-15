# meu-painel-trader

Painel administrativo do AppTrader Pro, construído com Firebase Authentication e Realtime Database.

## Configuração

1. Copie o arquivo de configuração do Firebase:
   ```bash
   cp firebaseConfig.example.js firebaseConfig.js
   ```
2. Edite `firebaseConfig.js` com as credenciais do seu projeto Firebase.
3. **Nunca** faça commit de `firebaseConfig.js` — ele está no `.gitignore`.

## Controle de Acesso

Somente usuários cadastrados no nó `admins` do Realtime Database podem acessar o painel.

Para conceder acesso de administrador, adicione a seguinte entrada no seu banco:

```
admins/
  <USER_UID>: true
```

## Regras de Segurança Recomendadas (Realtime Database)

```json
{
  "rules": {
    "admins": {
      ".read": false,
      ".write": false
    },
    "Usuarios": {
      ".read": "root.child('admins').child(auth.uid).val() === true",
      ".write": "root.child('admins').child(auth.uid).val() === true"
    }
  }
}
```
