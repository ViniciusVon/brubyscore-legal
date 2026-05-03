# Política de Privacidade — BrubyScore

**Última atualização:** 3 de maio de 2026
**Controlador dos dados:** Vinícius von Glehn (pessoa física)
**Contato:** viniciusvon.contato@gmail.com

> Esta Política descreve como o aplicativo **BrubyScore** ("BrubyScore", "nós") coleta, usa, compartilha e protege informações dos usuários ("você"). Ao instalar ou usar o aplicativo você concorda com os termos abaixo. Caso não concorde, desinstale o aplicativo.

---

## 1. Resumo executivo

O BrubyScore é um aplicativo de placar de futebol ao vivo. Para funcionar, ele:

- **Não exige cadastro para uso geral** (placares, ligas, classificações, estatísticas, notificações de jogos).
- Oferece **conta opcional** (e-mail + senha + nome de usuário) para acessar **jogos internos** como o **Jogo da Adivinhação** ("Quem é o jogador?"). Sem login esses jogos ficam bloqueados.
- Salva localmente no seu aparelho a lista de **times favoritos** que você marcar (e sincroniza com a sua conta, se você estiver logado).
- Pede permissão para enviar **notificações** sobre gols e eventos dos seus favoritos.
- Exibe **anúncios** servidos pelo Google AdMob, que recebe identificadores publicitários do seu aparelho.
- Faz requisições à **API pública de futebol** para mostrar partidas, classificações e estatísticas.

Nós **não vendemos seus dados**. Os dados pessoais que existem são processados localmente no seu aparelho, na sua conta (quando você opta por criar uma) ou pelos serviços terceirizados listados abaixo.

---

## 2. Dados que o aplicativo coleta

### 2.1. Dados armazenados localmente no seu aparelho (AsyncStorage)

Esses dados **nunca saem do seu dispositivo** e não são enviados aos nossos servidores (com exceção dos times favoritos, que são sincronizados com sua conta caso você esteja logado — ver Seção 2.2.A):

| Dado | Finalidade |
|---|---|
| Times favoritos | Mostrar partidas dos seus times no topo da lista e enviar notificações de eventos relevantes |
| Preferências de tema (claro/escuro) | Personalizar a interface |
| Configurações de notificações | Lembrar quais tipos de eventos você quer receber |
| Sessão local (token de autenticação) | Manter você logado entre aberturas do aplicativo, caso tenha criado uma conta |

Você pode apagar todos esses dados a qualquer momento desinstalando o aplicativo ou limpando seus dados pelas configurações do sistema operacional.

### 2.1.A. Dados da sua conta (opcional — apenas para jogos internos)

Para acessar o **Jogo da Adivinhação** e outros minijogos do app, é necessário criar uma conta. Esses dados são armazenados nos nossos servidores:

| Dado | Finalidade | Base legal (LGPD) |
|---|---|---|
| Endereço de e-mail | Identificação da conta, recuperação de senha, comunicações sobre o serviço | Execução de contrato (Art. 7º, V) |
| Senha (armazenada com **hash criptográfico**, nunca em texto puro) | Autenticação | Execução de contrato (Art. 7º, V) |
| Nome de usuário | Identificação pública nos jogos (rankings, histórico) | Execução de contrato (Art. 7º, V) |
| Histórico e estatísticas de jogos (acertos, tentativas, pontuação) | Mostrar seu progresso e ranking | Execução de contrato (Art. 7º, V) |
| Times favoritos sincronizados | Manter seus favoritos disponíveis em outros aparelhos onde você logar | Execução de contrato (Art. 7º, V) |

**Importante:**
- A criação de conta é **estritamente opcional**. Você pode usar todas as outras funcionalidades do app (placares, ligas, notificações, classificações, estatísticas) sem se identificar.
- A senha nunca é armazenada em texto puro. Aplicamos hash unidirecional antes de salvar — nem nós conseguimos ler sua senha.
- Você pode **excluir sua conta** a qualquer momento — veja a Seção 6.3.

### 2.2. Dados coletados por serviços terceirizados

Quando você usa o BrubyScore, os seguintes terceiros podem coletar dados conforme suas próprias políticas:

#### Google AdMob (publicidade)
Coletamos via AdMob: identificador de publicidade (Android Advertising ID / Apple IDFA), endereço IP aproximado, modelo do aparelho, sistema operacional, e métricas de interação com anúncios. Esses dados são usados pelo Google para exibir anúncios relevantes e medir desempenho de campanhas.
- Política do AdMob: https://policies.google.com/privacy
- Como o Google usa dados em parceiros: https://policies.google.com/technologies/partner-sites
- Você pode redefinir ou desativar o identificador de publicidade nas configurações do seu aparelho:
  - **Android**: Configurações → Google → Anúncios → "Excluir ID de publicidade"
  - **iOS**: Ajustes → Privacidade e Segurança → Rastreamento → desativar "Permitir solicitações de rastreamento de Apps"

#### API-Football (dados de partidas)
Usamos a [API-Football](https://www.api-sports.io/) para buscar resultados, escalações, classificações e estatísticas. Quando você abre uma tela de partida, fazemos uma requisição HTTPS para essa API enviando apenas o ID da partida ou liga — **nenhum dado pessoal seu é enviado**.
- Política: https://www.api-sports.io/privacy

#### Expo Notifications (notificações push)
Quando você aceita receber notificações, geramos um **token de push** anônimo via serviço da Expo/Firebase para entregar mensagens. O token não está vinculado à sua identidade.
- Política da Expo: https://expo.dev/privacy
- Política do Firebase: https://firebase.google.com/support/privacy

### 2.3. Dados que **não** coletamos

- **Sem conta**: não coletamos nada que te identifique pessoalmente.
- **Com conta**: coletamos apenas o que está listado na Seção 2.1.A (e-mail, senha em hash, nome de usuário, histórico de jogos, favoritos).
- Em nenhuma hipótese coletamos: telefone, CPF/RG, endereço, idade, gênero, foto de perfil, contatos, microfone, câmera ou localização precisa.
- Não rastreamos seu comportamento fora do aplicativo.
- Não usamos cookies próprios (somos um app, não um site).

---

## 3. Permissões do aparelho

| Permissão | Plataforma | Por quê |
|---|---|---|
| Internet | Android / iOS | Buscar dados de partidas e exibir anúncios |
| Notificações | Android / iOS | Avisar sobre gols, cartões e início de partidas dos times favoritos |
| Vibrar | Android | Vibração junto com notificações de gol |
| Receber transmissão de boot completo | Android | Reagendar notificações de partidas após reinício do aparelho |
| Rastreamento (ATT) | iOS 14+ | Solicitada pelo AdMob para mostrar anúncios personalizados; você pode recusar |

Você pode revogar qualquer permissão a qualquer momento nas configurações do sistema operacional.

---

## 4. Anúncios

O BrubyScore é gratuito e custeado por anúncios. Usamos o **Google AdMob**, que pode exibir:

- Anúncios personalizados (com base em interesses inferidos pelo Google), se você consentiu.
- Anúncios não personalizados (apenas com base no contexto), se você não consentiu ou se está em região regulada (UE/UK/EEE).

Para usuários na União Europeia, Reino Unido e Suíça, exibimos um pedido de consentimento via Google UMP (User Messaging Platform) na primeira execução. Você pode alterar essa escolha a qualquer momento dentro do aplicativo.

Para usuários no Brasil, conforme a LGPD, o tratamento dos dados publicitários se baseia no **legítimo interesse** (Art. 7º, IX). Você tem o direito de se opor — veja a Seção 6.

---

## 5. Compartilhamento de dados

Não compartilhamos, vendemos ou alugamos seus dados a terceiros, exceto:

- Aos parceiros de tecnologia listados na Seção 2.2 (AdMob/Google, API-Football, Expo/Firebase), que processam dados conforme suas próprias políticas.
- Quando exigido por lei, ordem judicial ou autoridade competente.
- Para proteger direitos, propriedade ou segurança nossa, dos usuários ou do público.

---

## 6. Seus direitos

### 6.1. Brasil (LGPD)
Conforme a Lei Geral de Proteção de Dados (Lei nº 13.709/2018), você tem direito a:

- Confirmação de tratamento e acesso aos dados (Art. 18, I e II).
- Correção de dados incompletos, inexatos ou desatualizados (Art. 18, III).
- Anonimização, bloqueio ou eliminação de dados desnecessários ou tratados em desconformidade (Art. 18, IV).
- Portabilidade (Art. 18, V).
- Eliminação dos dados tratados com seu consentimento (Art. 18, VI).
- Informação sobre compartilhamento (Art. 18, VII).
- Revogação do consentimento (Art. 18, IX).

### 6.2. União Europeia (GDPR)
Conforme o Regulamento Geral de Proteção de Dados (UE 2016/679), você tem direitos equivalentes, incluindo o direito de apresentar reclamação à autoridade de proteção de dados do seu país.

### 6.3. Como exercer
Envie e-mail para **viniciusvon.contato@gmail.com** com o assunto "LGPD/GDPR — [seu pedido]". Responderemos em até 15 dias úteis.

**Para usuários sem conta**: como praticamente não armazenamos dados pessoais identificáveis em nossos servidores, basta desinstalar o aplicativo (todos os dados locais somem) e redefinir o ID publicitário do aparelho.

**Para usuários com conta** (Jogo da Adivinhação e outros minijogos):
- Você pode solicitar a **exclusão da conta** a qualquer momento por e-mail. Atendemos em até 15 dias úteis.
- A exclusão remove permanentemente: e-mail, hash de senha, nome de usuário, histórico de jogos, ranking e favoritos sincronizados nos nossos servidores.
- Após a exclusão, dados que estão apenas no seu aparelho (favoritos locais, preferências) só são removidos se você também desinstalar o app ou limpar os dados nas configurações do sistema.
- Logs operacionais anônimos podem ser retidos por até 30 dias, conforme a Seção 9.

---

## 7. Crianças e adolescentes

O BrubyScore não é direcionado a menores de 13 anos. Não coletamos intencionalmente dados de crianças. Se você é responsável legal e identificou que uma criança forneceu informações, entre em contato e tomaremos as medidas cabíveis.

A classificação indicativa do aplicativo nas lojas é **L (livre)**, mas o público-alvo do AdMob é configurado para **13+**.

---

## 8. Segurança

- Toda comunicação com servidores acontece por **HTTPS / WSS**.
- Senhas são armazenadas com hash criptográfico unidirecional. Nem nossa equipe consegue lê-las.
- O token de sessão fica protegido no armazenamento local seguro do aparelho.
- Os dados de favoritos ficam apenas no seu aparelho, salvo se você optar por sincronizá-los com sua conta.
- Nenhum sistema é 100% seguro — recomendamos usar uma senha exclusiva e manter seu sistema operacional atualizado.

---

## 9. Retenção

- **Dados locais** (favoritos, preferências, sessão): permanecem no seu aparelho enquanto o aplicativo estiver instalado.
- **Dados de conta** (e-mail, senha em hash, nome de usuário, histórico de jogos): retidos enquanto sua conta estiver ativa. Após pedido de exclusão (Seção 6.3), removidos em até 15 dias úteis.
- **Logs operacionais** anônimos: até 30 dias para diagnóstico e segurança.

Os logs operacionais (sem identificação pessoal) podem ser retidos por até 30 dias para fins de diagnóstico.

---

## 10. Transferência internacional

Os parceiros tecnológicos (Google, Expo, API-Football) podem processar dados em servidores fora do Brasil ou da União Europeia. Essas transferências obedecem aos mecanismos legais de adequação aplicáveis (cláusulas contratuais padrão, decisões de adequação, etc.).

---

## 11. Alterações nesta política

Podemos atualizar esta Política periodicamente. A data de "Última atualização" no topo indica a versão vigente. Mudanças relevantes serão comunicadas dentro do aplicativo ou na ficha da loja.

---

## 12. Contato

**Vinícius von Glehn**
E-mail: viniciusvon.contato@gmail.com
País de origem: Brasil

---

---

# Privacy Policy — BrubyScore (English)

**Last updated:** May 3, 2026
**Data controller:** Vinícius von Glehn (individual)
**Contact:** viniciusvon.contato@gmail.com

This Policy describes how the **BrubyScore** application ("BrubyScore", "we") collects, uses, shares, and protects user information. By installing or using the app you agree to the terms below. If you do not agree, please uninstall the app.

## 1. Executive summary

BrubyScore is a live football (soccer) score application. To work, it:

- **Does not require an account for general use** (live scores, leagues, standings, statistics, notifications).
- Offers an **optional account** (e-mail + password + username) to access **in-app games** such as the **Guessing Game** ("Who is the player?"). Without login those games are locked.
- Stores **favorite teams** locally on your device (and syncs them to your account if you are logged in).
- Asks for permission to send **notifications** about goals and events for your favorites.
- Displays **ads** served by Google AdMob, which collects advertising identifiers.
- Calls a **public football API** to display matches, standings and statistics.

We **do not sell your data**.

## 2. Data we process

### 2.1. Stored locally on your device (AsyncStorage)
Favorite teams, theme preferences, notification settings, local session token. Never leaves your device, except favorites that are synced to your account when logged in.

### 2.1.A. Account data (optional — only for in-app games)
To play the **Guessing Game** and other minigames, you must create an account. We store on our servers:

| Data | Purpose |
|---|---|
| E-mail address | Account identification, password recovery, service communications |
| Password (one-way **hashed**, never plain text) | Authentication |
| Username | Public display in games (rankings, history) |
| Game history & stats (hits, attempts, score) | Show progress and ranking |
| Synced favorite teams | Available across devices when logged in |

Account creation is **strictly optional**. You can use every other feature of the app without identifying yourself. You can delete your account at any time — see Section 6.

### 2.2. Collected by third parties

| Provider | Data | Purpose |
|---|---|---|
| Google AdMob | Advertising ID, IP, device model, OS, ad interactions | Show and measure ads. [Privacy Policy](https://policies.google.com/privacy) |
| API-Football | Match/league IDs (no personal data) | Match data. [Privacy Policy](https://www.api-sports.io/privacy) |
| Expo Notifications / Firebase | Anonymous push token | Deliver notifications. [Expo](https://expo.dev/privacy) · [Firebase](https://firebase.google.com/support/privacy) |

### 2.3. We do **not** collect
- **Without account**: nothing that personally identifies you.
- **With account**: only the items listed in 2.1.A.
- Never: phone, government ID, address, age, gender, profile photo, contacts, microphone, camera, precise location.

## 3. Permissions
Internet, Notifications, Vibrate, Receive boot completed (Android), App Tracking Transparency (iOS 14+).

## 4. Advertising
Funded by **Google AdMob**. Personalized ads where allowed; non-personalized otherwise. EU/UK users see a Google UMP consent prompt. You can reset or opt out of the advertising ID in your device settings.

## 5. Sharing
We do not sell, rent or share your data, except with the listed providers, when required by law, or to protect rights and safety.

## 6. Your rights
- **Brazil (LGPD)**: access, correction, deletion, portability, revocation, complaint.
- **EU (GDPR)**: same rights, plus the right to lodge a complaint with your local data protection authority.
- **California (CCPA/CPRA)**: right to know, delete, opt-out of sale (we don't sell), non-discrimination.

To exercise rights, e-mail **viniciusvon.contato@gmail.com**. We respond within 15 business days. Account holders can request **account deletion** at any time, which permanently removes e-mail, password hash, username, game history, ranking and synced favorites from our servers.

## 7. Children
Not directed at children under 13. AdMob audience is configured for 13+.

## 8. Security
HTTPS/WSS for all transport. Passwords stored as one-way cryptographic hashes — even our team can't read them. Session tokens kept in secure local storage. Favorites stored only on device unless you choose to sync them via your account.

## 9. Retention
- **Local data** (favorites, preferences, session): kept while the app is installed.
- **Account data** (e-mail, hashed password, username, game history): kept while the account is active. After deletion request, removed within 15 business days.
- **Operational logs** (anonymous): up to 30 days.

## 10. International transfers
Third-party providers may process data outside Brazil/EU under standard contractual clauses or adequacy decisions.

## 11. Changes
This Policy may be updated. The "Last updated" date at the top reflects the current version.

## 12. Contact
Vinícius von Glehn · viniciusvon.contato@gmail.com · Brazil
