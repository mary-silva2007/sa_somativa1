# SA Somativa - Aplicativo de Registro de Ponto

## Descrição do Projeto
O **SA Somativa** é um aplicativo Flutter desenvolvido para registro de ponto de funcionários, utilizando **Firebase Authentication**, **Cloud Firestore** e **geolocalização**. O app garante que os registros sejam feitos apenas dentro de uma área autorizada. Principais funcionalidades:

- Registro seguro de entrada e saída com confirmação de senha.
- Verificação de proximidade geográfica ao local de trabalho (limite de 100 metros).
- Histórico de pontos em tempo real.
- Cadastro e autenticação de usuários via email e senha.
- Interface simples e responsiva seguindo Material Design.

---

## Funcionalidades Técnicas Implementadas

| Funcionalidade                | Descrição                                                                                  |
|-------------------------------|--------------------------------------------------------------------------------------------|
| **Autenticação de Usuário**   | `AuthWidget` monitora o estado do usuário via `FirebaseAuth` e direciona para telas corretas. |
| **Login e Registro**          | Telas `LoginView` e `RegistroView` permitem criar contas e autenticar usuários.           |
| **Registro de Ponto**         | `PontoView` registra entradas e saídas com validação de localização e confirmação de senha. |
| **Histórico de Pontos**       | `HistoricoView` exibe registros do usuário em tempo real usando `StreamBuilder`.          |
| **Validação Geográfica**      | Calcula a distância até o ponto de trabalho e impede registros fora do limite.            |
| **Segurança**                 | Reautenticação antes de registrar ponto garante identidade do usuário.                     |

---

## APIs e Integrações Externas

1. **Firebase**
   - Firebase Authentication: autenticação via email e senha.
   - Cloud Firestore: armazenamento de registros de ponto.
   - Firebase Core: inicialização do Firebase na aplicação.

2. **Geolocalização**
   - Geolocator: obtém posição atual do usuário e calcula distância.

3. **Internacionalização de Data**
   - Intl: formata datas e horários no histórico de pontos.

---

## Desafios Encontrados e Soluções

- **Autenticação e Reautenticação**
  - *Desafio:* Garantir registro apenas pelo usuário dono da conta.
  - *Solução:* `_confirmarSenha()` solicita a senha antes de registrar ponto.

- **Permissões de Localização**
  - *Desafio:* Usuário pode negar permissão de GPS.
  - *Solução:* Uso de `Geolocator.checkPermission()` e feedback via `SnackBar`.

- **Controle de Entrada e Saída**
  - *Desafio:* Evitar múltiplos registros consecutivos do mesmo tipo.
  - *Solução:* `_ultimoTipo` controla botões dinamicamente.

- **Atualização em Tempo Real**
  - *Desafio:* Mostrar histórico sem refresh manual.
  - *Solução:* `StreamBuilder` ligado à coleção `pontos` do Firestore.

---

## Como Rodar o Aplicativo Localmente

1. **Pré-requisitos**
   - Flutter instalado
   - Android Studio ou VSCode com Flutter Plugin
   - Conta Firebase ativa

2. **Clone o projeto**
   ```bash
   git clone <URL_DO_REPOSITORIO>
   cd sa_somativa

3. **Configure Firebase**
    (veja abaixo).

4. **Instale as dependências**
   ```bash
   flutter pub get

5. **Execute o aplicativo**
   ```bash
   flutter run

---

## Configuração do Firebase

1. Crie um projeto no [Firebase Console].
2. Adicione um app Android.
3. Copie o arquivo para o diretório correspondente do seu projeto.
4. Configure `firebase_options.dart` usando o comando:

   ```bash
   flutterfire configure
   ```
5. Habilite **Email/Password** em Authentication > Sign-in methods.
6. Crie uma coleção no Firestore chamada `pontos`.

---

## Configuração de Permissões de Localização

No `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

---

## Observações Finais

* O app não permite registro de ponto duplicado do mesmo tipo.
* Distância máxima permitida do ponto de trabalho: **100 metros**.
* Todos os dados são armazenados de forma segura no Firebase.
* Pode ser facilmente expandido para incluir mapas, relatórios e integração com APIs externas de geolocalização.
